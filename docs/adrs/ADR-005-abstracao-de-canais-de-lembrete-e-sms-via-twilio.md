# ADR-005: Abstração de canais de lembrete (`CanalLembrete`) e adoção de SMS via Twilio

- **Status:** Accepted
- **Date:** 2020-03-10
- **Relações:**
  - `depends on` [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)
  - `amended by` [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Em `2020-03-10`, Helena Duarte relatou em `#arquitetura` que conversou com seis clínicas naquela semana e recebeu feedback unânime: pacientes não abriam os e-mails de lembrete. A Odonto Vila Mariana mediu aumento da taxa de faltas para **22% em fevereiro de 2020**. As clínicas pediam lembretes por **SMS** e muitas já mencionavam interesse futuro em **WhatsApp**.

Até aquele momento, o job `EnviarLembreteAgendamento` ([ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)) estava acoplado diretamente ao envio de e-mail via `Mail::to(...)` (`LembreteConsulta`).

## Opções Consideradas

1. **Permanecer apenas com e-mail, ajustando texto e cadência (24h e 2h antes)** — sugerida por Marcos Teixeira, mas descartada por Helena Duarte e Rafael Lima porque o problema era o paciente não abrir e-mail, não o horário de disparo.
2. **Adotar WhatsApp oficial imediatamente** — descartada naquele momento porque, segundo Juliana Prado, a API oficial do WhatsApp em 2020 era burocrática e mais demorada para colocar no ar do que SMS.
3. **Chamar a API do Twilio diretamente dentro do job `EnviarLembreteAgendamento`** — descartada por Rafael Lima para atender ao pedido de Helena de deixar o sistema preparado para incluir WhatsApp no futuro sem reescrever o fluxo de envio.
4. **Criar interface `CanalLembrete` e implementar SMS via Twilio (mantendo e-mail como implementação)** — escolhida por combinar entrega rápida do SMS com extensibilidade para novos canais.
5. **Needs Input:** As fontes registram apenas que Rafael olhou o Twilio pela API simples e disponibilidade de número brasileiro; não há evidência sobre quais outros provedores de SMS foram comparados nem sobre o comparativo de custos (a planilha mencionada por Marcos em `2020-03-11` não foi exportada).

## Decisão

Desacoplar o mecanismo de entrega de lembretes do job por meio da interface **`CanalLembrete`** (`app/Lembretes/CanalLembrete.php`) e adotar **SMS via Twilio** como novo canal de produção:
- `EnviarLembreteAgendamento` passa a depender da abstração `CanalLembrete` injetada pelo container de serviços (`AppServiceProvider`), sem conhecer detalhes do provedor.
- O envio por e-mail torna-se uma implementação (`EmailCanal`), o SMS via Twilio outra (`SmsTwilio`), e posteriormente `LogCanal` (`8e6ba6a`) atende ao ambiente de desenvolvimento.
- Inicialmente, um único canal global era selecionado via configuração de ambiente (`config/lembretes.php` / `.env`), evitando complexidade de configuração por clínica naquele estágio.

Esta decisão foi **parcialmente alterada (emendada)** em `2023-09-12` pela [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md), que preservou a interface `CanalLembrete` e o `SmsTwilio`, mas substituiu o modelo de canal único global por uma cadeia com fallback (`WhatsAppCloud` como principal + `SmsTwilio` como fallback) e levou à remoção posterior de `EmailCanal`.

## Consequências

### Positivas
- Extensibilidade comprovada na prática: em 2023, a entrada do WhatsApp Cloud API com fallback para SMS reutilizou diretamente a interface `CanalLembrete` quase sem alterações no job (como Juliana Prado celebrou em `#geral` em `2023-09-12`: *"a interface de 2020 se pagou"*).
- Entrega rápida de SMS para as clínicas usando provedor externo consolidado, com isolamento fácil para desenvolvimento/testes (`LogCanal`).

### Negativas
- Introdução de custo variável por mensagem enviada (SMS via Twilio) e dependência de API externa sujeita a instabilidades/timeouts (como ocorreu em `2024-03-12`).
- Necessidade de normalização de números de telefone brasileiros (DDD/E.164 — bug corrigido em `13eb367`).
- Eficácia do SMS frente às faltas ainda limitada (taxa de 18% no piloto de 2023) e custo por mensagem elevado, motivando a emenda de 2023 ([ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).

## Evidências

- **Commits:**
  - `850b301` (`2020-03-10`) — criação da interface `CanalLembrete` e `EmailCanal`.
  - `8aad430` (`2020-03-12`) — implementação de `SmsTwilio` e `config/lembretes.php`.
  - `ecca671` (`2020-03-16`) — configuração dos lembretes via `.env`.
  - `4c4d6a8` (`2020-05-06`) — testes dos canais de lembrete.
  - `8e6ba6a` (`2020-07-08`) — adição do `LogCanal` para desenvolvimento.
- **Arquivos:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `app/Lembretes/Canais/LogCanal.php`
  - `app/Lembretes/Canais/EmailCanal.php` *(removido em `5b4aca3`)*
  - `config/lembretes.php`
  - `app/Providers/AppServiceProvider.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2020-03-10` a `2020-03-16`)
  - `contexto/slack/geral.md` (`2023-09-12` — validação retrospectiva do valor da interface `CanalLembrete`)
