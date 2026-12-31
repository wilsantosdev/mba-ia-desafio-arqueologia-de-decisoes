# ADR-015: WhatsApp Cloud API (Meta) direta como canal principal de lembretes com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Relações:**
  - `amends` [ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md)
  - `depends on` [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)

## Contexto

Desde março de 2020 ([ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md)), a Horalis enviava lembretes por um canal único configurado no ambiente (SMS via Twilio), sobre a fila assíncrona Redis ([ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis-e-worker.md)). Embora o SMS fosse superior ao e-mail original, apresentava custo elevado por mensagem e menor taxa de leitura pelos pacientes (taxa de faltas de **18%** medida no piloto de julho–agosto de 2023).

Um piloto realizado em 40 clínicas entre julho e agosto de 2023 demonstrou que o envio de lembretes via WhatsApp reduziu a taxa de faltas de **18% para 11%**. Em `2023-09-12`, Rafael Lima anunciou em `#geral` a ativação do WhatsApp como canal principal em todas as clínicas, com SMS mantido como fallback automático.

## Opções Consideradas

1. **Manter apenas SMS via Twilio** — descartada pelo custo por mensagem e pelo desempenho inferior na redução de faltas (18% contra 11% com WhatsApp no piloto).
2. **Integrar WhatsApp por meio de um BSP (Business Solution Provider) intermediário** — avaliada com dois BSPs, segundo Juliana Prado em `2023-09-12`, e descartada por dois motivos: cobrança de taxa adicional por mensagem acima do preço da Meta e introdução de mais um intermediário armazenando dados pessoais de pacientes.
   - **Needs Input:** Os rastros não informam os nomes dos dois BSPs avaliados nem a comparação numérica de tarifas.
3. **Integração direta com a WhatsApp Cloud API da Meta + cadeia de fallback para SMS (`CanalComFallback`)** — escolhida por eliminar intermediários, exigir apenas template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete, e reutilizar integralmente a abstração `CanalLembrete` criada em 2020.

## Decisão

**Emendar** a [ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-via-twilio.md), substituindo o modelo de canal único por uma **cadeia ordenada de canais (`whatsapp` → `sms`)** sobre a interface `CanalLembrete`:
- Nova implementação `App\Lembretes\Canais\WhatsAppCloud` (`174d1ba`) integrando diretamente com `https://graph.facebook.com/{versao_api}/{phone_number_id}/messages` usando template aprovado (`lembrete_consulta`, idioma `pt_BR`).
- Controle de consentimento explícito por paciente via coluna booleana `pacientes.aceita_whatsapp` (`e1dc55f`, método `aceita(Paciente)` na interface `CanalLembrete`).
- Composição via `App\Lembretes\CanalComFallback` e `App\Lembretes\FabricaDeCanais` (`16d93d2`): tenta enviar pelo WhatsApp para pacientes com `aceita_whatsapp = true` e telefone válido; caso o paciente não tenha opt-in ou a chamada à Cloud API falhe (registrando `Log::warning`), faz fallback automático para `SmsTwilio`. Se todos os canais falharem, lança `FalhaNoEnvioDoLembrete` para o mecanismo de retry da fila.
- Com a consolidação da cadeia WhatsApp → SMS, o canal legado de e-mail (`EmailCanal`) foi removido em `2023-12-05` (`5b4aca3`) e o `mailhog` foi removido do `docker-compose.yml` em `2024-06-11` (`9ca4b39`).
  - **Needs Input:** Não há rastro explicando por que o `EmailCanal` foi mantido por quase três meses após o rollout de setembro de 2023 antes de ser removido em dezembro de 2023.

## Consequências

### Positivas
- Redução expressiva da taxa de faltas nas clínicas (de 18% para 11% no piloto de 40 clínicas) e menor custo por lembrete em relação ao SMS puro.
- Menor superfície de exposição de dados de pacientes a terceiros (sem BSP intermediário) e aproveitamento direto da interface `CanalLembrete` de 2020 sem reescrever o job `EnviarLembreteAgendamento`.
- Alta resiliência na entrega: pacientes sem opt-in ou falhas pontuais da Cloud API da Meta continuam sendo atendidos automaticamente via SMS (Twilio).

### Negativas
- Dependência operacional de duas APIs externas distintas (Meta WhatsApp Cloud API e Twilio), com gestão de credenciais, aprovação prévia de templates na Meta e versionamento de API (`v18.0`).
- Necessidade de capturar e manter o opt-in `aceita_whatsapp` atualizado (inicialmente disponível apenas no cadastro do painel web; conforme Beatriz em `2023-09-12`, o opt-in pelo app entraria em versão posterior).
- Se o paciente não tiver telefone cadastrado, nenhum canal da cadeia atual aceita o envio e o job falha com `FalhaNoEnvioDoLembrete` (pois não há mais fallback de e-mail).

## Evidências

- **Commits:**
  - `174d1ba` (`2023-09-05`) — implementação de `WhatsAppCloud` e configuração em `config/lembretes.php`.
  - `e1dc55f` (`2023-09-06`) — coluna e formulário de opt-in `aceita_whatsapp` no cadastro de paciente.
  - `16d93d2` (`2023-09-12`) — `CanalComFallback`, `FabricaDeCanais`, `FalhaNoEnvioDoLembrete` e ativação da cadeia `['whatsapp', 'sms']`.
  - `0e38e8f` (`2023-09-19`) — testes unitários e de feature do fallback entre canais.
  - `5b4aca3` (`2023-12-05`) — remoção do canal legado `EmailCanal`.
  - `9ca4b39` (`2024-06-11`) — remoção do `mailhog` do `docker-compose.yml`.
- **Arquivos:**
  - `app/Lembretes/Canais/WhatsAppCloud.php`
  - `app/Lembretes/CanalComFallback.php`
  - `app/Lembretes/FabricaDeCanais.php`
  - `app/Lembretes/FalhaNoEnvioDoLembrete.php`
  - `app/Lembretes/CanalLembrete.php`
  - `config/lembretes.php`
  - `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
  - `app/Lembretes/Canais/EmailCanal.php` *(removido em `5b4aca3`)*
- **Rastros:**
  - `contexto/slack/geral.md` (`2023-09-12` e `2023-09-13`)
