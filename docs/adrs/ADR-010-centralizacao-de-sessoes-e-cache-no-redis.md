# ADR-010: Centralização de sessões HTTP e cache no Redis

- **Status:** Accepted
- **Date:** 2021-08-10
- **Relações:**
  - `depends on` [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)
  - `depends on` [ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)
  - `relates to` [ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)

## Contexto

Desde o MVP de 2019 (`docs/ARQUITETURA.md`), as sessões do painel web da equipe da clínica eram armazenadas no driver padrão do Laravel em arquivo local (`storage/framework/sessions`), assim como o cache (`CACHE_DRIVER=file`).

No mesmo incidente de `2021-08-10` desencadeado pela ativação da segunda instância da aplicação atrás do balanceador de carga na AWS ([ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)), usuários do painel passaram a ser desconectados subitamente ("gente sendo deslogada do nada") sempre que o balanceador direcionava uma requisição para a outra instância sem o arquivo de sessão correspondente.

A Horalis já operava Redis gerenciado (Amazon ElastiCache) desde a adoção das filas assíncronas ([ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)) e da migração para a AWS.

## Opções Consideradas

1. **Mover sessões HTTP (e cache padrão) para o Redis já existente no ElastiCache** — proposta por Rafael Lima em `2021-08-10` no mesmo movimento da migração de anexos para o S3 ([ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)), aproveitando a conexão Redis já provisionada com baixa latência e sem custo de nova infraestrutura.
2. **Needs Input:** Os rastros não registram se alternativas como *sticky sessions* (afinidade de sessão no balanceador de carga), driver `database` no PostgreSQL ou driver `cookie` foram avaliadas antes de escolher o Redis.

## Decisão

Alterar os drivers padrão de sessão e cache da aplicação de `file` para **`redis`**:
- `SESSION_DRIVER=redis` (em `config/session.php` e `.env.example`, com `SESSION_LIFETIME=120`).
- `CACHE_DRIVER=redis` (em `config/cache.php` e `.env.example`), garantindo que locks de cache (como a trava de deduplicação de lembretes `Cache::add` em `EnfileirarLembretes`) e sessões web sejam compartilhados entre todas as instâncias da aplicação e o scheduler.

## Consequências

### Positivas
- Torna os contêineres da aplicação Laravel efetivamente stateless (em conjunto com [ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-urls-pre-assinadas.md)), permitindo balanceamento livre entre múltiplas instâncias sem perda de login.
- Reutiliza o ElastiCache já existente, sem introduzir novo serviço para operar nem adicionar carga de escrita de sessões ao PostgreSQL.
- Garante consistência distribuída do cache (incluindo travas de deduplicação de filas e `withoutOverlapping()`).

### Negativas
- Aumenta a criticidade do Redis: uma indisponibilidade ou reinício sem persistência do ElastiCache derruba simultaneamente as sessões ativas do painel web, o cache e o enfileiramento de lembretes.
- Compartilhamento da mesma instância/conexão Redis para três papéis distintos (filas, sessões e cache), exigindo atenção a políticas de evicção e uso de memória.

## Evidências

- **Commits:**
  - `4e96d46` (`2021-08-17`) — alteração dos drivers padrão de `session` e `cache` para `redis`.
- **Arquivos:**
  - `config/session.php`
  - `config/cache.php`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-08-10` e `2021-08-18`)
  - `docs/ARQUITETURA.md` (descreve sessões anteriores em arquivo `storage/framework/sessions`)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (confirma Redis gerenciado no ElastiCache atendendo fila e sessões)
