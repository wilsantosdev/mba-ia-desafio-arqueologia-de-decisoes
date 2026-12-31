# ADR-008: Migração da VPS única para infraestrutura gerenciada na AWS com scheduler isolado

- **Status:** Accepted
- **Date:** 2021-06-07

## Contexto

Desde o lançamento do MVP em 2019 (`docs/ARQUITETURA.md`, `48fa4b5`), toda a produção da Horalis rodava em uma única VPS gerenciada manualmente pelo CTO (Nginx, PHP-FPM, PostgreSQL, cron, e posteriormente Redis e Supervisor), com deploy via `scripts/deploy.sh`. Em maio de 2020 (`contexto/slack/arquitetura.md`), já havia sinais de pressão operacional na VPS (disco chegando a 85% por dumps antigos e Postgres apertado no período da tarde).

Entre maio e junho de 2021, a infraestrutura foi migrada da VPS para a **AWS** (com serviços gerenciados e suporte a múltiplas instâncias atrás de balanceador de carga), e Thiago Fonseca foi contratado para cuidar de infraestrutura. Conforme avisado por Camila Rocha em `contexto/LEIA-ME.md`, esta é uma das decisões que aparecem nos rastros apenas depois de tomadas: em `2021-06-07`, Rafael Lima apenas anunciou no `#arquitetura` que a migração para a AWS havia sido concluída na sexta-feira anterior.

- **Needs Input:** Não há rastro explicando o gatilho específico que determinou o momento da migração (maio/junho de 2021), o volume de clínicas na data exata da virada, nem o orçamento aprovado.

## Opções Consideradas

- **Needs Input:** Os rastros não registram quais provedores de nuvem ou topologias alternativas foram avaliados antes da escolha pela AWS (por exemplo, escalar verticalmente a VPS, DigitalOcean Managed, Google Cloud ou Azure), nem se foram consideradas alternativas ao contêiner dedicado de scheduler (`schedule:work`) como EventBridge/cron gerenciado.

## Decisão

Desativar a VPS única e migrar a operação da Horalis para **infraestrutura gerenciada na AWS** preparada para execução horizontal em contêineres:
- Banco de dados PostgreSQL gerenciado no **Amazon RDS** e Redis gerenciado no **Amazon ElastiCache** (`contexto/slack/arquitetura.md`, `docs/postmortems/2022-04-12-deploy-travado.md`).
- Aplicação Laravel preparada para rodar atrás de **Load Balancer** (`TrustProxies` configurado em `69b2887`) e monitorada por endpoint dedicado `GET /health` (`3f8c39d`).
- Remoção dos scripts de operação da VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` em `cad4e26`).
- Isolamento do agendador de tarefas (`php artisan schedule:work`) em um **contêiner próprio** (`scheduler` em `docker-compose.yml`, commit `d93c79b`), desacoplando-o das réplicas da aplicação web.

## Consequências

### Positivas
- Eliminação do ponto único de operação manual na VPS (backups, patches de banco/Redis e failover básico passam para serviços gerenciados RDS e ElastiCache).
- Base pronta para escalar a aplicação horizontalmente atrás do balanceador de carga com checagem automática de saúde (`/health`) e scheduler desacoplado das instâncias web.
- Habilitou o uso posterior de serviços nativos do ecossistema AWS, como Amazon S3 para anexos ([ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)).

### Negativas
- Aumento imediato da complexidade operacional e do custo de nuvem, exigindo dedicação de engenharia de infraestrutura (contratação de Thiago Fonseca) e atenção a limites de instâncias gerenciadas (como limite de conexões do RDS citado na ata de `2022-05-20`).
- A transição para múltiplas instâncias da aplicação expôs rapidamente o estado local remanescente (anexos em disco e sessões em arquivo), provocando o incidente de agosto de 2021 resolvido por [ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md) e [ADR-010](ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md).
- **Needs Input:** O modelo exato de orquestração em produção na AWS (ECS, EKS ou EC2 + Docker) e o desenho da pipeline de CI/CD não constam no repositório nem nos rastros.

## Evidências

- **Commits:**
  - `48fa4b5` (`2019-06-25`) — scripts originais de deploy e crontab na VPS.
  - `69b2887` (`2021-05-11`) — configuração de `TrustProxies` para rodar atrás de load balancer.
  - `cad4e26` (`2021-06-08`) — remoção de `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
  - `d93c79b` (`2021-06-15`) — inclusão do serviço `scheduler` (`php artisan schedule:work`) em contêiner próprio no `docker-compose.yml`.
  - `3f8c39d` (`2021-06-22`) — adição da rota `GET /health`.
- **Arquivos:**
  - `app/Http/Middleware/TrustProxies.php`
  - `docker-compose.yml`
  - `routes/web.php`
  - `tests/Feature/HealthTest.php`
  - `scripts/deploy.sh` *(removido em `cad4e26`)*
  - `scripts/crontab` *(removido em `cad4e26`)*
  - `scripts/supervisor/horalis-worker.conf` *(removido em `cad4e26`)*
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-06-07` — registro pós-fato da migração concluída)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura": RDS, ElastiCache, balanceador, duas instâncias e pipeline)
  - `contexto/LEIA-ME.md` (observação sobre decisões registradas apenas após tomadas)
