# ADR-009: Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias

- **Status:** Accepted
- **Date:** 2021-08-10
- **Relações:**
  - `depends on` [ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)
  - `relates to` [ADR-010](ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md)

## Contexto

Desde junho de 2019 (`33e9bfb`, `docs/ARQUITETURA.md`), exames e documentos enviados pela recepção nos agendamentos eram salvos no disco local do servidor (diretório de runtime `anexos` em storage local) e entregues por streaming através da aplicação Laravel (`GET /anexos/{id}`).

Após a migração para a AWS ([ADR-008](ADR-008-migracao-para-infraestrutura-gerenciada-na-aws-e-scheduler-isolado.md)), Thiago Fonseca subiu a **segunda instância da aplicação** atrás do balanceador de carga no fim do dia `2021-08-09`. Na manhã seguinte (`2021-08-10`), a Clínica Movimento relatou que exames recém-enviados davam erro `404` ao abrir, e Marcos Teixeira reproduziu a falha de forma intermitente (uma vez sim, uma vez não). A causa foi imediata: o upload caía no disco local de uma instância e o download subsequente era roteado para a outra. A segunda instância precisou ser removida temporariamente até externalizar o estado local (anexos aqui e sessões em [ADR-010](ADR-010-centralizacao-de-sessoes-e-cache-no-redis.md)).

## Opções Consideradas

1. **Bucket privado no Amazon S3 com entrega via URL pré-assinada temporária (`temporaryUrl`)** — proposta diretamente por Rafael Lima em `2021-08-10`, aproveitando a infraestrutura AWS recém-adotada, mantendo o bucket fechado (com bloqueio de acesso público e criptografia) e evitando que o arquivo trafegue ou dependa do disco das instâncias.
2. **Needs Input:** Os rastros não registram se alternativas como sistema de arquivos compartilhado em rede (ex.: Amazon EFS / NFS montado entre as instâncias) ou proxy de download pela aplicação a partir do S3 foram avaliadas antes de escolher URLs pré-assinadas diretas.

## Decisão

Mover o armazenamento de anexos do disco local para o **Amazon S3** (emulado por MinIO inicialmente em `72295a3` e por Adobe S3Mock no `docker-compose.yml` atual) com **download via URL pré-assinada temporária**:
- Bucket privado com bloqueio de acesso público, criptografia habilitada e role IAM restrita a `put`/`get` para a aplicação (`#arquitetura` `2021-08-10`).
- Encapsulamento da lógica em `App\Anexos\ArmazenamentoAnexos`: grava objetos sob a chave de bucket S3 "tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}" preservando `ContentType` (`6ac7756`) e gera URLs pré-assinadas com validade de **10 minutos** (`VALIDADE_MINUTOS = 10`).
- `AnexoController::show` valida autenticação e escopo do tenant e responde com `redirect()->away($armazenamento->urlTemporaria($anexo))`.
- Migração dos ~41 mil arquivos legados do disco local realizada via comando pontual `anexos:migrar-para-s3` (`220dd2e`, posteriormente removido em `d7a7363` após a conclusão e conferência em `2021-08-18` e `2021-08-19`).

## Consequências

### Positivas
- Elimina o estado em disco local para anexos, permitindo escalar horizontalmente com múltiplas instâncias da aplicação atrás do balanceador (confirmado em `2021-08-18` com 2 instâncias).
- Reduz a carga de I/O e banda de download nos processos PHP-FPM, pois o navegador baixa o arquivo diretamente do S3 após o redirecionamento.
- Mantém documentos clínicos privados por padrão, sem exposição de URLs públicas permanentes.

### Negativas
- Dependência de serviço externo de object storage (S3 em produção e contêiner `s3` local em desenvolvimento) e necessidade de suportar dois endpoints em desenvolvimento (`endpoint` interno do Docker vs `endpoint_publico` acessível pelo navegador).
- Uma URL pré-assinada gerada permanece válida por até 10 minutos mesmo que o usuário faça logout nesse intervalo, caso seja compartilhada.
- **Needs Input:** Os rastros não registram política de ciclo de vida, retenção ou exclusão definitiva (LGPD) de objetos no bucket S3 quando agendamentos ou clínicas são encerrados.

## Evidências

- **Commits:**
  - `33e9bfb` (`2019-06-07`) — implementação original de upload de anexos em disco local.
  - `72295a3` (`2021-08-10`) — adição do disco S3, dependência Flysystem S3 e serviço S3 local no compose.
  - `1eec607` (`2021-08-11`) — `ArmazenamentoAnexos` com upload S3 e download via `temporaryUrl`.
  - `220dd2e` (`2021-08-12`) — comando `anexos:migrar-para-s3` para migração dos arquivos existentes.
  - `6ac7756` (`2021-08-24`) — preservação de `ContentType` no upload para S3.
  - `d7a7363` (`2022-08-09`) — remoção do comando `MigrarAnexosParaS3` já executado.
  - `23ac85a` (`2025-07-08`) — criação automática do bucket no S3 local (`adobe/s3mock`).
- **Arquivos:**
  - `app/Anexos/ArmazenamentoAnexos.php`
  - `app/Http/Controllers/AnexoController.php`
  - `config/filesystems.php`
  - `docker-compose.yml`
  - `app/Console/Commands/MigrarAnexosParaS3.php` *(removido em `d7a7363`)*
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-08-10` a `2021-08-19`)
  - `docs/ARQUITETURA.md` (descreve o armazenamento em disco local anterior)
