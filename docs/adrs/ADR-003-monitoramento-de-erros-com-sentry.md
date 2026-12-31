# ADR-003: Monitoramento de erros centralizado com Sentry

- **Status:** Accepted
- **Date:** 2019-09-10

## Contexto

Em julho de 2019 o MVP entrou em produção para as primeiras clínicas parceiras. Em agosto de 2019 (`abd9fdd`) a aplicação passou a usar log diário em arquivo, mas não havia plataforma externa de captura e agregação de exceções não tratadas.

Em `2019-09-10`, Rafael Lima adicionou a integração do **Sentry** à aplicação Laravel (`2bc64ae`), configurando o envio de exceções não tratadas a partir do `Handler` global. A integração permanece ativa até o estado atual do repositório, tendo sido atualizada para `sentry/sentry-laravel` v4 em `2024-09-24` (`4e03756`).

- **Needs Input:** Não há nenhum rastro em `contexto/` ou `docs/` explicando o gatilho exato que motivou a adoção do Sentry em setembro de 2019 (por exemplo, se houve algum incidente específico em produção que não foi percebido pelos logs locais).

## Opções Consideradas

- **Needs Input:** As fontes não registram quais alternativas ao Sentry foram avaliadas em 2019 (por exemplo, Bugsnag, Rollbar, Flare, Datadog ou manter apenas logs locais) nem os critérios de custo, plano ou requisitos de privacidade considerados na escolha.

## Decisão

Adotar o **Sentry** (via pacote oficial `sentry/sentry-laravel`) como serviço externo de monitoramento e rastreamento de exceções da aplicação:
- Configuração dedicada em `config/sentry.php` alimentada por `SENTRY_LARAVEL_DSN` e `SENTRY_TRACES_SAMPLE_RATE` em `.env.example`.
- Captura centralizada de exceções não tratadas no callback `reportable` de `app/Exceptions/Handler.php` (`Integration::captureUnhandledException($e)`).

## Consequências

### Positivas
- Detecção rápida e agrupamento automático de erros em produção — comprovado no incidente de `2022-04-12` (`docs/postmortems/2022-04-12-deploy-travado.md`), em que o Sentry alertou em dois minutos sobre o volume de `SQLSTATE[42703]: Undefined column` e permitiu acompanhar o fim dos erros 500.
- Visibilidade centralizada independente do número de instâncias da aplicação, essencial após a migração para múltiplas instâncias atrás de load balancer.

### Negativas
- Dependência de um serviço SaaS externo para observabilidade de erros (custo recorrente e gestão de cota de eventos).
- Necessidade de governança sobre dados enviados em stack traces/contextos para evitar vazamento acidental de dados sensíveis de pacientes sob a LGPD.
- **Needs Input:** Os rastros não informam se políticas de scrubbing/filtragem de PII no Sentry foram formalmente revisadas com a DPO.

## Evidências

- **Commits:**
  - `2bc64ae` (`2019-09-10`) — adição do Sentry (`config/sentry.php`, `app/Exceptions/Handler.php`, `composer.json`, `.env.example`).
  - `4e03756` (`2024-09-24`) — atualização para `sentry/sentry-laravel` v4.
- **Arquivos:**
  - `config/sentry.php`
  - `app/Exceptions/Handler.php`
  - `composer.json`
  - `.env.example`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md` (menção operacional ao papel do Sentry na detecção e no alerta de 500 eventos/5 min)
  - `contexto/slack/arquitetura.md` (`2022-04-12`, `2022-06-27` — uso operacional do Sentry; sem registro da decisão original de 2019)
