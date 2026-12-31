# ADR-002: Multi-tenancy com schema separado por clínica no PostgreSQL

- **Status:** Superseded
- **Date:** 2019-04-02
- **Relações:**
  - `superseded by` [ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

A Horalis nasceu como SaaS multi-clínica armazenando dados de saúde de pacientes, classificados como dados sensíveis pela LGPD. Na reunião de kickoff técnico de `2019-04-02`, Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica da forma mais forte viável, de modo que um erro de programação não expusesse pacientes de uma clínica para outra.

O banco relacional já definido para o projeto era PostgreSQL, rodando em instância única.

## Opções Consideradas

1. **Um schema do PostgreSQL por clínica (`clinica_<slug>`) no mesmo banco** — separa fisicamente as tabelas de domínio de cada clínica, deixando no schema `public` apenas dados compartilhados (`tenants` e `users`).
2. **Banco único com coluna `clinica_id` em cada tabela e filtro nas consultas** — descartada naquele momento pelo risco de vazamento entre clínicas caso alguma consulta omitisse o filtro de tenant.

## Decisão

Adotar o modelo de **schema por clínica no PostgreSQL**:
- O schema `public` armazena as tabelas comuns (`tenants`, contendo a coluna `schema`, e `users`).
- Cada clínica recebe um schema dedicado `clinica_<slug>` contendo suas próprias tabelas operacionais (`profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos` e, mais tarde, `personal_access_tokens`).
- O middleware `DefinirSchemaTenant` identifica a clínica da requisição e altera o `search_path` da conexão PostgreSQL para `clinica_<slug>, public`.
- As migrations específicas das clínicas ficam em `database/migrations/tenant` e são aplicadas sequencialmente em todos os schemas pelo comando `php artisan tenants:migrate`; novas clínicas são provisionadas por `php artisan tenants:criar`.

Esta decisão vigorou de maio de 2019 até junho de 2022, quando foi **substituída** pela unificação em schema único com `tenant_id` e escopo global ([ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)) após o incidente de deploy de `2022-04-12`.

## Consequências

### Positivas
- Isolamento estrutural forte por padrão: uma consulta SQL sem cláusula `WHERE` de clínica só enxerga o schema ativo no `search_path`, atendendo à orientação jurídica inicial sob a LGPD.
- Separação lógica clara entre tabelas globais (`public`) e tabelas da clínica (`database/migrations/tenant`).

### Negativas
- Tempo de execução de migrations crescendo linearmente com o número de clínicas: em `2022-04-12`, com 380 schemas, `tenants:migrate` levou cerca de 5h30 para adicionar a coluna `convenio` e seu índice, causando erros 500 durante o estado misto de deploy.
- Necessidade de comandos customizados de ciclo de vida (`tenants:migrate`, `tenants:criar`) e manutenção contínua para tolerar falhas parciais (`827eee1`) e medir tempo por schema (`d2bbdab`).
- Complexidade adicional na evolução de recursos transversais (como fila `database`, descartada em `2020-02-12` em parte pela dúvida de em qual schema a tabela `jobs` ficaria, e autenticação de pacientes na API exigindo cabeçalho `X-Clinica`).

## Evidências

- **Commits:**
  - `3b304c1` (`2019-05-06`) — estrutura inicial de `Tenant` e `GerenciadorSchemas`.
  - `7a4da6a` (`2019-05-08`) — separação de migrations em `database/migrations/tenant` e middleware `DefinirSchemaTenant` ajustando `search_path`.
  - `797ec44` (`2019-05-10`) — comando `tenants:migrate`.
  - `47031f4` (`2019-05-17`) — comando `tenants:criar`.
  - `827b1b7` (`2022-06-28`) — remoção definitiva do modelo de schema por clínica.
- **Arquivos:**
  - `database/migrations/2019_05_06_140000_create_tenants_table.php`
  - `app/Http/Middleware/DefinirSchemaTenant.php` *(removido em `827b1b7`)*
  - `app/Tenancy/GerenciadorSchemas.php` *(removido em `827b1b7`)*
  - `app/Console/Commands/TenantsMigrate.php` *(removido em `827b1b7`)*
  - `app/Console/Commands/CriarTenant.php` *(removido em `827b1b7`)*
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3)
  - `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas")
  - `contexto/slack/arquitetura.md` (`2019-05-14`)
  - `docs/postmortems/2022-04-12-deploy-travado.md`
