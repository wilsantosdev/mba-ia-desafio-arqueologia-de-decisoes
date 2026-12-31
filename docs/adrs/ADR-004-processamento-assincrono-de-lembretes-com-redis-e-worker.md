# ADR-004: Processamento assíncrono de lembretes com fila Redis e worker dedicado

- **Status:** Accepted
- **Date:** 2020-02-12

## Contexto

No MVP de 2019 (`2187466`, `docs/ARQUITETURA.md`), o envio de lembretes de consulta era feito de forma síncrona pelo comando `php artisan lembretes:enviar`, disparado a cada 10 minutos via cron. Com apenas três clínicas parceiras, o comando rodava em ~20 segundos.

Em `2020-02-11`, conforme registrado em `#arquitetura`, a Clínica Movimento reclamou repetidamente que pacientes estavam recebendo o mesmo lembrete duas ou três vezes. A investigação nos logs mostrou que o comando `lembretes:enviar` levou **14 minutos** para concluir devido ao envio síncrono (uma conexão SMTP por e-mail) e à lentidão do servidor SMTP da VPS à tarde. Como o cron disparava uma nova execução a cada 10 minutos, duas execuções se sobrepunham e selecionavam os mesmos agendamentos.

## Opções Consideradas

1. **Apenas `withoutOverlapping()` no scheduler (mantendo envio síncrono)** — descartada como solução definitiva por Juliana Prado e Rafael Lima porque evitaria duplicação pulando a execução seguinte, mas não resolveria a lentidão e causaria atrasos acumulados nos lembretes.
2. **Fila do Laravel com driver `database` (tabela `jobs` no PostgreSQL)** — sugerida por Marcos Teixeira pela simplicidade de não subir novo serviço, mas descartada por Rafael Lima porque o polling/locking contínuo do worker sobrecarregaria o PostgreSQL (já apertado na VPS à tarde) e gerava dúvida sobre em qual schema (`public` vs `clinica_<slug>`) a tabela `jobs` ficaria.
3. **Fila gerenciada com AWS SQS** — mencionada por Juliana Prado, mas descartada por Rafael Lima porque a Horalis ainda rodava em VPS única e não tinha conta na AWS naquele momento.
4. **Fila do Laravel com Redis e worker dedicado** — escolhida por ser leve, desacoplar o agendamento do envio real e isolar o processamento em um contêiner separado.

## Decisão

Desacoplar o disparo de lembretes usando **Redis** como broker de filas do Laravel e um **worker dedicado**:
- O comando agendado passa a ser `lembretes:enfileirar` (executado a cada 10 minutos com `withoutOverlapping()`), responsável apenas por identificar agendamentos elegíveis e despachar jobs.
- Cada lembrete é processado de forma assíncrona pelo job `EnviarLembreteAgendamento` na fila dedicada `notificacoes` (separada da fila `default`).
- Adicionada trava de deduplicação em cache por agendamento (`Cache::add("lembretes:enfileirado:{$id}", ...)`) para evitar reenfileiramento duplicado caso o worker atrase (`8142e75`), além da tabela `failed_jobs` para registro de falhas (`6252025`).
- O worker roda em processo/contêiner dedicado (`worker`), inicialmente gerenciado por Supervisor na VPS e posteriormente como contêiner próprio na infraestrutura atual. *(Nota evolutiva: em `2024-03-12`, via `83763e2`, os parâmetros operacionais foram ajustados para `$timeout = 30`, `$tries = 3` e `$backoff = [30, 120, 300]` no job e `--tries=3 --timeout=60` no worker.)*

## Consequências

### Positivas
- Queda drástica no tempo do comando agendado (de ~14 minutos para cerca de 3 segundos em `2020-02-17`), eliminando sobreposição e lembretes duplicados.
- Resiliência a instabilidades temporárias de provedores externos: jobs falhos ficam retidos para retentativa e reprocessamento (`queue:retry`), o que inclusive permitiu reprocessar lembretes após o incidente de `2022-04-12`.
- Infraestrutura de Redis introduzida aqui viabilizou posteriormente a centralização de sessões HTTP e cache ([ADR-010](ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md)) e a evolução multi-canal de lembretes ([ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md)).

### Negativas
- Novo componente de infraestrutura stateful (Redis) e processo adicional (`worker`) para operar, monitorar e configurar corretamente (alinhando `timeout` do job, `--timeout` do worker e `retry_after` da conexão Redis).
- Possibilidade de falha silenciosa ou acúmulo em `failed_jobs` caso o worker pare ou o provedor externo fique instável sem monitoramento adequado.

## Evidências

- **Commits:**
  - `2187466` (`2019-06-04`) — implementação síncrona original (`EnviarLembretes`) substituída por esta decisão.
  - `e4cf1d5` (`2020-02-12`) — adição de Redis e contêiner/supervisor de worker.
  - `2fb26b9` (`2020-02-13`) — criação do job `EnviarLembreteAgendamento`.
  - `d79772d` (`2020-02-17`) — substituição de `lembretes:enviar` por `lembretes:enfileirar`.
  - `6252025` (`2020-02-19`) — tabela `failed_jobs`.
  - `8142e75` (`2020-02-27`) — trava em cache para evitar lembretes duplicados na fila.
  - `83763e2` (`2024-03-12`) — ajuste posterior de `timeout`, `tries` e `backoff`.
- **Arquivos:**
  - `app/Console/Commands/EnfileirarLembretes.php`
  - `app/Console/Kernel.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `config/queue.php`
  - `docker-compose.yml`
  - `database/migrations/2019_08_19_000000_create_failed_jobs_table.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2020-02-11` a `2020-02-18`, e `2024-03-12`)
  - `docs/ARQUITETURA.md` (descreve o envio síncrono anterior)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (evidência de reprocessamento via Redis/`queue:retry`)
