# ADR-007: Autenticação da API do paciente com Laravel Sanctum (tokens opacos)

- **Status:** Accepted
- **Date:** 2021-02-17
- **Relações:**
  - `depends on` [ADR-006](ADR-006-api-rest-versionada-na-url-no-monolito.md)

## Contexto

Com a criação da API REST `/api/v1` para o aplicativo mobile do paciente ([ADR-006](ADR-006-api-rest-versionada-na-url-no-monolito.md)), tornou-se necessário definir o mecanismo de autenticação dos pacientes. Diferentemente do painel web (usado pela equipe da clínica com sessões de navegador), o aplicativo mobile precisava de autenticação por token Bearer por dispositivo e de revogação confiável em cenários de perda de aparelho ou bloqueio do paciente pela clínica.

## Opções Consideradas

1. **JWT stateless com `tymon/jwt-auth` (eventualmente com blacklist em cache ou tokens curtos + refresh token)** — proposta inicial de Beatriz Nogueira com base em experiência anterior. Descartada por Juliana Prado e Rafael Lima porque tokens JWT stateless dificultam a revogação imediata; adicionar blacklist em cache ou controle de refresh tokens acabaria "reinventando sessão em cima de JWT", além de adicionar uma dependência de terceiros.
2. **Laravel Sanctum com tokens opacos persistidos em banco (`personal_access_tokens`)** — escolhida por ser pacote oficial do Laravel e permitir revogação imediata e trivial apenas removendo o registro da tabela.

## Decisão

Adotar o **Laravel Sanctum** (`laravel/sanctum`) para autenticação da API `/api/v1` com **um token opaco Bearer por dispositivo**:
- O model `Paciente` estende `Authenticatable` e utiliza a trait `HasApiTokens`, com senha própria cadastrável na ficha do paciente (`7e10085`).
- `POST /api/v1/auth/token` (`App\Http\Controllers\Api\V1\AuthController`) valida `email`, `senha` e slug da `clinica`, emitindo um token nomeado pelo campo `dispositivo` (padrão `'app'`).
- As rotas protegidas usam o middleware `auth:sanctum`.
- Na época da adoção (com multi-tenancy por schema, [ADR-002](ADR-002-multi-tenancy-por-schema-no-postgresql.md)), a tabela `personal_access_tokens` ficou no schema da clínica e exigia o cabeçalho `X-Clinica`; após a unificação em schema único ([ADR-012](ADR-012-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)), o cabeçalho foi removido (`9356b12`) e o middleware `IdentificarTenant` passou a resolver a clínica diretamente pelo `tenant_id` do dono do token autenticado.

## Consequências

### Positivas
- Revogação imediata e determinística por dispositivo: apagar o registro em `personal_access_tokens` invalida o acesso na requisição seguinte.
- Manutenção reduzida por se tratar de pacote oficial do ecossistema Laravel (mantido de forma transparente nos upgrades até Laravel 10).
- Eliminação do cabeçalho manual `X-Clinica` nas requisições autenticadas após a unificação do banco (`9356b12`), evitando erro de spoofing ou desalinhamento entre token e cabeçalho.

### Negativas
- Toda requisição autenticada na API realiza uma consulta ao banco de dados para validar o token opaco (overhead de I/O inexistente em JWT puramente stateless).
- A configuração atual mantém `'expiration' => null` em `config/sanctum.php`, o que faz com que tokens emitidos não expirem automaticamente até serem revogados manualmente.
- **Needs Input:** As fontes não registram se existe endpoint/tela de revogação ativa de tokens ou política planejada de expiração (`expiration`).

## Evidências

- **Commits:**
  - `4381c6b` (`2021-03-02`) — instalação e configuração do `laravel/sanctum` e migration `personal_access_tokens`.
  - `e75f608` (`2021-03-04`) — login do paciente por token (`AuthController`) e coluna `senha` em `pacientes`.
  - `7e10085` (`2021-04-20`) — campo de senha do app na ficha do paciente.
  - `9356b12` (`2022-07-12`) — remoção de `IdentificarTenantPorCabecalho` e identificação do tenant pelo dono do token.
- **Arquivos:**
  - `config/sanctum.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Models/Paciente.php`
  - `routes/api.php`
  - `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
  - `database/migrations/2021_03_04_111500_add_senha_to_pacientes_table.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-02-17` e `2021-02-18`)
