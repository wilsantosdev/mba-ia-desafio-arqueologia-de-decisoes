# High Level Design (HLD) — Horalis (Estado Atual)

> **Escopo temporal:** Retrato fiel do código no estado atual do repositório (`HEAD`, PHP 8.2 / Laravel 10). Este documento substitui conceitualmente o documento histórico `docs/ARQUITETURA.md` (julho de 2019, preservado apenas como fonte histórica) e referencia as decisões vigentes em [`docs/adrs/`](adrs/README.md).
> **Diagramas correspondentes:** [`docs/c4/horalis-c1.puml`](c4/horalis-c1.puml), [`docs/c4/horalis-c2.puml`](c4/horalis-c2.puml) e [`docs/c4/horalis-c3.puml`](c4/horalis-c3.puml).

---

## 1. Objetivo Técnico

A **Horalis** é uma plataforma SaaS multi-tenant de agendamento para clínicas médicas e odontológicas (atendendo cerca de 900 clínicas ativas conforme `contexto/slack/geral.md` em fevereiro de 2025), projetada para:

- Operar um **painel web administrativo** para recepção, profissionais e administradores de cada clínica (agenda diária, cadastro e busca de pacientes, marcação/status de consultas, anexos clínicos e lista de espera).
- Expor uma **API REST versionada (`/api/v1`)** para o aplicativo mobile do paciente (autenticação por token, consulta de horários livres, marcação, reagendamento, listagem e cancelamento).
- Executar **envio assíncrono e resiliente de lembretes de consulta** com até 24 horas de antecedência via WhatsApp (com fallback automático para SMS), reduzindo faltas sem bloquear requisições web ou rotinas agendadas.
- Garantir **isolamento lógico entre clínicas** em base unificada e **proteção de dados pessoais e sensíveis sob a LGPD** (criptografia de campos sensíveis e armazenamento privado de anexos).

---

## 2. Arquitetura Geral

A Horalis segue uma arquitetura de **monólito modular em PHP 8.2 com Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-com-ssr-em-blade.md)) executando sobre **infraestrutura gerenciada na AWS** em produção ([ADR-008](adrs/ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)) e replicada em contêineres Docker no ambiente de desenvolvimento (`docker-compose.yml`).

### Topologia de Contêineres Atuais (7 contêineres)

```mermaid
flowchart LR
    Equipe["Equipe da Clínica (Navegador)"] -->|HTTPS| Nginx["Nginx 1.27 (Proxy Reverso)"]
    AppMobile["App Mobile do Paciente (Externo)"] -->|HTTPS / JSON| Nginx

    Nginx -->|FastCGI :9000| App["Aplicação Laravel 10 (PHP 8.2-FPM)"]

    App -->|TCP / SQL :5432| PG[("PostgreSQL 16 (Schema public)")]
    App -->|Redis :6379| Redis[("Redis 7 (Filas, Sessões, Cache)")]
    App -->|HTTPS / S3 API| S3[("Amazon S3 / S3Mock (horalis-anexos)")]
    App -->|HTTPS| Sentry["Sentry (Observabilidade)"]

    Scheduler["Scheduler (schedule:work)"] -->|TCP / SQL| PG
    Scheduler -->|Redis :6379| Redis

    Worker["Worker (queue:work)"] -->|Redis :6379| Redis
    Worker -->|TCP / SQL| PG
    Worker -->|HTTPS / JSON| WhatsApp["Meta WhatsApp Cloud API"]
    Worker -->|HTTPS / Form| Twilio["Twilio SMS API"]
    Worker -->|HTTPS| Sentry

    Equipe -.->|HTTPS GET URL Pré-Assinada| S3
```

### Sistemas Externos Vigentes
- **App Mobile do Paciente** (cliente externo fora deste repositório): consome `/api/v1/*` via HTTPS/JSON com token Bearer.
- **Meta WhatsApp Cloud API** (`graph.facebook.com`, v18.0 padrão): canal principal de envio de lembretes ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
- **Twilio SMS API** (`api.twilio.com`): canal de fallback automático de lembretes ([ADR-005](adrs/ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
- **Sentry** (`sentry/sentry-laravel` v4): rastreamento centralizado de exceções ([ADR-003](adrs/ADR-003-monitoramento-de-erros-com-sentry.md)).

---

## 3. Componentes

### 3.1 Contêineres de Infraestrutura e Runtime
| Contêiner | Tecnologia (`docker-compose.yml` / Produção) | Responsabilidade |
| :--- | :--- | :--- |
| **`nginx`** | `nginx:1.27.5-alpine` (`docker/nginx/default.conf`) | Termina HTTP interno (porta 80/8080), serve ativos estáticos (`public/css/painel.css`), aplica `gzip`, impõe limite de upload de `20M` e encaminha requisições PHP via FastCGI (`app:9000`). |
| **`app`** | PHP 8.2-FPM + Laravel 10 (`docker/Dockerfile`) | Executa o painel web Blade SSR ([ADR-001](adrs/ADR-001-monolito-laravel-com-ssr-em-blade.md)) e a API REST `/api/v1` ([ADR-006](adrs/ADR-006-api-rest-versionada-na-url-no-monolito.md)); stateless (sem sessão ou anexos em disco local). |
| **`worker`** | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Consome assincronamente jobs da fila Redis (prioridade `notificacoes`, depois `default`) executando `EnviarLembreteAgendamento` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)). |
| **`scheduler`** | `php artisan schedule:work` | Contêiner dedicado ao agendador Laravel ([ADR-008](adrs/ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)); dispara `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()`. |
| **`postgres`** | `postgres:16.15-alpine` (Amazon RDS em produção) | Armazena todas as tabelas de domínio e autenticação no schema único `public` com discriminação lógica por `tenant_id` ([ADR-012](adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)). |
| **`redis`** | `redis:7.2.16-alpine` (Amazon ElastiCache em produção) | Broker de filas (`QUEUE_CONNECTION=redis`, [ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)), armazenamento de sessões HTTP (`SESSION_DRIVER=redis`) e cache/locks distribuídos (`CACHE_DRIVER=redis`, [ADR-010](adrs/ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md)). |
| **`s3`** | Amazon S3 em produção (`adobe/s3mock:4.7.0` em dev, bucket `horalis-anexos`) | Armazena anexos clínicos de agendamentos de forma privada com entrega por URL pré-assinada válida por 10 minutos ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)). |

### 3.2 Módulos Internos da Aplicação Laravel (`app/`)
- **Painel Web (SSR Blade — `app/Http/Controllers/*`, `resources/views/*`):** `LoginController`, `AgendaController`, `AgendamentoController`, `AnexoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController`.
- **API REST v1 (`app/Http/Controllers/Api/V1/*`, `app/Http/Resources/AgendamentoResource.php`):** `AuthController`, `HorarioController`, `AgendamentoController`.
- **Multi-Tenancy (`app/Tenancy/*`, `app/Http/Middleware/IdentificarTenant.php`):** singleton `TenantContext`, trait `BelongsToTenant`, escopo global `TenantScope` e middleware `IdentificarTenant` ([ADR-012](adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Domínio de Agenda (`app/Agenda/Disponibilidade.php`):** cálculo unificado de horários livres, detecção de conflitos e verificação de bloqueios/feriados (`config/feriados.php`), compartilhado entre o Painel e a API v1.
- **Armazenamento de Anexos (`app/Anexos/ArmazenamentoAnexos.php`):** gravação no disco `s3` sob `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}` e geração de `temporaryUrl` com validade de 10 minutos ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)).
- **Criptografia (`app/Criptografia/HashCpf.php`, `app/Rules/Cpf.php`):** geração de índice HMAC-SHA256 para busca de CPF criptografado e validação de dígitos verificadores ([ADR-011](adrs/ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)).
- **Lembretes (`app/Lembretes/*`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`):** interface `CanalLembrete`, `FabricaDeCanais`, `CanalComFallback`, `WhatsAppCloud`, `SmsTwilio`, `LogCanal`, `Telefone` (E.164) e exceção `FalhaNoEnvioDoLembrete` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md), [ADR-005](adrs/ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
- **Eventos de Domínio (`app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/*`, `app/Providers/EventServiceProvider.php`):** disparo síncrono em `Agendamento::alterarStatus()` consumido por `RegistrarMudancaDeStatus` e `AvisarListaEspera` ([ADR-013](adrs/ADR-013-eventos-de-dominio-internos-para-mudancas-de-status.md)).

---

## 4. Fluxo de Requisição

### 4.1 Requisição do Painel Web (Equipe da Clínica)
1. O navegador envia requisição HTTPS para o load balancer → `nginx` → `app` (PHP-FPM).
2. O Laravel restaura a sessão HTTP a partir do **Redis** ([ADR-010](adrs/ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md)) e o middleware `auth` valida o `User`.
3. O middleware `tenant` (`IdentificarTenant`) busca o `Tenant` correspondente a `$request->user()->tenant_id` e popula o singleton `TenantContext` ([ADR-012](adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
4. O controller consulta/grava models Eloquent; `TenantScope` injeta automaticamente `WHERE tenant_id = ?` e `BelongsToTenant` preenche `tenant_id` na criação.
5. Ao alterar status (`PATCH /agendamentos/{id}/status`), `Agendamento::alterarStatus()` salva no PostgreSQL e dispara `AgendamentoStatusAlterado` sincronamente para `RegistrarMudancaDeStatus` e `AvisarListaEspera` ([ADR-013](adrs/ADR-013-eventos-de-dominio-internos-para-mudancas-de-status.md)).
6. O controller renderiza a view Blade em HTML e devolve a resposta.

### 4.2 Requisição da API Mobile (`/api/v1`)
1. **Login (`POST /api/v1/auth/token`):** o app envia `email`, `senha`, slug da `clinica` e nome do `dispositivo`. `AuthController` carrega o `Tenant` pelo `slug`, ativa `TenantContext`, valida a senha do `Paciente` e emite um token opaco Sanctum (`personal_access_tokens`) ([ADR-007](adrs/ADR-007-autenticacao-da-api-com-laravel-sanctum.md)).
2. **Operações autenticadas:** o app envia `Authorization: Bearer <token>`. O middleware `auth:sanctum` resolve o `Paciente` no PostgreSQL e, em seguida, `IdentificarTenant` ativa `TenantContext` a partir de `$paciente->tenant_id`.
3. **Marcação / Reagendamento (`POST /api/v1/agendamentos`):** abre `DB::transaction`, aplica `lockForUpdate()` na linha de `profissionais`, valida conflito e janela livre via `App\Agenda\Disponibilidade` (retornando `409` em conflito ou `422` fora da grade), cria o agendamento e, se `reagendar_de` foi enviado, cancela o anterior via `alterarStatus(CANCELADO)`.

### 4.3 Upload e Download de Anexos (S3)
1. **Upload (`POST /agendamentos/{id}/anexos`):** `AnexoController::store` valida tipo (`pdf,jpg,jpeg,png,txt`) e tamanho (`<= 10 MB`), envia o binário ao bucket S3 privado via `ArmazenamentoAnexos::guardar()` e registra metadados em `anexos` ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)).
2. **Download (`GET /anexos/{id}`):** `AnexoController::show` valida acesso autenticado sob `TenantScope`, gera URL pré-assinada válida por 10 minutos e devolve HTTP `302` redirecionando o navegador diretamente ao S3.

### 4.4 Pipeline Assíncrono de Lembretes
1. A cada 10 minutos, o contêiner **`scheduler`** executa `lembretes:enfileirar` (com `withoutOverlapping()` no cache Redis).
2. O comando itera por cada `Tenant`, calcula `$agora = $tenant->agora()` no fuso horário da clínica e busca agendamentos ativos (`agendado`/`confirmado`) sem `lembrete_enviado_em` nas próximas 24 horas (`config/lembretes.php`).
3. Para cada agendamento, tenta adquirir lock de 1 hora no Redis (`Cache::add("lembretes:enfileirado:{$id}", true, ...)`); se livre, despacha `EnviarLembreteAgendamento` na fila `notificacoes` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)).
4. O contêiner **`worker`** consome o job (`$tries = 3`, `$timeout = 30`, `$backoff = [30, 120, 300]`) e aciona `CanalComFallback` ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)): tenta **WhatsApp Cloud API** (se `aceita_whatsapp = true` e telefone presente); se não aceito ou se falhar, aciona **SMS via Twilio** ([ADR-005](adrs/ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md)). Ao concluir, grava `lembrete_enviado_em`.

---

## 5. Modelo de Dados

Todas as tabelas residem no **schema único `public` do PostgreSQL 16** ([ADR-012](adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)). As tabelas de domínio clínico possuem chave estrangeira `tenant_id` apontando para `tenants(id)` com índice dedicado.

| Tabela | Escopo | Campos-Chave & Índices | Proteções / Observações |
| :--- | :---: | :--- | :--- |
| `tenants` | Global | `id`, `nome`, `slug` (unique), `timezone` (padrão `America/Sao_Paulo`) | Coluna `schema` removida em `2022-06-28`. |
| `users` | Por tenant | `id`, `tenant_id` (idx), `name`, `email` (unique), `password`, `papel` (`admin`/`recepcao`/`profissional`) | Autenticação do painel web. |
| `profissionais` | Por tenant | `id`, `tenant_id` (fk, idx), `nome`, `especialidade`, `registro`, `email`, `ativo` | Alvo de `lockForUpdate()` na API. |
| `servicos` | Por tenant | `id`, `tenant_id` (fk, idx), `nome`, `duracao_minutos` (padrão 30) | Define duração do slot na agenda. |
| `disponibilidades` | Por tenant | `id`, `tenant_id` (fk, idx), `profissional_id` (fk), `dia_semana`, `hora_inicio`, `hora_fim` | Faixas semanais de atendimento. |
| `bloqueios` | Por tenant | `id`, `tenant_id` (fk, idx), `profissional_id` (fk nullable), `data`, `data_fim` (nullable), `motivo` | `profissional_id = NULL` bloqueia toda a clínica. |
| `pacientes` | Por tenant | `id`, `tenant_id` (fk, idx), `nome`, `cpf` (`text`), `cpf_hash` (`varchar(64)`, idx), `telefone`, `email`, `data_nascimento`, `senha`, `aceita_whatsapp`; unique `(tenant_id, email)` | **`cpf` criptografado** (`encrypted`); **`cpf_hash` HMAC-SHA256** ([ADR-011](adrs/ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)). |
| `agendamentos` | Por tenant | `id`, `tenant_id` (fk, idx), `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status`, `notas_clinicas` (`text`), `lembrete_enviado_em`, `link_teleconsulta`, `convenio` (idx); idx `(profissional_id, inicio)` | **`notas_clinicas` criptografado** (`encrypted`, [ADR-011](adrs/ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)). Status: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`. |
| `anexos` | Por tenant | `id`, `tenant_id` (fk, idx), `agendamento_id` (fk), `caminho` (chave S3), `nome_original`, `tipo`, `tamanho` | Metadados; binário no bucket S3 ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)). |
| `lista_espera` | Por tenant | `id`, `tenant_id` (fk), `paciente_id`, `profissional_id` (nullable), `servico_id` (nullable), `data_desejada`, `observacao`, `avisado_em`; idx `(tenant_id, data_desejada)` | Atualizada por `AvisarListaEspera` em cancelamentos ([ADR-013](adrs/ADR-013-eventos-de-dominio-internos-para-mudancas-de-status.md)). |
| `personal_access_tokens` | Global (polimórfica) | `id`, `tokenable_type`, `tokenable_id`, `name`, `token` (unique), `abilities`, `last_used_at`, `expires_at` | Tokens opacos Sanctum dos pacientes ([ADR-007](adrs/ADR-007-autenticacao-da-api-com-laravel-sanctum.md)). |
| `failed_jobs` | Global | `id`, `uuid` (unique), `connection`, `queue`, `payload`, `exception`, `failed_at` | Registro de jobs falhos da fila Redis ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)). |
| `password_resets` | Global | `email` (idx), `token`, `created_at` | Tabela padrão do skeleton Laravel. |

---

## 6. Interfaces Públicas

### 6.1 Painel Web (`routes/web.php`)
- **Infraestrutura / Saúde:** `GET /health` (pública, retorna `{"status": "ok"}`, [ADR-008](adrs/ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)).
- **Autenticação:** `GET /login`, `POST /login` (middleware `guest`); `POST /logout` (middleware `auth`).
- **Rotas protegidas (`auth`, `tenant`):**
  - `GET /` (redireciona para `/agenda`) e `GET /agenda` (agenda do dia com filtros por data e profissional).
  - `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`.
  - `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` (redireciona para URL pré-assinada S3).
  - `GET /pacientes` (paginado, filtro `q` via `ilike`), `GET /pacientes/busca` (busca exata por `cpf_hash`), `GET /pacientes/{id}`, `POST /pacientes`.
  - `GET /profissionais`, `GET /lista-espera`.

### 6.2 API REST v1 (`routes/api.php`, prefixo `/api/v1` — [ADR-006](adrs/ADR-006-api-rest-versionada-na-url-no-monolito.md))
- `POST /api/v1/auth/token` (pública): autentica paciente (`email`, `senha`, `clinica`, `dispositivo?`) e retorna `201` com token Bearer Sanctum ([ADR-007](adrs/ADR-007-autenticacao-da-api-com-laravel-sanctum.md)).
- **Rotas protegidas (`auth:sanctum`, `tenant`):**
  - `GET /api/v1/horarios`: lista horários livres (`profissional_id`, `servico_id`, `data >= hoje` no fuso da clínica).
  - `GET /api/v1/agendamentos`: lista paginada (20/página) dos agendamentos do paciente autenticado.
  - `POST /api/v1/agendamentos`: cria novo agendamento ou reagenda (`reagendar_de` opcional); retorna `201`, `409` (conflito) ou `422` (fora da grade).
  - `DELETE /api/v1/agendamentos/{id}`: cancela agendamento do próprio paciente (`204 No Content`, ou `404` se pertencer a outro paciente/clínica).

### 6.3 Comandos CLI (Artisan — `app/Console/Commands/`)
- `php artisan lembretes:enfileirar` — agendado a cada 10 min no `scheduler` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)).
- `php artisan relatorios:faltas {clinica} {--mes=AAAA-MM}` — gera relatório tabular de taxa de faltas por profissional.
- `php artisan pacientes:criptografar` — comando idempotente legado de conversão de `cpf` e `notas_clinicas` ([ADR-011](adrs/ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)).

---

## 7. Escalabilidade

- **Camada Web/API stateless:** a externalização de anexos para o S3 ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)) e de sessões/cache para o Redis ([ADR-010](adrs/ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md)), somada ao suporte a proxy reverso (`TrustProxies`) e `/health` ([ADR-008](adrs/ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)), permite escalar horizontalmente instâncias de `app` atrás de balanceador de carga.
- **Processamento assíncrono desacoplado:** o enfileiramento no `scheduler` leva poucos segundos e o envio de lembretes pode escalar multiplicando processos `worker` consumindo a fila `notificacoes` no Redis ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)), protegido por lock de deduplicação em cache.
- **Crescimento de clínicas sem gargalo de deploy:** a unificação em schema único `public` ([ADR-012](adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)) tornou as migrations $O(1)$ em relação ao número de clínicas, viabilizando o salto de 380 clínicas (2022) para 900 clínicas ativas (2025).
- **Gargalos futuros esperados:** banco PostgreSQL único (instância RDS) sem réplicas de leitura configuradas; execução de `lembretes:enfileirar` percorrendo tenants sequencialmente em processo único; ausência de particionamento ou busca indexada avançada para tabelas que cresçam muito (`agendamentos`, `pacientes`).

---

## 8. Segurança

- **Isolamento Multi-Tenant:** middleware `IdentificarTenant` + `TenantScope` (global scope em todos os models da clínica) garantem isolamento lógico por `tenant_id`, coberto por suíte automatizada (`IsolamentoEntreClinicasTest`, `IdentificarTenantTest`, [ADR-012](adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)). Na API, o tenant vem exclusivamente do dono do token autenticado, impedindo spoofing por cabeçalho.
- **Autenticação dupla:** painel web usa sessões Laravel em Redis com proteção CSRF (`VerifyCsrfToken`), cookies criptografados (`EncryptCookies`) e regeneração de sessão no login/logout; API v1 usa tokens Bearer opacos Sanctum revogáveis no banco ([ADR-007](adrs/ADR-007-autenticacao-da-api-com-laravel-sanctum.md)). Senhas de `User` e `Paciente` usam cast `hashed` (bcrypt/Argon2 do Laravel).
- **Proteção de Dados Sensíveis (LGPD):** `pacientes.cpf` e `agendamentos.notas_clinicas` são criptografados em nível de campo pela aplicação (`encrypted`) com `APP_KEY`; a busca por CPF usa `cpf_hash` calculado com `HMAC-SHA256` e chave `CPF_HASH_KEY` mantida fora do banco ([ADR-011](adrs/ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md)). `Paciente::$hidden` oculta `cpf`, `cpf_hash`, `senha` e `remember_token` da serialização padrão.
- **Privacidade de Anexos:** bucket S3 sem acesso público, criptografado em repouso, com role IAM restrita a `put`/`get` e download exclusivamente por URL pré-assinada válida por 10 minutos ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)).
- **Minimização de terceiros:** integração direta com a WhatsApp Cloud API da Meta sem intermediário BSP ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)) e consentimento explícito (`aceita_whatsapp`).

---

## 9. Observabilidade

- **Monitoramento de Exceções:** `sentry/sentry-laravel` v4 captura exceções não tratadas em `App\Exceptions\Handler` (web, API e worker) com `SENTRY_LARAVEL_DSN` e suporte a `SENTRY_TRACES_SAMPLE_RATE` ([ADR-003](adrs/ADR-003-monitoramento-de-erros-com-sentry.md)).
- **Logging:** configurado via `LOG_CHANNEL=stderr` (`.env.example`), compatível com coleta centralizada de logs em contêineres. Eventos críticos registrados:
  - Transições de status de agendamento via `RegistrarMudancaDeStatus` (`agendamento_id`, `tenant_id`, `de`, `para`, `usuario_id`, [ADR-013](adrs/ADR-013-eventos-de-dominio-internos-para-mudancas-de-status.md)).
  - Falhas parciais de canal em `CanalComFallback` (`Log::warning` com canal, `paciente_id` e mensagem de erro).
  - Avisos de lista de espera em `AvisarListaEspera` (`Log::info`).
- **Filas e Saúde:** falhas definitivas de jobs (após 3 tentativas com backoff de 30s, 120s e 300s) são persistidas na tabela `failed_jobs` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)). O endpoint `GET /health` fornece sonda de disponibilidade HTTP para o balanceador de carga ([ADR-008](adrs/ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)).

---

## 10. Riscos

Os riscos abaixo foram identificados diretamente na inspeção do código vigente (`HEAD`) e nas lacunas das fontes — registrados aqui para governança técnica (sem alterar o código fora do escopo):

| Severidade | Risco Identificado | Evidência no Código / Fontes |
| :---: | :--- | :--- |
| **Alta** | **Bypass silencioso de isolamento multi-tenant fora de requisições HTTP:** `TenantScope::apply()` só adiciona `WHERE tenant_id = ?` quando `TenantContext::ativo()` é verdadeiro. Qualquer consulta em jobs, comandos CLI, listeners futuros ou `DB::table` sem filtro explícito pode acessar dados de todas as clínicas. Além disso, `tenant_id` foi criado como `nullable` nas tabelas migradas. | `app/Tenancy/TenantScope.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| **Alta** | **Ausência de estratégia de rotação de chaves (`APP_KEY` e `CPF_HASH_KEY`):** a criptografia de `cpf` e `notas_clinicas` e o cálculo de `cpf_hash` dependem diretamente de chaves estáticas no ambiente, sem versionamento de chave nem procedimento documentado de rotação/recriptografia. | `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php` |
| **Média** | **Tokens Sanctum sem expiração nem endpoint de logout/revogação na API:** `config/sanctum.php` define `'expiration' => null` e `routes/api.php` não expõe rota para revogar o token do dispositivo. | `config/sanctum.php`, `routes/api.php` |
| **Média** | **Assimetria de concorrência na criação de agendamentos:** a API (`/api/v1/agendamentos`) usa `DB::transaction` + `Profissional::lockForUpdate()`, mas o Painel Web (`AgendamentoController::store`) verifica conflito e insere sem lock pessimista, permitindo condição de corrida em marcações simultâneas. | `app/Http/Controllers/Api/V1/AgendamentoController.php` vs `app/Http/Controllers/AgendamentoController.php` |
| **Média** | **Ponto único de concentração no Redis:** filas (`notificacoes`, `default`), sessões web e cache/locks compartilham a mesma instância Redis; falha ou evicção de memória impacta simultaneamente login do painel, deduplicação e entrega de lembretes. | `.env.example`, `config/queue.php`, `config/session.php`, `config/cache.php` |
| **Média** | **`AvisarListaEspera` incompleto e execução síncrona de listeners:** ao cancelar um agendamento, o listener apenas grava `avisado_em` e `Log::info` sem enviar aviso real ao paciente ou recepção; além disso, listeners síncronos aumentam a latência das rotas de cancelamento/alteração de status. | `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php` |
| **Média** | **Falha garantida de lembrete para pacientes sem telefone:** após a remoção do `EmailCanal` (`5b4aca3`), tanto `WhatsAppCloud` quanto `SmsTwilio` exigem telefone; pacientes cadastrados sem telefone geram `FalhaNoEnvioDoLembrete` e consomem 3 retentativas antes de ir para `failed_jobs`. | `app/Lembretes/CanalComFallback.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php` |
| **Baixa** | **Contexto documental legado desatualizado e comando pontual remanescente:** `docs/ARQUITETURA.md` (2019) ainda descreve VPS, schema por clínica, disco local e GraphQL, podendo confundir novos desenvolvedores e agentes de IA; o comando pontual `pacientes:criptografar` segue presente em `app/Console/Commands/`. | `docs/ARQUITETURA.md`, `app/Console/Commands/CriptografarDadosPacientes.php` |
| **Baixa** | **Health check superficial (`GET /health`):** retorna `200 {"status": "ok"}` sem verificar conectividade com PostgreSQL ou Redis, podendo manter uma instância degradada em rotação no load balancer. | `routes/web.php` |
