# ADR-006: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Date:** 2021-02-17
- **Relações:**
  - `depends on` [ADR-001](ADR-001-monolito-laravel-com-ssr-em-blade.md)

## Contexto

Em fevereiro de 2021, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do aplicativo mobile do paciente (consultar horários livres, marcar consulta, listar agendamentos e cancelar). Até então, toda a interface do Horalis era renderizada em Blade ([ADR-001](ADR-001-monolito-laravel-com-ssr-em-blade.md)).

Como o aplicativo seria distribuído em lojas (Apple App Store / Google Play), não seria possível forçar atualização imediata nos celulares dos pacientes — versões antigas permaneceriam em uso por meses, exigindo estabilidade de contrato.

## Opções Consideradas

1. **API REST com versão na URL (`/api/v1/...`) hospedada no mesmo monólito Laravel (`routes/api.php`)** — escolhida por simplicidade de roteamento, visibilidade imediata nos logs e configuração trivial de `baseUrl` no app mobile, reutilizando modelos e regras do monólito.
2. **Versionamento por cabeçalho HTTP (header)** — levantada por Marcos Teixeira em `2021-02-17` por ser considerada mais "correta" segundo REST puro, mas descartada por Beatriz Nogueira e Rafael Lima por dificultar inspeção em logs e roteamento em comparação com a URL explícita.
3. **API GraphQL ou serviço separado** — em `docs/ARQUITETURA.md` (julho de 2019), os "Próximos passos" listavam *"App do paciente em React Native, consumindo uma API GraphQL"* e *"Separar a agenda num microsserviço em 2020"*.
   - **Needs Input:** Os rastros de 2021 (`contexto/slack/arquitetura.md`) não registram por que GraphQL e o microsserviço de agenda foram abandonados em favor de uma API REST dentro do próprio monólito.

## Decisão

Construir a interface para o aplicativo do paciente como uma **API REST JSON versionada na URL (`/api/v1/...`) dentro do mesmo monólito Laravel**:
- Rotas declaradas em `routes/api.php` sob o prefixo `v1` (montado em `/api/v1` pelo `RouteServiceProvider`).
- Controladores isolados no namespace `App\Http\Controllers\Api\V1\*` (`AuthController`, `HorarioController`, `AgendamentoController`) e serialização padronizada via `AgendamentoResource`.
- Política de não quebra de contrato: evoluções compatíveis (como paginação em `1cd87ff` e reagendamento via campo opcional `reagendar_de` em `09c6423`) permanecem na `v1`; mudanças incompatíveis exigiriam criar `/api/v2` mantendo a `v1` ativa.
- Prevenção de condição de corrida na marcação pelo app com transação de banco e `lockForUpdate()` no profissional, retornando HTTP `409 Conflict` (`7be0a67`).

## Consequências

### Positivas
- Longevidade do contrato comprovada: em `2023-08-01`, Beatriz registrou em `#arquitetura` que o app 3.0 continuava consumindo `/api/v1` sem necessidade de criar `v2`.
- Baixa fricção operacional: zero novos serviços/repositórios para manter, compartilhando banco, models e autenticação no mesmo deploy do monólito.
- Rastreabilidade imediata de versão nos logs de acesso do Nginx e da aplicação.

### Negativas
- Compartilhamento de recursos de runtime entre o painel web (recepção) e o tráfego da API mobile (ambos atendidos pelo mesmo pool PHP-FPM).
- Inicialmente gerou duplicação da lógica de disponibilidade de horários entre o painel Blade e os controllers da API (evidenciada por bugs específicos da API em `a00525b`, `0ff7246` e `70931e1`, só consolidados em `App\Agenda\Disponibilidade` em 2025).
- O documento `docs/ARQUITETURA.md` de 2019 não foi atualizado e continuou mencionando GraphQL como próximo passo, criando risco de contexto enganoso.

## Evidências

- **Commits:**
  - `c1f87bc` (`2021-03-09`) — endpoint de horários livres (`/api/v1/horarios`).
  - `5d1b376` (`2021-03-11`) — endpoints de agendamentos do paciente e `AgendamentoResource`.
  - `b267361` (`2021-03-17`) — cancelamento pelo app (`DELETE /api/v1/agendamentos/{id}`).
  - `4f09b9c` (`2021-03-23`) — testes automatizados da v1.
  - `7be0a67` (`2021-04-06`) — retorno `409` com `lockForUpdate()` em conflito de horário.
  - `09c6423` (`2024-01-16`) — reagendamento mantendo compatibilidade na v1.
- **Arquivos:**
  - `routes/api.php`
  - `app/Http/Controllers/Api/V1/HorarioController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
  - `app/Http/Resources/AgendamentoResource.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-02-17`, `2021-03-24`, `2023-08-01`)
  - `docs/ARQUITETURA.md` (seção "Próximos passos", citando plano anterior de GraphQL)
