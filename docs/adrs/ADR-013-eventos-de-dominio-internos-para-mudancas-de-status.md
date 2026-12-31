# ADR-013: Eventos de domínio internos para mudanças de status de agendamento

- **Status:** Accepted
- **Date:** 2022-10-04

## Contexto

Até outubro de 2022, alterações de status de um agendamento (como confirmar, cancelar, marcar como realizado ou falta) eram gravadas diretamente nos controllers do painel e da API sem um mecanismo centralizado de publicação de eventos de domínio para reagir a essas transições.

Entre `2022-10-04` e `2022-10-06`, Marcos Teixeira introduziu o método `Agendamento::alterarStatus()`, o evento `App\Events\AgendamentoStatusAlterado` e o primeiro listener (`RegistrarMudancaDeStatus`), registrados em `EventServiceProvider`. Mais de um ano depois, em `2023-11-14`, Juliana Prado acoplou um segundo listener ao mesmo evento (`AvisarListaEspera`) para reagir a cancelamentos.

- **Needs Input:** Não existe nenhum rastro em `contexto/` (nem atas, nem Slack, nem e-mails) explicando o motivo de negócio ou arquitetural que originou a introdução desse mecanismo de eventos em outubro de 2022 (por exemplo, se havia requisito de auditoria de status para suporte/clínicas ou planejamento antecipado de múltiplos consumidores como a lista de espera).

## Opções Consideradas

- **Needs Input:** As fontes não registram quais alternativas foram avaliadas em outubro de 2022 (por exemplo, chamadas diretas nos controllers/serviços, Eloquent Model Observers em `updating`/`updated`, ou listeners assíncronos via `ShouldQueue` na fila Redis).

## Decisão

Adotar o **barramento de eventos internos síncronos do Laravel** para desacoplar reações a transições de status do agendamento:
- Centralização da transição de estado em `Agendamento::alterarStatus(string $status)`, que persiste a mudança e dispara `AgendamentoStatusAlterado::dispatch($this, $anterior)` (`8aad4ed`), utilizado tanto pelo painel web (`AgendamentoController::updateStatus`) quanto pela API (`Api\V1\AgendamentoController::destroy` e reagendamento em `store`).
- Registro explícito de listeners em `App\Providers\EventServiceProvider::$listen` (com `shouldDiscoverEvents()` retornando `false`):
  - `RegistrarMudancaDeStatus` (`9c5c3ab`) — grava log estruturado (`agendamento_id`, `tenant_id`, `de`, `para`, `usuario_id`).
  - `AvisarListaEspera` (`3f24942`) — ao detectar transição para `cancelado`, localiza entradas pendentes compatíveis na `lista_espera`, marca `avisado_em` e registra em log.

## Consequências

### Positivas
- Desacoplamento entre a ação que altera o status (painel ou API) e os efeitos colaterais de domínio, comprovado quando `AvisarListaEspera` foi adicionado em `2023-11-14` sem modificar nenhum controller.
- Garantia de consistência de comportamento entre painel Blade e API `/api/v1` sempre que ambos passam por `Agendamento::alterarStatus()`.

### Negativas
- Todos os listeners atuais são síncronos (não implementam `ShouldQueue`): efeitos colaterais mais pesados ou chamadas externas adicionados no futuro impactariam diretamente a latência da requisição HTTP.
- Alterações diretas no atributo `status` via `update()`/`save()` que contornem `alterarStatus()` não disparam o evento.
- `AvisarListaEspera` atualmente apenas atualiza `avisado_em` e registra `Log::info`, sem disparar notificação ativa ao paciente ou à recepção.
- **Needs Input:** Não há rastro indicando se havia plano de evoluir `AvisarListaEspera` para disparo via `CanalLembrete` ou fila assíncrona.

## Evidências

- **Commits:**
  - `8aad4ed` (`2022-10-04`) — criação de `AgendamentoStatusAlterado` e `Agendamento::alterarStatus()`.
  - `9c5c3ab` (`2022-10-06`) — criação do listener `RegistrarMudancaDeStatus` e registro em `EventServiceProvider`.
  - `3f24942` (`2023-11-14`) — criação do segundo listener `AvisarListaEspera` para cancelamentos.
- **Arquivos:**
  - `app/Events/AgendamentoStatusAlterado.php`
  - `app/Listeners/RegistrarMudancaDeStatus.php`
  - `app/Listeners/AvisarListaEspera.php`
  - `app/Providers/EventServiceProvider.php`
  - `app/Models/Agendamento.php`
  - `app/Http/Controllers/AgendamentoController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
- **Rastros:**
  - Nenhum rastro documental em `contexto/` ou `docs/` (lacuna registrada como `Needs Input`, coerente com `contexto/LEIA-ME.md`).
