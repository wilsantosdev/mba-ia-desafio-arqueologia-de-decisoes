# Índice de ADRs — Horalis (2019–2025)

Este índice reúne as **15 Architectural Decision Records (ADRs)** reconstruídas a partir do código-fonte, do histórico completo de commits (2019–2025) e dos rastros preservados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

Cada ADR segue o formato **MADR**, registra exclusivamente fatos sustentados por evidências verificáveis e explicita lacunas como **`Needs Input`** onde as fontes não respondem ao porquê ou às alternativas avaliadas.

---

## Linha do Tempo das Decisões

| Nº | Título | Status | Data | Relações | Link |
| :---: | :--- | :---: | :---: | :--- | :--- |
| 001 | Monólito Laravel com renderização no servidor (SSR) em Blade | `Accepted` | `2019-04-02` | — | [ADR-001](ADR-001-monolito-laravel-com-ssr-em-blade.md) |
| 002 | Multi-tenancy com schema separado por clínica no PostgreSQL | `Superseded` | `2019-04-02` | `superseded by` [ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md) | [ADR-002](ADR-002-multi-tenancy-por-schema-no-postgresql.md) |
| 003 | Monitoramento de erros centralizado com Sentry | `Accepted` | `2019-09-10` | — *(Needs Input)* | [ADR-003](ADR-003-monitoramento-de-erros-com-sentry.md) |
| 004 | Processamento assíncrono de lembretes com fila Redis e worker dedicado | `Accepted` | `2020-02-12` | — | [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md) |
| 005 | Abstração de canais de lembrete (`CanalLembrete`) e adoção de SMS via Twilio | `Accepted` | `2020-03-10` | `depends on` [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md); `amended by` [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | [ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md) |
| 006 | API REST versionada na URL (`/api/v1`) dentro do monólito | `Accepted` | `2021-02-17` | `depends on` [ADR-001](ADR-001-monolito-laravel-com-ssr-em-blade.md) | [ADR-006](ADR-006-api-rest-versionada-na-url-no-monolito.md) |
| 007 | Autenticação da API do paciente com Laravel Sanctum (tokens opacos) | `Accepted` | `2021-02-17` | `depends on` [ADR-006](ADR-006-api-rest-versionada-na-url-no-monolito.md) | [ADR-007](ADR-007-autenticacao-da-api-com-laravel-sanctum.md) |
| 008 | Migração da VPS única para infraestrutura gerenciada na AWS com scheduler isolado | `Accepted` | `2021-06-07` | — *(Needs Input)* | [ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md) |
| 009 | Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias | `Accepted` | `2021-08-10` | `depends on` [ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md); `relates to` [ADR-010](ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md) | [ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md) |
| 010 | Centralização de sessões HTTP e cache no Redis | `Accepted` | `2021-08-10` | `depends on` [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md), [ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md); `relates to` [ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md) | [ADR-010](ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md) |
| 011 | Criptografia em nível de campo para CPF e notas clínicas com busca via HMAC-SHA256 (`cpf_hash`) | `Accepted` | `2022-05-04` | — | [ADR-011](ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md) |
| 012 | Multi-tenancy em schema único com `tenant_id` e escopo global na aplicação | `Accepted` | `2022-05-20` | `supersedes` [ADR-002](ADR-002-multi-tenancy-por-schema-no-postgresql.md); `depends on` [ADR-011](ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md) *(Divergência registrada)* | [ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md) |
| 013 | Eventos de domínio internos para mudanças de status de agendamento | `Accepted` | `2022-10-04` | — *(Needs Input)* | [ADR-013](ADR-013-eventos-de-dominio-internos-para-mudancas-de-status.md) |
| 014 | Adoção de Laravel Scout com Meilisearch para busca de pacientes | `Rejected` | `2023-06-06` | — | [ADR-014](ADR-014-busca-full-text-de-pacientes-com-scout-e-meilisearch.md) |
| 015 | WhatsApp Cloud API (Meta) direta como canal principal de lembretes com fallback para SMS | `Accepted` | `2023-09-12` | `amends` [ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md); `depends on` [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md) | [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) |

---

## Grafo de Relações entre ADRs

O diagrama abaixo reflete exatamente as relações declaradas nos metadados das ADRs (uma aresta por par de ADRs relacionadas). Nós sem arestas representam decisões arquiteturais independentes no histórico.

```mermaid
flowchart TD
    ADR001["ADR-001: Monólito Laravel + Blade (2019-04-02)"]
    ADR002["ADR-002: Schema por Clínica (2019-04-02) [Superseded]"]
    ADR003["ADR-003: Sentry (2019-09-10)"]
    ADR004["ADR-004: Fila Redis + Worker (2020-02-12)"]
    ADR005["ADR-005: CanalLembrete + SMS Twilio (2020-03-10)"]
    ADR006["ADR-006: API REST /api/v1 (2021-02-17)"]
    ADR007["ADR-007: Auth Sanctum (2021-02-17)"]
    ADR008["ADR-008: Infra AWS + Scheduler (2021-06-07)"]
    ADR009["ADR-009: Anexos S3 + URL Pré-Assinada (2021-08-10)"]
    ADR010["ADR-010: Sessões e Cache no Redis (2021-08-10)"]
    ADR011["ADR-011: Criptografia de Campos + cpf_hash (2022-05-04)"]
    ADR012["ADR-012: Schema Único + tenant_id (2022-05-20)"]
    ADR013["ADR-013: Eventos de Domínio Internos (2022-10-04)"]
    ADR014["ADR-014: Scout + Meilisearch (2023-06-06) [Rejected]"]
    ADR015["ADR-015: WhatsApp Cloud + Fallback SMS (2023-09-12)"]

    ADR005 -->|depends on| ADR004
    ADR006 -->|depends on| ADR001
    ADR007 -->|depends on| ADR006
    ADR009 -->|depends on| ADR008
    ADR009 <-->|relates to| ADR010
    ADR010 -->|depends on| ADR004
    ADR010 -->|depends on| ADR008
    ADR012 -->|supersedes| ADR002
    ADR012 -->|depends on| ADR011
    ADR015 -->|amends| ADR005
    ADR015 -->|depends on| ADR004

    classDef accepted fill:#e6f4ea,stroke:#1e8e3e,color:#137333
    classDef superseded fill:#fef7e0,stroke:#f9ab00,color:#b06000,stroke-dasharray: 5 5
    classDef rejected fill:#fce8e6,stroke:#d93025,color:#a50e0e,stroke-dasharray: 3 3

    class ADR001,ADR003,ADR004,ADR005,ADR006,ADR007,ADR008,ADR009,ADR010,ADR011,ADR012,ADR013,ADR015 accepted
    class ADR002 superseded
    class ADR014 rejected
```

---

## Candidatos Avaliados que Não Viraram ADR (Regra dos 3 Es)

Para evitar inflar o acervo com ruído operacional ou decisões efêmeras, todo candidato extraído do histórico e dos rastros foi submetido à **Regra dos 3 Es**: uma decisão pede ADR apenas quando é **Estrutural** (impacta componentes, fronteiras, dados, integrações ou atributos de qualidade), **Evidente** (visível como decisão de arquitetura com trade-offs relevantes) e **Estável** (difícil ou custosa de reverter, com efeito duradouro).

| # | Candidato Avaliado | Evidências (Commits / Rastros) | Por que ficou fora (Regra dos 3 Es) |
| :---: | :--- | :--- | :--- |
| 1 | **Troca do `php-cs-fixer` pelo Laravel Pint** | `d747518` (`2019-04-25`), `d179407` e `97ab0bf` (`2023-01-10`); `contexto/slack/geral.md` (`2023-01-10`) | **Falha em Estrutural e Estável:** formatador de estilo de código (`pint.json`) é tooling de desenvolvimento/guideline, não altera a arquitetura nem o comportamento em runtime e pode ser trocado com baixo custo. |
| 2 | **Hotfix de fuso horário nos lembretes (`now()` em UTC vs fuso da clínica)** | `81c9949` (`2022-11-08`); `contexto/slack/geral.md` (`2022-11-08` e `2022-11-09`) | **Falha em Estrutural e Evidente (como decisão):** trata-se de correção de bug (defeito introduzido durante a unificação do banco), sem trade-off arquitetural nem escolha entre alternativas de design. |
| 3 | **Upgrades periódicos da stack (Laravel 5.8→6→8→9→10, PHP 7.4→8.2, Postgres 13→15→16, Redis 7, Sentry 4)** | `5f57d55`, `2069974`, `ea99585`, `9cae2ef`, `3962b4f`, `40d1dc9`, `c83bd4a`, `4e03756`; `contexto/slack/arquitetura.md` (`2023-07-05`) | **Falha em Estrutural:** manutenção evolutiva rotineira dentro da mesma stack já escolhida (*"nada mudou pra fora, só dependência"*), sem mudança de estilo arquitetural, contratos ou topologia. |
| 4 | **Convenções de time e política de deploy (nomes de branch `feat/` vs `feature/`, "sem deploy na sexta", freeze de fim de ano)** | `contexto/slack/arquitetura.md` (`2020-02-14`, `2020-11-27`, `2021-07-14`, `2021-08-13`, `2022-12-15`); `contexto/slack/geral.md` (`2024-12-13`) | **Falha em Estrutural e Evidente no código:** são acordos operacionais e de processo de equipe (*working agreements* / engineering guidelines), não decisões arquiteturais de software. |
| 5 | **Ajuste de `timeout`, `tries` e `backoff` dos jobs de lembrete** | `83763e2` (`2024-03-12`); `contexto/slack/arquitetura.md` (`2024-03-12` e `2024-03-13`) | **Falha em Estrutural e Estável:** tuning operacional facilmente reversível (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`) sobre a arquitetura de fila já decidida na [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md), onde foi registrado apenas como nota evolutiva. |
| 6 | **Extração da lógica de disponibilidade para o serviço `App\Agenda\Disponibilidade`** | `e3b2252` (`2025-01-21`), `a09664a` (`2025-01-23`), `8cd4f7d` (`2025-02-18`) | **Falha em Estrutural (nível arquitetural):** refatoração interna de organização de código para remover duplicação entre controllers do painel e da API dentro do mesmo monólito, sem criar novos limites de serviço, contratos externos ou mudanças de infraestrutura. |
| 7 | **Evoluções funcionais sobre a arquitetura existente (teleconsulta, convênio, lista de espera, relatório de faltas)** | `e28ebbc` (`2020-03-24`), `bc6e413` (`2022-04-11`), `7af58ab` (`2023-08-08`), `da7e7f6` (`2024-02-06`) | **Falha em Estrutural:** funcionalidades de produto implementadas integralmente sobre os padrões já estabelecidos (Blade, Eloquent, `BelongsToTenant`, `EventServiceProvider`, Artisan), sem trade-offs arquiteturais novos. |
| 8 | **Ajustes de infraestrutura local e runtime HTTP (`gzip` no Nginx, entrypoint automático, seed com datas relativas, tags fixas no compose)** | `239b90b` (`2024-11-12`), `eff7ee9` (`2025-03-11`), `d6c4aec` (`2025-05-13`), `989d7cc` (`2025-11-18`) | **Falha em Estrutural e Estável:** melhorias incrementais de experiência de desenvolvimento (DX) e configuração HTTP trivialmente reversíveis que não alteram a arquitetura do sistema. |
