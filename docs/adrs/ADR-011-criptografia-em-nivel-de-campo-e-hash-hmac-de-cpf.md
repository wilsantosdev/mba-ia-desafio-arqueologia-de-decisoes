# ADR-011: Criptografia em nível de campo para CPF e notas clínicas com busca via HMAC-SHA256 (`cpf_hash`)

- **Status:** Accepted
- **Date:** 2022-05-04

## Contexto

Após o incidente de `2022-04-12` em que o `tenants:migrate` levou 5h30 para percorrer 380 schemas (`docs/postmortems/2022-04-12-deploy-travado.md`), a equipe técnica passou a avaliar a unificação dos dados das clínicas em uma base única. Antes de tomar a decisão técnica, Rafael Lima e Helena Duarte consultaram a Encarregada de Dados (DPO) externa, **Paula Mendes** (Privacidade Consultoria).

Em e-mail de `2022-05-03` (`contexto/emails/2022-05-03-dpo-criptografia.md`), a DPO esclareceu que a LGPD não proíbe unificar as clínicas em tabelas compartilhadas, mas que a perda do isolamento físico por schema reduz a proteção "de graça" existente antes. Por isso, ela estabeleceu como **condição prévia obrigatória** antes de qualquer unificação: criptografar `cpf` e `notas_clinicas` em nível de campo pela aplicação e manter a busca por CPF por meio de um hash com chave secreta separada do banco. Em `2022-05-04`, Rafael respondeu aceitando integralmente a orientação e encaminhou a decisão ao time.

## Opções Consideradas

1. **Confiar apenas na criptografia em repouso (at-rest) do disco do Amazon RDS** — rejeitada explicitamente pela DPO porque protege contra roubo físico de disco/backup, mas não protege contra acesso direto ao banco, rotinas ou consultas mal escritas que retornem registros de outra clínica em texto claro.
2. **Unificar o banco primeiro e criptografar os campos posteriormente (ou simultaneamente)** — rejeitada explicitamente pela DPO ("Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'").
3. **Criptografia em nível de campo pela aplicação (`encrypted`) + índice blindado (`cpf_hash` HMAC-SHA256) antes da unificação** — escolhida por cumprir integralmente as 4 diretrizes da DPO mantendo a funcionalidade de busca exata por CPF na recepção.
4. **Needs Input:** Os rastros não registram se alternativas técnicas de gestão de chaves (como AWS KMS / envelope encryption) ou criptografia no banco (`pgcrypto`) foram comparadas ao cast `encrypted` nativo do Laravel (`APP_KEY`) + `CPF_HASH_KEY`.

## Decisão

Implementar **criptografia em nível de campo na camada da aplicação** para `cpf` e `notas_clinicas` e **busca exata via HMAC-SHA256 (`cpf_hash`)**, concluída e convertida em produção antes de iniciar a migração de multi-tenancy ([ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)):
- Alteração do tipo da coluna `pacientes.cpf` para `text` (`2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`) e ativação do cast `'encrypted'` do Laravel em `Paciente::$casts['cpf']` e `Agendamento::$casts['notas_clinicas']` (`1be1d22`).
- Adição da coluna indexada `pacientes.cpf_hash` (`string(64)`) calculada automaticamente ao salvar o model por `App\Criptografia\HashCpf::gerar()` usando `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))` com chave `CPF_HASH_KEY` mantida fora do banco (`98ff77d`).
- Busca por CPF na recepção (`PacienteController::busca`) e verificação de duplicidade (`PacienteController::store`) realizadas sobre `cpf_hash`.
- Comando idempotente `php artisan pacientes:criptografar` (`App\Console\Commands\CriptografarDadosPacientes`, `1896d92`) para converter registros legados antes da unificação.

## Consequências

### Positivas
- Proteção efetiva de dados pessoais e sensíveis de saúde mesmo diante de acesso direto ao banco, dumps ou consultas SQL que contornem o escopo de tenant.
- Preservação da busca rápida e indexada por CPF pela recepção sem expor o número em texto claro nem permitir reversão do hash.
- Destravou de forma segura a conformidade LGPD necessária para executar a unificação de multi-tenancy ([ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas
- Impossibilidade de realizar buscas parciais (`LIKE`) ou ordenação por CPF e busca textual em `notas_clinicas` diretamente no PostgreSQL.
- Acoplamento crítico às chaves `APP_KEY` e `CPF_HASH_KEY`: a perda da chave inviabiliza a leitura dos dados, e uma futura rotação exige reprocessamento de toda a base (sem estratégia de rotação documentada no código atual).
- O comando pontual `pacientes:criptografar` permanece no código até o `HEAD` mesmo após a conversão histórica concluída.

## Evidências

- **Commits:**
  - `1be1d22` (`2022-05-10`) — criptografia de `cpf` e `notas_clinicas` nos models e alteração de coluna.
  - `98ff77d` (`2022-05-12`) — `HashCpf`, coluna `cpf_hash` e busca de paciente por CPF via hash.
  - `1896d92` (`2022-05-17`) — comando `CriptografarDadosPacientes` para converter dados legados.
  - `0b019de` (`2022-05-24`) — testes automatizados de criptografia e busca por CPF.
- **Arquivos:**
  - `app/Criptografia/HashCpf.php`
  - `app/Models/Paciente.php`
  - `app/Models/Agendamento.php`
  - `app/Http/Controllers/PacienteController.php`
  - `app/Console/Commands/CriptografarDadosPacientes.php`
  - `config/app.php`
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Rastros:**
  - `contexto/emails/2022-05-03-dpo-criptografia.md` (`2022-05-03` e `2022-05-04`)
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração")
