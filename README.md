<div align="center">

<img src=".github/assets/header.svg" width="100%" alt="adonis-kit: REST API starter for multi-tenant SaaS">

<p>
  <a href="https://github.com/gabrielmaialva33/adonis-kit/actions/workflows/ci-cd.yml"><img alt="CI status" src="https://img.shields.io/github/actions/workflow/status/gabrielmaialva33/adonis-kit/ci-cd.yml?branch=main&amp;label=CI&amp;style=flat-square&amp;labelColor=1e293b&amp;logo=githubactions&amp;logoColor=white"></a>
  <a href="package.json"><img alt="Package version" src="https://img.shields.io/github/package-json/v/gabrielmaialva33/adonis-kit?label=version&amp;color=704FF2&amp;style=flat-square&amp;labelColor=1e293b"></a>
  <a href="#quick-start"><img alt="Node.js 24 LTS" src="https://img.shields.io/badge/Node.js-24_LTS-5FA04E?style=flat-square&amp;labelColor=1e293b&amp;logo=nodedotjs&amp;logoColor=white"></a>
  <a href="https://adonisjs.com/"><img alt="AdonisJS 7" src="https://img.shields.io/badge/AdonisJS-7-5A45FF?style=flat-square&amp;labelColor=1e293b&amp;logo=adonisjs&amp;logoColor=white"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript 7" src="https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&amp;labelColor=1e293b&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="docker-compose.yml"><img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&amp;labelColor=1e293b&amp;logo=postgresql&amp;logoColor=white"></a>
  <a href="docker-compose.yml"><img alt="Redis 7" src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&amp;labelColor=1e293b&amp;logo=redis&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-64748B?style=flat-square&amp;labelColor=1e293b"></a>
</p>

<p>
  <b>English</b> · <a href="README-pt.md">Português (Brasil)</a>
</p>

**Free and open source** · 📖 **[API contract](docs/openapi.yaml)** · 🧪 **[HTTP examples](docs/api.http)** ·
🔀 **[Migration guide](MIGRATION.md)**

> Sign-up, rotating tokens, workspaces, permissions and private files, already wired together and tested. Clone it,
> bring your own web, mobile or service client, and start on the part that is actually your product.

<img src=".github/assets/preview.svg" width="88%" alt="HTTP request with a Bearer JWT and X-Tenant-Id, and the JSON response with a private file URL">

</div>

> [!IMPORTANT]
> **This is a template you own, not a library you import.** It is **pre-1.0 (0.9.0)** and API-only: there is no frontend,
> and Edge only renders emails. Adopting it in an existing application? Read [MIGRATION.md](MIGRATION.md) first.

## Contents

- [Overview](#overview)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Authentication](#authentication)
- [Tenants and permissions](#tenants-and-permissions)
- [API](#api)
- [Configuration](#configuration)
- [Docker and production](#docker-and-production)
- [Documentation](#documentation)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Overview

<table>
<tr>
<td width="33%" valign="top">

### 🔐 Account lifecycle

Sign-up, sign-in, email verification, password reset and account deletion. Refresh tokens rotate, and replaying a used
one ends every session of that account.

</td>
<td width="33%" valign="top">

### 🏢 Tenant workspaces

N:N memberships through `user_tenants`. The active workspace comes from a header or the token, and membership is checked
before it is used.

</td>
<td width="33%" valign="top">

### 👥 Hierarchical RBAC

Global roles, inherited permissions, direct and temporary grants, ownership checks and a Redis permission cache. Every
permission check is audited.

</td>
</tr>
<tr>
<td valign="top">

### 📁 Private storage

Upload, list, download and delete on the filesystem, S3, DigitalOcean Spaces, Cloudflare R2 or GCS. Every download is
authorized; there are no public URLs.

</td>
<td valign="top">

### 📖 HTTP contracts

JSON endpoints with VineJS validation, per-identity rate limits, an OpenAPI document served through ReDoc and runnable
HTTP examples.

</td>
<td valign="top">

### 🧪 Tested for real

Japa unit and functional suites against PostgreSQL and Redis, plus deployment checks that keep Node, pnpm, Docker and CI
in step.

</td>
</tr>
</table>

|               |                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------- |
| **Runtime**   | Node **24.24.0** ([.nvmrc](.nvmrc)) and pnpm **11.29.1** ([package.json](package.json))        |
| **Backend**   | AdonisJS 7, Lucid ORM, VineJS, TypeScript 6/7                                                  |
| **Data**      | PostgreSQL; Redis for the permission cache and, optionally, rate limits                        |
| **Modules**   | `auth` · `users` · `roles` · `permissions` · `tenants` · `files` · `audits` · `health`         |
| **Addresses** | API on `http://localhost:3333/api/v1`, ReDoc on `/docs`, specification on `/docs/openapi.yaml` |
| **Languages** | API messages in English and Portuguese                                                         |

## Quick start

```sh
git clone https://github.com/gabrielmaialva33/adonis-kit.git
cd adonis-kit
pnpm install --frozen-lockfile
cp .env.example .env
pnpm ace generate:key                          # writes APP_KEY to .env

docker compose up -d postgres redis mailpit    # the defaults in .env.example match these services
pnpm ace migration:run
pnpm ace db:seed                               # sample users and a default workspace, development only
pnpm dev                                       # http://localhost:3333/docs
```

Then create your own account. Mailpit shows the emails the API sends at `http://localhost:8025`.

```sh
curl http://localhost:3333/api/v1/sessions/sign-in \
  -H 'Content-Type: application/json' \
  -d '{"uid":"person@example.com","password":"development-password"}'

curl http://localhost:3333/api/v1/files \
  -H 'Authorization: Bearer <auth.access_token>' \
  -H 'X-Tenant-Id: <tenant_id>'
```

> [!NOTE]
> Always run Ace as `pnpm ace <command>`. `node ace` skips the TypeScript loader and fails.

<details>
<summary><b>Prerequisites</b></summary>

- **Node 24.24.0** and **pnpm 11.29.1**, the pinned versions. With Mise: `mise exec node@24.24.0 -- <command>`.
- **PostgreSQL**, **Redis** and a development mail server. The Compose file provides all three; to use your own, edit
  `DB_*`, `REDIS_*` and `SMTP_*` in `.env`.
- With a **remote Docker context**, published ports belong to the remote host. Point the connections in `.env` at it.

</details>

<details>
<summary><b>Schema changes before 1.0</b></summary>

Unshipped schema changes go into the original `create_*` migration, and disposable development and test databases are
recreated afterwards. Existing application data needs a separate, reviewed migration plan.

</details>

## Architecture

```mermaid
flowchart LR
  client([Web · mobile · service]) -->|"HTTP · JSON"| kernel

  subgraph api["adonis-kit"]
    kernel["start/kernel<br/>CORS · session · CSRF · locale"] --> guards["route middleware<br/>auth · tenant · permission"]
    guards --> mod["app/modules<br/>controller → service<br/>→ repository → model"]
  end

  mod --> pg[("PostgreSQL")]
  guards -->|permission cache| redis[("Redis")]
  mod -->|private files| drive["fs · S3 · Spaces<br/>R2 · GCS"]
  mod -->|Edge templates| mail["SMTP · Mailgun"]

  classDef edge fill:#4F35C9,stroke:#1e293b,color:#fff
  classDef app fill:#704FF2,stroke:#1e293b,color:#fff
  classDef data fill:#9981F6,stroke:#1e293b,color:#fff
  classDef ext fill:#1e293b,stroke:#9981F6,color:#fff
  class kernel,guards edge
  class mod app
  class pg,redis data
  class client,drive,mail ext
```

- Each domain lives in `app/modules/<domain>/` and owns its controllers, services, repositories, models, validators and
  `routes.ts`. Dependencies are injected with `@inject()`.
- Import through `#modules/*`, `#shared/*`, `#exceptions/*` and the other aliases in `package.json`.
- Ace generators target the framework's default layout: move the generated file into its module and fix the imports.

<details>
<summary><b>Repository layout</b></summary>

| Path              | What it is                                                                            |
| :---------------- | :------------------------------------------------------------------------------------ |
| `app/modules/`    | The eight domain modules                                                              |
| `app/shared/`     | JWT guard, middleware, shared services and the base Lucid repository                  |
| `app/exceptions/` | Typed errors and the exception handler                                                |
| `start/`          | Environment validation, middleware, rate limits, health checks and route registration |
| `config/`         | Framework and integration configuration                                               |
| `database/`       | Migrations, factories and seeders                                                     |
| `resources/`      | Edge email templates and translations                                                 |
| `commands/`       | `permission:sync`, which recreates the default permissions and assigns them to roles  |
| `tests/`          | Japa unit and functional suites                                                       |
| `docs/`           | OpenAPI, ReDoc and HTTP examples                                                      |

</details>

## Authentication

The access JWT lasts **15 minutes** and the opaque refresh token **3 days**. Only an HMAC of the refresh token is stored.
Each refresh returns a new pair, so replace both saved credentials and serialize refresh calls.

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant A as API
  participant D as PostgreSQL
  C->>A: POST /sessions/sign-in
  A-->>C: access (15 min) + refresh R1 (3 days)
  C->>A: POST /sessions/refresh with R1
  A->>D: revoke R1, store the HMAC of R2
  A-->>C: new access + refresh R2
  Note over C,A: someone replays R1
  C->>A: POST /sessions/refresh with R1
  A->>D: new credential generation, revoke every refresh token
  A-->>C: 401, all earlier credentials are now invalid
```

| Mode                 | How it works                                                                                                                                                                                                              |
| :------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Bearer** (default) | Send `Authorization: Bearer <auth.access_token>`. Sign-in takes `uid` and `password`; sign-up needs a confirmed password of at least 8 characters                                                                         |
| **Cookie + CSRF**    | Call `GET /api/v1/sessions/csrf`, keep the cookies, and send its JSON `csrf_token` as `X-CSRF-TOKEN` on unsafe requests. Pass `auth_mode: "cookie"` on sign-in, sign-up or refresh; issuing the cookie also requires CSRF |

<details>
<summary><b>Cookie, logout and invalidation details</b></summary>

- Cookie mode still returns the token pair in JSON; only the access JWT goes into the HttpOnly cookie.
- Unsafe requests that carry that cookie require CSRF even when an `Authorization` header is present.
- You may send the `XSRF-TOKEN` cookie value as `X-XSRF-TOKEN` instead. It is **not** the JSON bootstrap token.
- Changing or resetting the password and deleting the account invalidate earlier credentials.
- Logout revokes the refresh token you submit. Bearer access JWTs already issued can stay valid until they expire.

</details>

## Tenants and permissions

Tenant membership and RBAC are separate: membership decides **whose data** you reach, permissions decide **what you can
do**. Users, roles, permissions and audit records are **global**.

| Concern           | Contract                                                                                                                                                                     |
| :---------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Active tenant** | `X-Tenant-Id`, then the verified `tenantId` in the JWT, then the first active membership. An explicit tenant you cannot access is rejected                                   |
| **Switching**     | `POST /api/v1/tenants/switch` takes `tenant_id` and issues a new credential pair                                                                                             |
| **Roles**         | `root`, `admin`, `editor`, `user` and `guest`, with inherited permissions. Only ROOT assigns permissions; other actors can delegate only the lower roles they are allowed to |
| **Files**         | Queries use the verified `ctx.tenant.id`. Downloads check membership in the tenant in the URL and require `files.read`                                                       |
| **Your entities** | Declare `tenant_id` and scope every repository operation to the verified tenant                                                                                              |
| **Sign-up**       | `REGISTRATION_WORKSPACE_MODE=personal` creates a workspace; `none` leaves memberships to your application                                                                    |

## API

Browse ReDoc at `/docs`. The source contract is [docs/openapi.yaml](docs/openapi.yaml).

| Group               | Endpoints under `/api/v1`                                                | Purpose                                                                 |
| :------------------ | :----------------------------------------------------------------------- | :---------------------------------------------------------------------- |
| **Sessions**        | `/sessions/*`                                                            | Sign-up, sign-in, CSRF bootstrap, refresh, logout and password recovery |
| **Verification**    | `/verify-email`, `/resend-verification-email`                            | Verify an email or resend the link                                      |
| **Current account** | `/me`, `/me/roles`, `/me/permissions`                                    | Profile, roles, permissions and account deletion                        |
| **Users**           | `/users`, `/users/:id`                                                   | Authorized listing and CRUD; deletion is soft                           |
| **Administration**  | `/admin/roles/*`, `/admin/permissions`, `/admin/users/*`                 | Role assignment and permission management                               |
| **Tenants**         | `/tenants`, `/tenants/me`, `/tenants/switch`                             | Create, list memberships and switch workspaces                          |
| **Files**           | `/files`, `/files/upload`, `/files/:id`, `/files/:tenantId/:id/download` | Private file lifecycle                                                  |
| **Operations**      | `/health`, and `/version` outside the prefix                             | Readiness and package information                                       |

<details>
<summary><b>Rate limits</b></summary>

Defined in [start/limiter.ts](start/limiter.ts); `LIMITER_STORE` selects `database`, `redis` or `memory`.

| Scope                                  | Limit                                      | When exceeded      |
| :------------------------------------- | :----------------------------------------- | :----------------- |
| Sign-in and sign-up, per IP + identity | 5 per 15 min                               | blocked for 30 min |
| Sign-in and sign-up, per IP            | 30 per 15 min                              |                    |
| Password reset request, per IP + email | 5 per 15 min                               | blocked for 30 min |
| Password reset, per IP                 | 10 per 15 min                              | blocked for 30 min |
| Verification resend, per user          | 1 per min                                  |                    |
| Users, CSRF, refresh and logout        | 100 per min signed in, 10 per min as guest |                    |
| Permission administration, per user    | 200 per min                                |                    |
| Uploads, per user                      | 10 per hour                                | blocked for 1 h    |
| `/docs` and `/version`                 | 60 per min signed in, 20 per min as guest  |                    |

</details>

## Configuration

[.env.example](.env.example) documents every variable; [start/env.ts](start/env.ts) validates them at startup.

| Variables                                                                                           | Purpose                                                                              |
| :-------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| `APP_NAME`, `APP_URL`, `APP_SOURCE_URL`, `APP_KEY`                                                  | Identity, generated links and the encryption key                                     |
| `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`, `EMAIL_VERIFICATION_SECRET`, `PASSWORD_RESET_SECRET` | Independent secrets for production                                                   |
| `JWT_*`, `SESSION_COOKIE_NAME`, `SESSION_DRIVER`                                                    | Token identity, cookies and CSRF sessions                                            |
| `PASSWORD_RESET_URL`, `PASSWORD_RESET_TTL_MINUTES`                                                  | Your reset page and link lifetime; without a URL, the email carries API instructions |
| `REGISTRATION_WORKSPACE_MODE`                                                                       | `personal` or `none`                                                                 |
| `DB_*`, `REDIS_*`, `LIMITER_STORE`                                                                  | Database, Redis and rate-limit store                                                 |
| `DRIVE_DISK`                                                                                        | `fs`, `s3`, `spaces`, `r2` or `gcs`, with the provider's credentials                 |
| `MAIL_*`, `SMTP_*`, `MAILGUN_*`                                                                     | SMTP or Mailgun delivery                                                             |

## Docker and production

```sh
docker compose up --build    # API on :3333, PostgreSQL 16, Redis 7 and Mailpit on :8025
```

The multi-stage [Dockerfile](Dockerfile) installs production dependencies, runs pending migrations and starts the
compiled server. Compose keeps uploads in the `uploads` volume.

> [!WARNING]
> The credentials in [docker-compose.yml](docker-compose.yml) are development placeholders. Replace every secret outside
> disposable environments.

<details>
<summary><b>Production checklist</b></summary>

- **Secrets:** use independent values for each `*_SECRET`, and private bucket policies.
- **HTTPS:** set `APP_URL` to the public HTTPS origin and review the trusted proxies in [config/app.ts](config/app.ts).
- **Browser clients:** list their origins in [config/cors.ts](config/cors.ts) and send `credentials: 'include'`. Cookies
  default to `SameSite=Lax` and are `Secure` in production; CORS alone does not enable cross-site cookies. Review the
  access, session and XSRF cookie policies together, without disabling CSRF.
- **GCS:** `GCS_KEY`, when set, must be valid service-account JSON. Leave it unset to use Application Default Credentials.
- **Existing cloud objects** that are public need a separate access-policy migration.

</details>

## Documentation

| You want to…                                           | Go to                                                                         |
| :----------------------------------------------------- | :---------------------------------------------------------------------------- |
| Try every endpoint                                     | [docs/api.http](docs/api.http)                                                |
| Generate a client                                      | [docs/openapi.yaml](docs/openapi.yaml)                                        |
| Move from the previous API                             | [MIGRATION.md](MIGRATION.md)                                                  |
| Learn the conventions, or point a coding agent at them | [AGENTS.md](AGENTS.md) · [CLAUDE.md](CLAUDE.md)                               |
| Send a change                                          | [CONTRIBUTING.md](CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |
| Report a vulnerability                                 | [SECURITY.md](SECURITY.md)                                                    |

## Development

| Command                       | Purpose                                                                             |
| :---------------------------- | :---------------------------------------------------------------------------------- |
| `pnpm dev`                    | Development server with HMR                                                         |
| `pnpm ace <command>`          | Ace commands, including migrations and seeders                                      |
| `pnpm lint` / `pnpm lint:fix` | ESLint checks / fixes                                                               |
| `pnpm typecheck`              | TypeScript check                                                                    |
| `pnpm test`                   | Unit suite                                                                          |
| `pnpm test:e2e`               | Unit and functional suites                                                          |
| `pnpm format`                 | Prettier on the whole repository                                                    |
| `pnpm build`                  | Compile the production API into `build/`                                            |
| `pnpm start`                  | Run the compiled API, from the build directory                                      |
| `pnpm docker`                 | From the compiled application: run migrations and start the server, without seeding |

> [!CAUTION]
> Both suites need PostgreSQL and Redis, run migrations and seeders, and the functional one **flushes the selected Redis
> database**. Use dedicated disposable instances and override `DB_*` and `REDIS_*` from `.env.test` when needed.

Tests live in `tests/unit/` and `tests/functional/` as `*.spec.ts`, and fake email delivery. TypeScript 7
(`typescript-native`) supplies `tsc`; the `typescript` alias stays on TypeScript 6 for tooling compatibility.

[CI](.github/workflows/ci-cd.yml) runs on pushes to `main` and `develop` and on pull requests to `main`: frozen install,
lint, typecheck, all suites and build. A second job boots the production image with Compose and checks its health.

## Contributing

- Follow the module structure and add regression coverage when behavior changes.
- Keep OpenAPI and the HTTP examples in step with routes and payloads.
- Use Conventional Commits, such as `fix(auth): invalidate stale credentials`, and open the pull request against `main`.
- Before submitting: `pnpm lint && pnpm typecheck && pnpm test:e2e && pnpm build`.

Bugs and proposals go to [issues](https://github.com/gabrielmaialva33/adonis-kit/issues); vulnerabilities go through the private channel in
[SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © Gabriel Maia

<div align="center">
<img src=".github/assets/footer.svg" width="100%" alt="">
</div>
