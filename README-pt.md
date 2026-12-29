<div align="center">

<img src=".github/assets/header.svg" width="100%" alt="adonis-kit: starter de API REST para SaaS multi-tenant">

<p>
  <a href="https://github.com/gabrielmaialva33/adonis-kit/actions/workflows/ci-cd.yml"><img alt="Status da CI" src="https://img.shields.io/github/actions/workflow/status/gabrielmaialva33/adonis-kit/ci-cd.yml?branch=main&amp;label=CI&amp;style=flat-square&amp;labelColor=1e293b&amp;logo=githubactions&amp;logoColor=white"></a>
  <a href="package.json"><img alt="Versão do pacote" src="https://img.shields.io/github/package-json/v/gabrielmaialva33/adonis-kit?label=version&amp;color=704FF2&amp;style=flat-square&amp;labelColor=1e293b"></a>
  <a href="#início-rápido"><img alt="Node.js 24 LTS" src="https://img.shields.io/badge/Node.js-24_LTS-5FA04E?style=flat-square&amp;labelColor=1e293b&amp;logo=nodedotjs&amp;logoColor=white"></a>
  <a href="https://adonisjs.com/"><img alt="AdonisJS 7" src="https://img.shields.io/badge/AdonisJS-7-5A45FF?style=flat-square&amp;labelColor=1e293b&amp;logo=adonisjs&amp;logoColor=white"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript 7" src="https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&amp;labelColor=1e293b&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="docker-compose.yml"><img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&amp;labelColor=1e293b&amp;logo=postgresql&amp;logoColor=white"></a>
  <a href="docker-compose.yml"><img alt="Redis 7" src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&amp;labelColor=1e293b&amp;logo=redis&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/license-MIT-64748B?style=flat-square&amp;labelColor=1e293b"></a>
</p>

<p>
  <a href="README.md">English</a> · <b>Português (Brasil)</b>
</p>

**Livre e de código aberto** · 📖 **[Contrato da API](docs/openapi.yaml)** · 🧪 **[Exemplos HTTP](docs/api.http)** ·
🔀 **[Guia de migração](MIGRATION.md)**

> Cadastro, tokens rotativos, workspaces, permissões e arquivos privados, já conectados e testados. Clone, traga seu
> cliente web, mobile ou serviço e comece pela parte que é de fato o seu produto.

<img src=".github/assets/preview.svg" width="88%" alt="Requisição HTTP com Bearer JWT e X-Tenant-Id, e a resposta JSON com a URL privada de um arquivo">

</div>

> [!IMPORTANT]
> **Isto é um template que passa a ser seu, não uma lib que você importa.** É **pré-1.0 (0.9.0)** e só API: não há
> frontend, e o Edge só renderiza emails. Vai adotar em uma aplicação existente? Leia antes o [MIGRATION.md](MIGRATION.md).

## Sumário

- [Visão geral](#visão-geral)
- [Início rápido](#início-rápido)
- [Arquitetura](#arquitetura)
- [Autenticação](#autenticação)
- [Tenants e permissões](#tenants-e-permissões)
- [API](#api)
- [Configuração](#configuração)
- [Docker e produção](#docker-e-produção)
- [Documentação](#documentação)
- [Desenvolvimento](#desenvolvimento)
- [Contribuição](#contribuição)
- [Licença](#licença)

## Visão geral

<table>
<tr>
<td width="33%" valign="top">

### 🔐 Ciclo de vida da conta

Cadastro, login, verificação de email, recuperação de senha e exclusão da conta. O refresh token é rotativo, e reutilizar
um já consumido encerra todas as sessões daquela conta.

</td>
<td width="33%" valign="top">

### 🏢 Workspaces por tenant

Participação N:N via `user_tenants`. O workspace ativo vem de um header ou do token, e a participação é conferida antes
de ser usada.

</td>
<td width="33%" valign="top">

### 👥 RBAC hierárquico

Papéis globais, permissões herdadas, concessões diretas e temporárias, ownership e cache de permissões no Redis. Toda
checagem de permissão é auditada.

</td>
</tr>
<tr>
<td valign="top">

### 📁 Armazenamento privado

Upload, listagem, download e exclusão em filesystem, S3, DigitalOcean Spaces, Cloudflare R2 ou GCS. Todo download é
autorizado; não há URL pública.

</td>
<td valign="top">

### 📖 Contratos HTTP

Endpoints JSON com validação VineJS, limites de requisição por identidade, documento OpenAPI servido pelo ReDoc e exemplos
HTTP executáveis.

</td>
<td valign="top">

### 🧪 Testado de verdade

Suítes Japa unitárias e funcionais com PostgreSQL e Redis, mais checagens de deployment que mantêm Node, pnpm, Docker e CI
alinhados.

</td>
</tr>
</table>

|               |                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------- |
| **Runtime**   | Node **24.24.0** ([.nvmrc](.nvmrc)) e pnpm **11.29.1** ([package.json](package.json))          |
| **Backend**   | AdonisJS 7, Lucid ORM, VineJS, TypeScript 6/7                                                  |
| **Dados**     | PostgreSQL; Redis para o cache de permissões e, opcionalmente, limites de requisição           |
| **Módulos**   | `auth` · `users` · `roles` · `permissions` · `tenants` · `files` · `audits` · `health`         |
| **Endereços** | API em `http://localhost:3333/api/v1`, ReDoc em `/docs`, especificação em `/docs/openapi.yaml` |
| **Idiomas**   | Mensagens da API em inglês e português                                                         |

## Início rápido

```sh
git clone https://github.com/gabrielmaialva33/adonis-kit.git
cd adonis-kit
pnpm install --frozen-lockfile
cp .env.example .env
pnpm ace generate:key                          # grava a APP_KEY no .env

docker compose up -d postgres redis mailpit    # os padrões do .env.example combinam com estes serviços
pnpm ace migration:run
pnpm ace db:seed                               # usuários de exemplo e um workspace padrão, só em desenvolvimento
pnpm dev                                       # http://localhost:3333/docs
```

Depois, crie sua conta. O Mailpit mostra os emails enviados pela API em `http://localhost:8025`.

```sh
curl http://localhost:3333/api/v1/sessions/sign-in \
  -H 'Content-Type: application/json' \
  -d '{"uid":"person@example.com","password":"development-password"}'

curl http://localhost:3333/api/v1/files \
  -H 'Authorization: Bearer <auth.access_token>' \
  -H 'X-Tenant-Id: <tenant_id>'
```

> [!NOTE]
> Rode o Ace sempre como `pnpm ace <comando>`. `node ace` pula o loader de TypeScript e falha.

<details>
<summary><b>Pré-requisitos</b></summary>

- **Node 24.24.0** e **pnpm 11.29.1**, as versões fixadas. Com Mise: `mise exec node@24.24.0 -- <comando>`.
- **PostgreSQL**, **Redis** e um servidor de email de desenvolvimento. O Compose fornece os três; para usar os seus,
  ajuste `DB_*`, `REDIS_*` e `SMTP_*` no `.env`.
- Com um **contexto Docker remoto**, as portas publicadas são do host remoto. Aponte as conexões do `.env` para ele.

</details>

<details>
<summary><b>Mudanças de schema antes da 1.0</b></summary>

Mudanças de schema ainda não publicadas entram na migration `create_*` original, e os bancos descartáveis de
desenvolvimento e teste são recriados em seguida. Dados existentes exigem um plano de migração separado e revisado.

</details>

## Arquitetura

```mermaid
flowchart LR
  client([Web · mobile · serviço]) -->|"HTTP · JSON"| kernel

  subgraph api["adonis-kit"]
    kernel["start/kernel<br/>CORS · sessão · CSRF · idioma"] --> guards["middleware da rota<br/>auth · tenant · permission"]
    guards --> mod["app/modules<br/>controller → service<br/>→ repository → model"]
  end

  mod --> pg[("PostgreSQL")]
  guards -->|cache de permissões| redis[("Redis")]
  mod -->|arquivos privados| drive["fs · S3 · Spaces<br/>R2 · GCS"]
  mod -->|templates Edge| mail["SMTP · Mailgun"]

  classDef edge fill:#4F35C9,stroke:#1e293b,color:#fff
  classDef app fill:#704FF2,stroke:#1e293b,color:#fff
  classDef data fill:#9981F6,stroke:#1e293b,color:#fff
  classDef ext fill:#1e293b,stroke:#9981F6,color:#fff
  class kernel,guards edge
  class mod app
  class pg,redis data
  class client,drive,mail ext
```

- Cada domínio vive em `app/modules/<dominio>/` e é dono dos seus controllers, services, repositories, models, validators
  e `routes.ts`. As dependências são injetadas com `@inject()`.
- Importe por `#modules/*`, `#shared/*`, `#exceptions/*` e os demais aliases do `package.json`.
- Os generators do Ace usam o layout padrão do framework: mova o arquivo gerado para o módulo dele e ajuste os imports.

<details>
<summary><b>Layout do repositório</b></summary>

| Caminho           | O que é                                                                                     |
| :---------------- | :------------------------------------------------------------------------------------------ |
| `app/modules/`    | Os oito módulos de domínio                                                                  |
| `app/shared/`     | Guard JWT, middleware, serviços compartilhados e o repository Lucid base                    |
| `app/exceptions/` | Erros tipados e o handler de exceções                                                       |
| `start/`          | Validação de ambiente, middleware, limites de requisição, health checks e registro de rotas |
| `config/`         | Configuração do framework e das integrações                                                 |
| `database/`       | Migrations, factories e seeders                                                             |
| `resources/`      | Templates Edge de email e traduções                                                         |
| `commands/`       | `permission:sync`, que recria as permissões padrão e as atribui aos papéis                  |
| `tests/`          | Suítes Japa unitárias e funcionais                                                          |
| `docs/`           | OpenAPI, ReDoc e exemplos HTTP                                                              |

</details>

## Autenticação

O JWT de acesso dura **15 minutos** e o refresh token opaco, **3 dias**. Só um HMAC do refresh token é gravado. Cada
renovação devolve um par novo: substitua as duas credenciais salvas e serialize as renovações.

```mermaid
sequenceDiagram
  autonumber
  participant C as Cliente
  participant A as API
  participant D as PostgreSQL
  C->>A: POST /sessions/sign-in
  A-->>C: access (15 min) + refresh R1 (3 dias)
  C->>A: POST /sessions/refresh com R1
  A->>D: revoga R1, grava o HMAC de R2
  A-->>C: novo access + refresh R2
  Note over C,A: alguém reutiliza R1
  C->>A: POST /sessions/refresh com R1
  A->>D: nova geração de credenciais, revoga todo refresh token
  A-->>C: 401, todas as credenciais anteriores deixam de valer
```

| Modo                | Como funciona                                                                                                                                                                                                                      |
| :------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bearer** (padrão) | Envie `Authorization: Bearer <auth.access_token>`. O login recebe `uid` e `password`; o cadastro exige senha confirmada com pelo menos 8 caracteres                                                                                |
| **Cookie + CSRF**   | Chame `GET /api/v1/sessions/csrf`, preserve os cookies e envie o `csrf_token` do JSON como `X-CSRF-TOKEN` nas requisições de mutação. Passe `auth_mode: "cookie"` no login, cadastro ou refresh; emitir o cookie também exige CSRF |

<details>
<summary><b>Detalhes de cookie, logout e invalidação</b></summary>

- O modo cookie também devolve o par de tokens no JSON; só o JWT de acesso vai para o cookie HttpOnly.
- Requisições de mutação que carregam esse cookie exigem CSRF mesmo com um header `Authorization`.
- Como alternativa, envie o valor do cookie `XSRF-TOKEN` em `X-XSRF-TOKEN`. Ele **não** é o token do JSON de bootstrap.
- Trocar ou redefinir a senha e excluir a conta invalidam as credenciais anteriores.
- O logout revoga o refresh token informado. JWTs Bearer já emitidos podem continuar válidos até expirar.

</details>

## Tenants e permissões

Participação no tenant e RBAC são separados: a participação decide **de quem são os dados** que você alcança, e as
permissões, **o que você pode fazer**. Usuários, papéis, permissões e registros de auditoria são **globais**.

| Aspecto            | Contrato                                                                                                                                               |
| :----------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tenant ativo**   | `X-Tenant-Id`, depois o `tenantId` verificado do JWT, depois a primeira participação ativa. Um tenant explícito que você não acessa é rejeitado        |
| **Troca**          | `POST /api/v1/tenants/switch` recebe `tenant_id` e emite um novo par de credenciais                                                                    |
| **Papéis**         | `root`, `admin`, `editor`, `user` e `guest`, com permissões herdadas. Só ROOT atribui permissões; os demais só delegam os papéis inferiores permitidos |
| **Arquivos**       | As consultas usam o `ctx.tenant.id` verificado. Downloads conferem a participação no tenant da URL e exigem `files.read`                               |
| **Suas entidades** | Declare `tenant_id` e filtre toda operação do repository pelo tenant verificado                                                                        |
| **Cadastro**       | `REGISTRATION_WORKSPACE_MODE=personal` cria um workspace; `none` deixa as participações para a sua aplicação                                           |

## API

Navegue pelo ReDoc em `/docs`. O contrato fonte é o [docs/openapi.yaml](docs/openapi.yaml).

| Grupo             | Endpoints em `/api/v1`                                                   | Finalidade                                                              |
| :---------------- | :----------------------------------------------------------------------- | :---------------------------------------------------------------------- |
| **Sessões**       | `/sessions/*`                                                            | Cadastro, login, bootstrap CSRF, refresh, logout e recuperação de senha |
| **Verificação**   | `/verify-email`, `/resend-verification-email`                            | Verificar um email ou reenviar o link                                   |
| **Conta atual**   | `/me`, `/me/roles`, `/me/permissions`                                    | Perfil, papéis, permissões e exclusão da conta                          |
| **Usuários**      | `/users`, `/users/:id`                                                   | Listagem e CRUD autorizados; a exclusão é lógica                        |
| **Administração** | `/admin/roles/*`, `/admin/permissions`, `/admin/users/*`                 | Atribuição de papéis e gestão de permissões                             |
| **Tenants**       | `/tenants`, `/tenants/me`, `/tenants/switch`                             | Criar, listar participações e trocar de workspace                       |
| **Arquivos**      | `/files`, `/files/upload`, `/files/:id`, `/files/:tenantId/:id/download` | Ciclo de vida de arquivos privados                                      |
| **Operação**      | `/health`, e `/version` fora do prefixo                                  | Prontidão e informações do pacote                                       |

<details>
<summary><b>Limites de requisição</b></summary>

Definidos em [start/limiter.ts](start/limiter.ts); `LIMITER_STORE` escolhe `database`, `redis` ou `memory`.

| Escopo                                         | Limite                                      | Ao exceder         |
| :--------------------------------------------- | :------------------------------------------ | :----------------- |
| Login e cadastro, por IP + identidade          | 5 a cada 15 min                             | bloqueio de 30 min |
| Login e cadastro, por IP                       | 30 a cada 15 min                            |                    |
| Pedido de recuperação de senha, por IP + email | 5 a cada 15 min                             | bloqueio de 30 min |
| Redefinição de senha, por IP                   | 10 a cada 15 min                            | bloqueio de 30 min |
| Reenvio de verificação, por usuário            | 1 por min                                   |                    |
| Usuários, CSRF, refresh e logout               | 100 por min autenticado, 10 por min anônimo |                    |
| Administração de permissões, por usuário       | 200 por min                                 |                    |
| Uploads, por usuário                           | 10 por hora                                 | bloqueio de 1 h    |
| `/docs` e `/version`                           | 60 por min autenticado, 20 por min anônimo  |                    |

</details>

## Configuração

O [.env.example](.env.example) documenta todas as variáveis; o [start/env.ts](start/env.ts) as valida na inicialização.

| Variáveis                                                                                           | Finalidade                                                                              |
| :-------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| `APP_NAME`, `APP_URL`, `APP_SOURCE_URL`, `APP_KEY`                                                  | Identidade, links gerados e a chave de criptografia                                     |
| `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`, `EMAIL_VERIFICATION_SECRET`, `PASSWORD_RESET_SECRET` | Segredos independentes para produção                                                    |
| `JWT_*`, `SESSION_COOKIE_NAME`, `SESSION_DRIVER`                                                    | Identidade dos tokens, cookies e sessões de CSRF                                        |
| `PASSWORD_RESET_URL`, `PASSWORD_RESET_TTL_MINUTES`                                                  | Sua página de redefinição e a validade do link; sem URL, o email traz instruções da API |
| `REGISTRATION_WORKSPACE_MODE`                                                                       | `personal` ou `none`                                                                    |
| `DB_*`, `REDIS_*`, `LIMITER_STORE`                                                                  | Banco, Redis e armazenamento dos limites de requisição                                  |
| `DRIVE_DISK`                                                                                        | `fs`, `s3`, `spaces`, `r2` ou `gcs`, com as credenciais do provedor                     |
| `MAIL_*`, `SMTP_*`, `MAILGUN_*`                                                                     | Envio por SMTP ou Mailgun                                                               |

## Docker e produção

```sh
docker compose up --build    # API em :3333, PostgreSQL 16, Redis 7 e Mailpit em :8025
```

O [Dockerfile](Dockerfile) multi-stage instala as dependências de produção, executa as migrations pendentes e inicia o
servidor compilado. O Compose guarda os uploads no volume `uploads`.

> [!WARNING]
> As credenciais do [docker-compose.yml](docker-compose.yml) são exemplos de desenvolvimento. Troque todos os segredos
> fora de ambientes descartáveis.

<details>
<summary><b>Checklist de produção</b></summary>

- **Segredos:** use valores independentes em cada `*_SECRET` e políticas de bucket privado.
- **HTTPS:** defina `APP_URL` com a origem HTTPS pública e revise os proxies confiáveis em [config/app.ts](config/app.ts).
- **Clientes de navegador:** liste as origens em [config/cors.ts](config/cors.ts) e envie `credentials: 'include'`. Os
  cookies usam `SameSite=Lax` por padrão e `Secure` em produção; CORS sozinho não habilita cookies entre sites. Revise as
  políticas dos cookies de acesso, sessão e XSRF em conjunto, sem desligar o CSRF.
- **GCS:** quando informado, `GCS_KEY` deve ser o JSON válido de uma service account. Deixe-o ausente para usar as
  Application Default Credentials.
- **Objetos cloud já públicos** precisam de uma migração separada da política de acesso.

</details>

## Documentação

| Você quer…                                                  | Vá para                                                                       |
| :---------------------------------------------------------- | :---------------------------------------------------------------------------- |
| Testar cada endpoint                                        | [docs/api.http](docs/api.http)                                                |
| Gerar um cliente                                            | [docs/openapi.yaml](docs/openapi.yaml)                                        |
| Migrar da API anterior                                      | [MIGRATION.md](MIGRATION.md)                                                  |
| Conhecer as convenções, ou apontá-las a um agente de código | [AGENTS.md](AGENTS.md) · [CLAUDE.md](CLAUDE.md)                               |
| Enviar uma mudança                                          | [CONTRIBUTING.md](CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |
| Relatar uma vulnerabilidade                                 | [SECURITY.md](SECURITY.md)                                                    |

## Desenvolvimento

| Comando                       | Finalidade                                                                     |
| :---------------------------- | :----------------------------------------------------------------------------- |
| `pnpm dev`                    | Servidor de desenvolvimento com HMR                                            |
| `pnpm ace <comando>`          | Comandos Ace, incluindo migrations e seeders                                   |
| `pnpm lint` / `pnpm lint:fix` | Checagens / correções do ESLint                                                |
| `pnpm typecheck`              | Checagem de TypeScript                                                         |
| `pnpm test`                   | Suíte unitária                                                                 |
| `pnpm test:e2e`               | Suítes unitária e funcional                                                    |
| `pnpm format`                 | Prettier no repositório inteiro                                                |
| `pnpm build`                  | Compila a API de produção em `build/`                                          |
| `pnpm start`                  | Executa a API compilada, a partir do diretório de build                        |
| `pnpm docker`                 | Na aplicação compilada: executa as migrations e inicia o servidor, sem seeders |

> [!CAUTION]
> As duas suítes precisam de PostgreSQL e Redis, rodam migrations e seeders, e a funcional **limpa o banco Redis
> selecionado**. Use instâncias descartáveis exclusivas e, se preciso, sobrescreva `DB_*` e `REDIS_*` do `.env.test`.

Os testes ficam em `tests/unit/` e `tests/functional/`, como `*.spec.ts`, e simulam o envio de email. O TypeScript 7
(`typescript-native`) fornece o `tsc`; o alias `typescript` fica no TypeScript 6 para compatibilidade das ferramentas.

A [CI](.github/workflows/ci-cd.yml) roda em pushes para `main` e `develop` e em pull requests para `main`: instalação
congelada, lint, typecheck, todas as suítes e build. Um segundo job sobe a imagem de produção com o Compose e confere a saúde dela.

## Contribuição

- Siga a estrutura de módulos e adicione cobertura de regressão quando o comportamento mudar.
- Mantenha o OpenAPI e os exemplos HTTP alinhados com rotas e payloads.
- Use Conventional Commits, como `fix(auth): invalidate stale credentials`, e abra o pull request para a `main`.
- Antes de enviar: `pnpm lint && pnpm typecheck && pnpm test:e2e && pnpm build`.

Bugs e propostas vão para as [issues](https://github.com/gabrielmaialva33/adonis-kit/issues); vulnerabilidades, pelo canal privado descrito no
[SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE) © Gabriel Maia

<div align="center">
<img src=".github/assets/footer.svg" width="100%" alt="">
</div>
