# ADR-012: Multi-tenancy em schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Date:** 2022-05-20
- **Relações:**
  - `supersedes` [ADR-002](ADR-002-multi-tenancy-por-schema-no-postgresql.md)
  - `depends on` [ADR-011](ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)

## Contexto

Em `2022-04-12` (terça-feira), o deploy da release 2.14 (adição da coluna `convenio` e índice na tabela `agendamentos`) causou um incidente grave documentado em `docs/postmortems/2022-04-12-deploy-travado.md`: sob o modelo de um schema por clínica ([ADR-002](ADR-002-multi-tenancy-por-schema-no-postgresql.md)), o comando `php artisan tenants:migrate` precisou migrar **380 schemas** sequencialmente (~50 segundos cada), levando **5h30** (10h12 às 15h44). Como o código novo já estava ativo nas duas instâncias, clínicas não migradas sofreram erros 500 durante horas, com 112 chamados de suporte e ~300 lembretes perdidos.

Com previsão comercial de ultrapassar 600 clínicas até o fim de 2023 (chegando a 900 clínicas ativas em `2025-02-03`), o postmortem abriu a ação *"Avaliar o modelo de multi-tenancy"* para Rafael Lima. Em `2022-05-20`, os cinco engenheiros (Rafael, Juliana, Marcos, Thiago e Beatriz) se reuniram para decidir o novo modelo, já atendida a pré-condição de criptografia de campos pedida pela DPO ([ADR-011](ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)).

## Opções Consideradas

1. **Manter um schema por clínica executando migrations em paralelo** (protótipo de Juliana Prado com 8 workers reduzindo 5h30 para ~50 min) — descartada por não resolver a natureza do problema: o tempo continuaria crescendo com o número de clínicas, o estado misto durante o deploy persistiria e criar índices em paralelo sobrecarregaria o RDS em horário de uso.
2. **Um banco de dados separado por clínica** (levantada por Thiago Fonseca por completude) — descartada por agravar a migração (380 bancos com conexões separadas) e estourar o limite de conexões e o custo do RDS.
3. **Schema único com Row Level Security (RLS) do PostgreSQL** (proposta de Beatriz Nogueira) — descartada por dois motivos: conflito com o pool de conexões (risco de uma requisição herdar variável de sessão de clínica da requisição anterior ou de jobs do worker) e falta de domínio do time em operar e testar políticas RLS com segurança.
4. **Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`)** (proposta de Rafael Lima e Marcos Teixeira) — escolhida por tornar o tempo de migration independente do número de clínicas e eliminar o estado misto no deploy.

## Decisão

**Substituir** o isolamento por schema ([ADR-002](ADR-002-multi-tenancy-por-schema-no-postgresql.md)) por **schema único (`public`) com discriminação por `tenant_id` e escopo global Eloquent**:
- Unificação das tabelas da clínica no schema `public` com coluna `tenant_id` indexada e chave estrangeira para `tenants` (`08fab1a`).
- Trait `App\Tenancy\BelongsToTenant` nos models da clínica aplicando `App\Tenancy\TenantScope` automaticamente (filtrando por `tenant_id` e preenchendo `tenant_id` na criação quando `TenantContext` estiver ativo — `396964c`).
- Middleware `IdentificarTenant` (`e75b0d0`) resolvendo o tenant pelo usuário autenticado (painel web) ou pelo dono do token Sanctum na API (`9356b12`, eliminando `IdentificarTenantPorCabecalho` / `X-Clinica`).
- Migração dos dados realizada em janela de sábado (`2022-06-25`, confirmada em `2022-06-27`) via comando `UnificarSchemas` (`f60eb60`), seguida pela remoção definitiva de `DefinirSchemaTenant`, `GerenciadorSchemas`, `TenantsMigrate`, `CriarTenant` e da coluna `tenants.schema` (`827b1b7`), além de suíte dedicada de testes de isolamento entre clínicas (`f61f605`, `e5cb391`).
- Pré-requisito obrigatório cumprido previamente: criptografia de `cpf` e `notas_clinicas` + `cpf_hash` ([ADR-011](ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)).

## Divergência entre Fontes

Há uma divergência direta entre os rastros sobre o **motivo** desta decisão:
- **Ata da reunião de `2022-05-20`** (`contexto/atas/2022-05-20-reuniao-tenancy.md`) e **Postmortem de `2022-04-14`** (`docs/postmortems/2022-04-12-deploy-travado.md`): registram que a decisão foi motivada exclusivamente por resolver o tempo linear de migrations (5h30 para 380 schemas) e o estado misto em deploys. A ata registra literalmente que a possível economia de RDS levantada por Thiago era apenas um *"efeito colateral bem-vindo"* e que **"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."**
- **Canal `#geral` em `2023-10-17`** (`contexto/slack/geral.md`): dezesseis meses depois, ao montar uma apresentação para o conselho, Helena Duarte afirma *"a unificação do banco foi pra economizar no RDS"*, e Thiago responde apenas *"sim, a conta caiu bastante depois disso"*, sem corrigir a premissa.

**Fonte adotada:** **Ata de `2022-05-20` + Postmortem de `2022-04-14`**, por serem registros primários contemporâneos escritos pelos próprios decisores técnicos no momento da decisão, em detrimento de uma reconstituição retrospectiva informal no Slack (alertada por Camila Rocha em `contexto/LEIA-ME.md`) que confundiu um efeito colateral positivo (queda na conta do RDS) com a causa da mudança arquitetural.

## Consequências

### Positivas
- Deploys voltaram a executar `php artisan migrate` uma única vez, com tempo independente do número de clínicas (suportando o crescimento até 900 clínicas ativas em `2025-02-03`) e eliminando o estado misto entre schemas.
- Simplificação significativa do código e da API: eliminação de `tenants:migrate`, `tenants:criar`, `GerenciadorSchemas` e do cabeçalho `X-Clinica`.
- Efeito colateral positivo confirmado em `2023-10-17`: redução de conexões, metadados e custo da instância de RDS.

### Negativas
- Perda do isolamento físico por schema: consultas que escapam do Eloquent/global scope (`DB::table`, SQL cru, `withoutGlobalScopes`, ou execução fora de `TenantContext` ativo — como jobs e comandos CLI) exigem disciplina explícita de filtro por `tenant_id` e revisão de código rigorosa.
- A reescrita de comandos durante a unificação introduziu efeitos colaterais sutis, como o bug de fuso horário nos lembretes (`now()` em UTC descoberto em `2022-11-08`, `81c9949`).
- A coluna `tenant_id` adicionada nas tabelas da clínica em `08fab1a` permanece `nullable` no schema atual de migrations.

## Evidências

- **Commits:**
  - `396964c` (`2022-06-07`) — trait `BelongsToTenant`, `TenantScope` e `TenantContext`.
  - `e75b0d0` (`2022-06-08`) — middleware `IdentificarTenant`.
  - `08fab1a` (`2022-06-09`) — consolidação das migrations no schema `public` com `tenant_id`.
  - `f60eb60` (`2022-06-14`) — comando `UnificarSchemas`.
  - `f61f605` (`2022-06-21`) — suíte `IsolamentoEntreClinicasTest`.
  - `827b1b7` (`2022-06-28`) — remoção definitiva do schema por clínica e da coluna `tenants.schema`.
  - `9356b12` (`2022-07-12`) — identificação do tenant pelo dono do token Sanctum na API.
  - `d7a7363` (`2022-08-09`) — remoção do comando `UnificarSchemas` após execução.
  - `e5cb391` (`2024-09-10`) — testes adicionais do middleware `IdentificarTenant`.
- **Arquivos:**
  - `app/Tenancy/BelongsToTenant.php`
  - `app/Tenancy/TenantScope.php`
  - `app/Tenancy/TenantContext.php`
  - `app/Http/Middleware/IdentificarTenant.php`
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  - `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  - `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
  - `tests/Feature/Tenancy/IdentificarTenantTest.php`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
  - `contexto/slack/arquitetura.md` (`2022-04-12`, `2022-05-20`, `2022-06-27`)
  - `contexto/slack/geral.md` (`2023-10-17` — fonte divergente sobre economia no RDS; `2025-02-03` — 900 clínicas ativas)
  - `contexto/LEIA-ME.md`
