# ADR-014: Adoção de Laravel Scout com Meilisearch para busca de pacientes

- **Status:** Rejected
- **Date:** 2023-06-06

## Contexto

Em `2023-05-09`, Marcos Teixeira relatou em `#geral` que clínicas grandes reclamavam da busca de pacientes por nome no painel: se a recepção digitasse o nome com erro de grafia ou sem acento (ex.: `"Joao Sauza"` para `"João Souza"`), a busca atual no PostgreSQL (`ilike`) não encontrava o paciente.

Marcos e Thiago Fonseca propuseram testar uma prova de conceito (PoC) com **Laravel Scout + Meilisearch**. Rafael Lima autorizou o experimento com prazo explícito de **duas semanas** para avaliação antes de decidir pela adoção definitiva. A PoC entrou no código entre `2023-05-16` e `2023-05-18`.

Durante o período de teste, em `2023-05-24`, Juliana Prado reportou que o índice da clínica Serra Azul ficou desatualizado e pacientes novos não apareciam na busca; Thiago identificou que o contêiner do Meilisearch reiniciou de madrugada e atualizações daquela janela se perderam, exigindo reindexação manual.

## Opções Consideradas

1. **Adotar Laravel Scout + Meilisearch como motor dedicado de busca full-text/fuzzy de pacientes** — oferece tolerância a erros de digitação e acentuação, mas introduz um novo serviço stateful externo ao PostgreSQL com necessidade de sincronização de índice, reindexação em falhas, backup e alertas.
2. **Manter a busca diretamente no PostgreSQL (revertendo Scout + Meilisearch)** — evita novo componente operacional para um volume ainda modesto (a maior clínica tinha cerca de 30 mil pacientes em junho de 2023), deixando em aberto melhorias futuras no filtro SQL do próprio PostgreSQL se necessário.

## Decisão

**Rejeitar** a adoção de Laravel Scout com Meilisearch ao final do experimento de duas semanas (`2023-06-06`) e **manter a busca de pacientes no PostgreSQL**:
- Execução de três commits de `Revert` na `main` (`a9de541`, `307e564`, `c99efbb`) removendo a integração no `PacienteController`, o serviço `meilisearch` do `docker-compose.yml`, a configuração `config/scout.php` e a dependência `laravel/scout` do `composer.json`.
- Desligamento do contêiner do Meilisearch em `2023-06-07`.

## Consequências

### Positivas
- Evita o custo operacional contínuo de manter um segundo armazenamento stateful (sincronização de índice, reindexação pós-falha, backups, alertas e risco de divergência entre banco e índice).
- Mantém a topologia do sistema mais simples e coerente com o volume de dados real (~30 mil pacientes na maior clínica em 2023).
- Evita a replicação de dados pessoais de pacientes em mais um serviço além do PostgreSQL.

### Negativas
- A busca por nome no painel (`PacienteController::index` com `where('nome', 'ilike', ...)`) continua sem tolerância a erros de digitação nem normalização de acentos (até o `HEAD`, nenhuma extensão como `unaccent`/`pg_trgm` foi adicionada).
- **Needs Input:** Os rastros mencionam que Marcos e Thiago trariam números ao final das duas semanas, mas as métricas exatas coletadas durante o teste não foram preservadas.

## Evidências

- **Commits:**
  - `a08461f` (`2023-05-16`) — adição da PoC do Laravel Scout (`config/scout.php`, `Paciente`, `composer.json`).
  - `0494bd3` (`2023-05-16`) — adição do serviço `meilisearch` ao `docker-compose.yml`.
  - `8629f57` (`2023-05-18`) — indexação e busca de pacientes via Meilisearch no `PacienteController`.
  - `a9de541` (`2023-06-06`) — revert de `8629f57`.
  - `307e564` (`2023-06-06`) — revert de `0494bd3`.
  - `c99efbb` (`2023-06-06`) — revert de `a08461f`.
- **Arquivos:**
  - `app/Http/Controllers/PacienteController.php`
  - `app/Models/Paciente.php`
  - `composer.json`
  - `docker-compose.yml`
  - `config/scout.php` *(adicionado em `a08461f` e removido em `c99efbb`)*
- **Rastros:**
  - `contexto/slack/geral.md` (`2023-05-09`, `2023-05-18`, `2023-05-24`, `2023-06-06`, `2023-06-07`)
