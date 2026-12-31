# Arqueologia de Decisões — Horalis (Design Docs com IA)

> Reconstrução arquitetural da **Horalis** (2019–2025) a partir do código-fonte, do histórico completo de 163 commits do Git e dos rastros preservados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`, sem invenção de contexto e sem nenhuma alteração em código, configuração, testes ou fontes originais.
>
> **Enunciado original do desafio:** [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) (preservado integralmente no commit base `683762f` deste fork).

---

## 1. Ferramentas de IA Utilizadas e Papel de Cada Uma

| Ferramenta | Papel no Processo |
| :--- | :--- |
| **Antigravity (Gemini)** | Agente principal de condução técnica em duas fases explícitas: **planejamento (`/plan`)** com levantamento forense do repositório, triagem de candidatos pelos 3 Es e perguntas de decisão humana; e **execução por etapas** para redação das ADRs (MADR), índice/Mermaid, HLD, diagramas C4 (PlantUML) e README. |
| **Obsidian MCP (`obsidian-mcp-connector`)** | Registro estruturado e persistente do planejamento, inventário arqueológico, decisões humanas fechadas e checklist de verificação em uma subseção dedicada do vault pessoal (`POS IA/Arqueologia de Decisoes - Horalis/`), mantendo rastreabilidade fora do repositório Git. |
| **CLI Git + Python + PlantUML (`plantuml.jar`)** | Verificação determinística de toda afirmação produzida pela IA: conferência de 100% dos hashes (`git cat-file -e`), caminhos de arquivos (`git log main --oneline -- <caminho>`), coerência entre metadados das ADRs e setas do grafo Mermaid, isolamento do diff fora do escopo permitido e compilação sintática dos diagramas C4 via `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`. |

---

## 2. Organização do Trabalho e Ordem de Investigação

O trabalho foi conduzido estritamente por etapas, respeitando **Conventional Commits** e sem nenhum commit direto na branch `main` (trabalho executado em `dev` → `docs/arqueologia-de-decisoes` e integrado à `main` por Pull Request com merge commit, preservando `683762f` como ancestral).

### Ordem de investigação das fontes
1. **Triagem inicial de rastros e linha do tempo:** leitura integral de `contexto/LEIA-ME.md` primeiro (para calibrar o nível de confiança das fontes), seguido de `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, das duas atas (`2019-04-02` e `2022-05-20`), do e-mail da DPO (`2022-05-03`) e dos dois canais do Slack (`#arquitetura` e `#geral`).
2. **Cruzamento com o histórico completo do Git:** extração cronológica dos 163 commits (`git log --reverse`) e inspeção de `git show --name-status` e diffs dos commits candidatos, identificando:
   - decisões com rastro explícito;
   - decisões presentes apenas no código/histórico sem rastro de motivação (marcadas como **`Needs Input`**);
   - divergências entre fontes (ata contemporânea de `2022-05-20` vs fala retrospectiva no `#geral` em `2023-10-17`);
   - candidatos que não atendiam à **Regra dos 3 Es** (Estrutural, Evidente, Estável).
3. **Alinhamento de decisões humanas antes de escrever:** durante o `/plan`, quatro pontos de julgamento arquitetural foram decididos explicitamente:
   - separar os pares de decisões da mesma data (`API REST /api/v1` vs `Laravel Sanctum`; `Anexos no S3` vs `Sessões/Cache no Redis`);
   - descartar 3 casos limítrofes como ADR (envio síncrono inicial por e-mail virou contexto das ADRs de 2020; serviço `App\Agenda\Disponibilidade` e tuning `timeout`/`tries`/`backoff` foram para a lista de descartados pelos 3 Es);
   - manter os 3 casos estruturais sem rastro (`Sentry`, `Migração AWS + Scheduler isolado`, `Eventos AgendamentoStatusAlterado`) como ADRs com `Needs Input` explícito;
   - adotar Git Flow com PR para a `main`.
4. **Inspeção integral do `HEAD` (`683762f`):** leitura direta de todos os models, controllers, middlewares, jobs, canais de lembrete, migrations, configurações e `docker-compose.yml` para garantir que HLD e C4 refletissem apenas o sistema vigente.

### Ordem de produção dos entregáveis
1. **15 ADRs em MADR** (`docs/adrs/ADR-001..015.md`) — em ordem cronológica estrita (`2019-04-02` a `2023-09-12`).
2. **Índice, Linha do Tempo, Grafo Mermaid e Descartados pelos 3 Es** (`docs/adrs/README.md`).
3. **High Level Design do estado atual** (`docs/HLD.md`) — cobrindo as 10 seções obrigatórias e linkando as ADRs vigentes.
4. **Diagramas C4 níveis 1 a 3** (`docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`) — validando o `c1` com `-checkonly` antes mesmo de finalizar `c2` e `c3`.
5. **`README.md` do processo** e **script de auditoria automatizada** reproduzindo os 8 passos do avaliador.

---

## 3. Prompts Escritos e Adaptados

### Prompt 1 — Fase de Planejamento e Triagem Arqueológica (`/plan`)
```text
Para o desafio mba-ia-desafio-arqueologia-de-decisoes:

Crie o planejamento do que deve ser feito seguindo à risca a arqueologia de decisões
instruída no desafio, usando Conventional Commits e sem alterações diretas na main.
Registre o planejamento em uma subseção própria no Obsidian.

Antes de produzir qualquer arquivo no repositório:
1. Leia todas as fontes em contexto/, docs/ARQUITETURA.md, docs/postmortems/ e o
   git log completo (sem --depth).
2. Classifique cada candidato pela Regra dos 3 Es (Estrutural, Evidente, Estável).
3. Separe claramente: decisões com rastro, decisões sem rastro do porquê (Needs Input),
   divergências entre fontes e candidatos que devem ser descartados.
4. Tudo o que for dúvida de decisão humana (granularidade de pares, casos limítrofes,
   escopo de Needs Input) deve ser questionado explicitamente a mim durante o planejamento.
```

### Prompt 2 — Redação Forense de ADRs em Formato MADR com Lastro Verificável
```text
Gere cada ADR diretamente em docs/adrs/ADR-NNN-titulo-em-kebab-case.md em ordem
cronológica estrita, obedecendo a estas regras inegociáveis:

- Uma única decisão por ADR.
- Metadados: Status exatamente em {Proposed, Accepted, Rejected, Deprecated, Superseded},
  Date no formato AAAA-MM-DD coincidindo com um commit ou rastro citado, e relações
  com os termos exatos (supersedes, superseded by, amends, amended by, depends on,
  relates to) com links relativos e reciprocidade nos pares.
- Seções obrigatórias: Contexto, Opções Consideradas, Decisão, Consequências (Positivas
  e Negativas) e Evidências (pelo menos 1 hash de commit e 1 caminho de arquivo reais).
- Proibido inventar motivos ou alternativas: onde as fontes não responderem, insira
  explicitamente "Needs Input" indicando o que falta saber.
- Quando duas fontes divergirem sobre o motivo (ex.: ata 2022-05-20 vs #geral 2023-10-17),
  crie uma seção "Divergência entre Fontes" registrando ambas e justificando a fonte adotada.
```

### Prompt 3 — Retrato Fiel do Estado Atual (HLD + C4 sem Contaminação do Legado)
```text
Produza docs/HLD.md e os diagramas PlantUML docs/c4/horalis-c{1,2,3}.puml com base
exclusivamente nos arquivos presentes no HEAD do repositório (docker-compose.yml,
routes/, app/, config/, database/migrations/).

Restrições obrigatórias:
- Nenhum mecanismo ou contêiner removido (schemas clinica_<slug>, tenants:migrate,
  EmailCanal, Mailhog, Meilisearch/Scout, disco local para anexos/sessões, VPS única,
  cabeçalho X-Clinica) pode aparecer como atual.
- No HLD, cubra as 10 seções do curso, linke as ADRs vigentes (Accepted) e registre
  na seção de Riscos apenas problemas reais verificados no código atual, sem editar o código.
- Nos arquivos C4, use !include <C4/C4_{Context,Container,Component}>, declare protocolo
  ou tecnologia em cada relação do C2 e valide imediatamente com:
  java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

---

## 4. Erros Concretos da IA Capturados e Corrigidos

### Erro 1 — Inferência incorreta do nome do comando Artisan e da tabela de reset de senha
- **O que a IA assumiu errado:** Ao planejar o HLD a partir do resumo do `git log` (`da7e7f6`: *"feat: comando de relatório de faltas"*) e da versão do framework (`Laravel 10`), a IA registrou inicialmente o comando CLI como `relatorio:faltas` (singular) e presumiu que a tabela de reset de senha se chamava `password_reset_tokens` (nome padrão em instalações novas do Laravel 10).
- **Evidência que denunciou o erro:** A leitura direta de `app/Console/Commands/RelatorioFaltas.php` mostrou `protected $signature = 'relatorios:faltas {clinica : slug da clínica} {--mes= : mês no formato AAAA-MM}';` (plural), e a inspeção de `database/migrations/2014_10_12_100000_create_password_resets_table.php` mostrou `Schema::create('password_resets', ...)` — herança preservada desde o skeleton inicial em Laravel 5.8 (`c5c258b`).
- **Correção aplicada:** Ambas as referências foram corrigidas em `docs/HLD.md` para `relatorios:faltas` e `password_resets`, eliminando anacronismo e erro de assinatura.

### Erro 2 — Suposição de rota `PATCH` para reagendamento na API v1
- **O que a IA assumiu errado:** Ao ver no histórico o commit `09c6423` (`feat(api): reagendamento pelo app`), a IA suspeitou inicialmente de um endpoint `PATCH` ausente ou renomeado ao conferir rapidamente o `routes/api.php`.
- **Evidência que denunciou o erro:** A leitura integral de `routes/api.php` (apenas 4 rotas autenticadas: `GET /horarios`, `GET /agendamentos`, `POST /agendamentos` e `DELETE /agendamentos/{id}`) combinada com `app/Http/Controllers/Api/V1/AgendamentoController.php` revelou que o reagendamento é executado no próprio `POST /api/v1/agendamentos` mediante o campo opcional `reagendar_de`, dentro da mesma `DB::transaction` com `lockForUpdate()`, cancelando o agendamento anterior sem quebrar o contrato da `v1`.
- **Correção aplicada:** O fluxo real foi documentado com exatidão na [ADR-006](docs/adrs/ADR-006-api-rest-versionada-na-url-no-monolito.md) e nas seções 4.2 e 6.2 do [HLD](docs/HLD.md).

### Erro 3 — Verificação de isolamento multi-tenant na aplicação vs escopo condicional real no código
- **O que a IA quase superestimou:** Com base apenas na ata de `2022-05-20`, seria tentador afirmar no HLD que `BelongsToTenant` impõe isolamento absoluto e obrigatório em todas as consultas Eloquent e no schema do banco.
- **Evidência que denunciou o problema:** A leitura direta de `app/Tenancy/TenantScope.php` (`if ($contexto->ativo())`) e de `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` (`$table->foreignId('tenant_id')->nullable()`) provou que o escopo global fica silenciosamente inativo fora de contextos HTTP autenticados (como jobs e comandos CLI) e que `tenant_id` segue `nullable` no banco. Além disso, a comparação entre `AgendamentoController.php` (Painel) e `Api/V1/AgendamentoController.php` (API) revelou que apenas a API aplica `lockForUpdate()` contra marcações simultâneas.
- **Correção aplicada:** Em vez de maquiar o texto ou alterar código (fora de escopo), todos esses achados foram registrados objetivamente na seção **10. Riscos** de [docs/HLD.md](docs/HLD.md).

---

## 5. Como Navegar a Entrega (Ordem Sugerida de Leitura)

Estrutura entregue neste fork:

```text
.
├── README.md                  # Este guia do processo com IA e mapa da entrega
└── docs/
    ├── HLD.md                 # Retrato completo da arquitetura atual (HEAD)
    ├── c4/
    │   ├── horalis-c1.puml    # C4 Nível 1 — Contexto do Sistema
    │   ├── horalis-c2.puml    # C4 Nível 2 — Contêineres (com protocolos/tecnologias)
    │   └── horalis-c3.puml    # C4 Nível 3 — Componentes da Aplicação Laravel
    └── adrs/
        ├── README.md          # Linha do tempo, grafo Mermaid e candidatos descartados (3 Es)
        ├── ADR-001-...md      # 2019-04-02 — Monólito Laravel + Blade SSR
        ├── ...                # 15 ADRs em ordem cronológica (2019–2023)
        └── ADR-015-...md      # 2023-09-12 — WhatsApp Cloud API + fallback SMS
```

### Ordem sugerida de leitura
1. **[`docs/HLD.md`](docs/HLD.md)** — comece aqui para entender em poucos minutos como a Horalis funciona **hoje** (contêineres, fluxos, modelo de dados, segurança, observabilidade e riscos abertos).
2. **[`docs/c4/`](docs/c4/)** — visualize a arquitetura atual em zoom progressivo: [`horalis-c1.puml`](docs/c4/horalis-c1.puml) (contexto) → [`horalis-c2.puml`](docs/c4/horalis-c2.puml) (contêineres) → [`horalis-c3.puml`](docs/c4/horalis-c3.puml) (componentes internos do monólito Laravel).
3. **[`docs/adrs/README.md`](docs/adrs/README.md)** — navegue a evolução histórica de 2019 a 2025, o grafo de relações (`supersedes`, `amends`, `depends on`, `relates to`) e os 8 candidatos avaliados e descartados pela Regra dos 3 Es.
4. **ADRs individuais (`docs/adrs/ADR-001` a `ADR-015`)** — aprofunde-se no porquê de cada escolha, com destaque para o ciclo de vida completo de multi-tenancy ([ADR-002](docs/adrs/ADR-002-multi-tenancy-por-schema-no-postgresql.md) → [ADR-011](docs/adrs/ADR-011-criptografia-em-nivel-de-campo-e-hash-hmac-de-cpf.md) → [ADR-012](docs/adrs/ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md), com divergência registrada), a PoC rejeitada ([ADR-014](docs/adrs/ADR-014-busca-full-text-de-pacientes-com-scout-e-meilisearch.md)) e as lacunas explicitamente sinalizadas com `Needs Input` ([ADR-003](docs/adrs/ADR-003-monitoramento-de-erros-com-sentry.md), [ADR-008](docs/adrs/ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md) e [ADR-013](docs/adrs/ADR-013-eventos-de-dominio-internos-para-mudancas-de-status.md)).
