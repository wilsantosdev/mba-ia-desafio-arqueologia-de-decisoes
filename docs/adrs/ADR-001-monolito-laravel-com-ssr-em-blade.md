# ADR-001: Monólito Laravel com renderização no servidor (SSR) em Blade

- **Status:** Accepted
- **Date:** 2019-04-02

## Contexto

No início de abril de 2019, a Horalis precisava lançar um MVP funcional em **três meses** (produção no início de julho de 2019) para três clínicas parceiras — Clínica Movimento, Odonto Vila Mariana e Clínica Integrar. Segundo a CEO Helena Duarte na ata de kickoff técnico, o prazo era inegociável porque a primeira mensalidade das parceiras começava a contar em julho.

O escopo inicial consistia em telas administrativas de formulários e listagens para recepção e profissionais (agenda, bloqueios, cadastro de pacientes, marcação/cancelamento e lembretes por e-mail), sem aplicativo mobile, pagamento online ou prontuário completo. A equipe técnica contava com apenas duas pessoas: Rafael Lima (CTO) e Juliana Prado (desenvolvedora), ambos com domínio prévio de PHP e Laravel.

## Opções Consideradas

1. **Monólito em PHP com Laravel e telas renderizadas no servidor (SSR) em Blade, sem front-end separado** — aproveita a experiência prévia da equipe, elimina a sobrecarga de manter dois repositórios/projetos e evita build de JavaScript para telas predominantemente de formulários e listagens.
2. **Back-end em Node.js com SPA em React** — descartada porque nenhum integrante do time tinha experiência real nessa combinação e o prazo fixo de três meses não comportava a curva de aprendizado nem a manutenção de API + front-end separados.

## Decisão

Adotar um **monólito em PHP com Laravel** (iniciado na versão 5.8 e mantido na família Laravel até a versão 10 / PHP 8.2), com todas as telas do painel renderizadas no servidor via **Blade** e estilizadas por CSS simples (`public/css/painel.css`), removendo deliberadamente o skeleton de front-end (`package.json`, `webpack.mix.js`, Vue e Sass) logo no primeiro dia do repositório.

Na ata de kickoff, Rafael registrou que a escolha poderia ser revista no futuro caso surgisse necessidade de aplicativo ou interface mais rica — posteriormente, o app do paciente foi atendido por uma API REST dentro do mesmo monólito ([ADR-006](ADR-006-api-rest-versionada-na-url-no-monolito.md)), mantendo o painel administrativo em Blade.

## Consequências

### Positivas
- Entrega do MVP no prazo de três meses para as três clínicas parceiras (em produção em `2019-07-01`, conforme `#arquitetura`).
- Menor complexidade operacional e de build: apenas um projeto PHP/Laravel, sem pipeline de empacotamento JavaScript.
- Alinhamento total com a experiência do time fundador, acelerando o desenvolvimento de CRUDs, formulários e listagens do painel.

### Negativas
- Interatividade no painel administrativo limitada a requisições HTML tradicionais (recarregamento de página) e formulários server-rendered.
- Acoplamento das regras de negócio, painel web e (posteriormente) API REST no mesmo artefato implantável, exigindo cuidado na evolução e nos upgrades do framework.
- Divergência posterior em relação à visão inicial de extrair um microsserviço de agenda em 2020 (citada como próximo passo em `docs/ARQUITETURA.md`), o que nunca foi executado.

## Evidências

- **Commits:**
  - `c5c258b` (`2019-04-01`) — criação do projeto inicial em Laravel 5.8.
  - `92b00f0` (`2019-04-01`) — remoção do front-end do skeleton (`package.json`, `webpack.mix.js`, Vue/Sass) para adotar Blade puro.
  - `5a498bb` (`2019-04-04`) — layout base do painel em Blade.
- **Arquivos:**
  - `composer.json`
  - `routes/web.php`
  - `public/css/painel.css`
  - `resources/views/layouts/painel.blade.php`
  - `package.json` *(removido em `92b00f0`)*
  - `webpack.mix.js` *(removido em `92b00f0`)*
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2)
  - `docs/ARQUITETURA.md` (seção "Visão geral")
  - `contexto/slack/arquitetura.md` (`2019-07-01`, entrega do MVP)
