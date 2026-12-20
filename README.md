# RealmStack

[![CI](https://github.com/zykosince94/realmstack/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/zykosince94/realmstack/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-6BA539?logo=openapiinitiative&logoColor=white)

**An open-source, self-hosted backend for games: player accounts, inventory, economy, progression, leaderboards, achievements, quests, cloud saves and moderation behind one API.**

Most live games need the same services, and the hard parts are the same each time: a retried request must not pay a reward twice, a balance must never go negative, and one game must never see another's players. RealmStack solves those once. One deployment serves many games, each with isolated environments, and designers change content from a dashboard without a redeploy.

This repository is the Go API. The React dashboard and the full-stack demo live in [realmstack-frontend](https://github.com/zykosince94/realmstack-frontend).

## [Try the online demo](https://zykosince94.github.io/demos/realmstack/)

The real dashboard with a sample game project, in your browser. There is nothing to install: the sign-in is already filled in, and the demo is read-only.

![RealmStack dashboard with online players, concurrent players and daily active players](docs/screenshots/dashboard.png)

[Features](#features) · [Why it stands out](#why-it-stands-out) · [Architecture](#architecture) · [Tech stack](#tech-stack) · [Quick start](#quick-start) · [Testing](#testing) · [Reference](#reference) · [Contributing](#open-source)

## Features

| | |
|---|---|
| **Players** | Registration and login, rotating sessions, profiles, versioned cloud saves, bans with expiry and history |
| **Economy and progression** | Items, stacks and equipment, multiple currencies, full transaction history, versioned XP curves, seasonal leaderboards |
| **Live content** | Achievements, multi-stage quests with prerequisites, daily and weekly resets, player stats and flags |
| **Configuration** | Draft, validate, publish and roll back; optional AI assistant that proposes content using your own provider key |
| **Operations** | Projects and environments, player management, activity metrics, quotas, batch writes, data verification and rebuild commands |

## Why it stands out

- **Retries never pay twice.** Player-state writes take an `Idempotency-Key`. The key, the change and its ledger rows commit in one transaction; a retry gets the original response, and reusing a key for a different request gets `409`. See [`idempotency.go`](internal/platform/idempotency.go).
- **Tenant isolation goes down to the schema.** Scope comes from the credential, never from the request body, and composite foreign keys stop a row from pointing at another tenant's player. Another tenant's ID returns `404`. See [`tenancy.go`](internal/platform/tenancy.go).
- **Every change of value is auditable.** Currency, XP, scores, stats and claims are written to ledgers whose database triggers reject `UPDATE` and `DELETE`. Corrections are new rows.
- **One goal engine powers achievements and quests.** Both share nine condition types and one reward path. Progress is computed from recorded facts instead of being stored, so it cannot drift. See [`internal/goals`](internal/goals).
- **Content ships like code.** Publishing validates the whole draft and creates an immutable version. Rollback publishes an older version as a new one, so history is never rewritten. See [`internal/catalog`](internal/catalog).
- **The AI assistant cannot touch the live game.** It sees only the draft, its output passes the same validation as hand-written configuration, and a person applies and publishes it. See [`internal/ai`](internal/ai).

## Architecture

```mermaid
flowchart LR
  Client[Game client] -->|Player token| API[Go API]
  Server[Trusted game server] -->|Server credential| API
  Dashboard[React dashboard] -->|Dashboard token| API
  API --> PG[(PostgreSQL 17)]
  API -. optional .-> Redis[(Redis rank projection)]
  API -. optional .-> LLM[AI provider]
```

RealmStack is a modular monolith: one deployable API with a package per domain. PostgreSQL is the source of truth, and the API can run as several instances. This is what happens when a game server grants a reward:

```mermaid
sequenceDiagram
  participant S as Game server
  participant A as API
  participant P as PostgreSQL
  S->>A: POST grant + Idempotency-Key
  A->>A: Resolve tenant from the credential
  A->>P: BEGIN, lock the key, look it up
  alt Key already used for this request
    P-->>A: Stored status and result
    A-->>S: Original response, nothing applied again
  else New key
    A->>P: Change inventory, append to ledger, update totals
    A->>P: Store the result and COMMIT
    A-->>S: New result
  end
```

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| API | **Go 1.27, Gin** | A small static binary, cheap concurrency and explicit handlers |
| Data | **PostgreSQL 17, pgx v5** | Transactions, constraints, partitions and advisory locks do the correctness work |
| Contract | **OpenAPI 3** | One document checked against the router and used to generate the dashboard's typed client |
| Auth | **JWT, bcrypt, rotating refresh tokens** | Short-lived access tokens, with reuse of an old refresh token revoking its session family |
| AI (optional) | **OpenAI or any compatible provider** | Bring your own key; structured output is validated before use |
| Delivery | **Docker, GitHub Actions, k6** | One-command environments, CI on real databases and a reproducible load test |

Three trade-offs shape the code:

- **Hand-written SQL instead of an ORM.** Locks, conditional updates and round trips are the design, so they stay visible. The cost is more code per query.
- **Redis is optional.** It only speeds up leaderboard ranks. Without it, or while it catches up, ranks come from PostgreSQL.
- **Derived data must be provable.** Best scores and goal totals are written in the same transaction as their ledger rows, and `realmstack-admin verify` recomputes and compares them.

## Quick start

### Full stack with dashboard

You need Git and Docker. The folder names matter: the dashboard's Compose file builds the API from a sibling folder called `realmstack-backend`.

```sh
git clone https://github.com/zykosince94/realmstack.git realmstack-backend
git clone https://github.com/zykosince94/realmstack-frontend.git
cd realmstack-frontend
cp .env.example .env
docker compose up -d --build --wait
```

Open <http://localhost:5174> and sign in as `admin@realmstack.local` with `RealmStackLocal!2026`. The demo project comes with items, quests, achievements, players and a month of activity.

### API only

```sh
git clone https://github.com/zykosince94/realmstack.git realmstack-backend
cd realmstack-backend
docker compose up -d --build --wait
```

The API listens on <http://localhost:8080>. Both stacks use that port, so run one at a time.

### Try it

Sign in as the demo player and copy `data.player.id` from the response:

```sh
curl -s http://localhost:8080/v1/players/login -H 'Content-Type: application/json' \
  -d '{"public_environment_id":"pub_realmstack_demo_dev","email":"player@realmstack.local","password":"PlayerLocal!2026"}'
```

Grant a potion as the game server, then run the same command again. The second call returns the same result and grants nothing more:

```sh
curl -s http://localhost:8080/v1/server/players/PLAYER_ID/items/grant \
  -H 'X-Server-Credential: rs_demo.realmstack-local-server-secret' \
  -H 'Idempotency-Key: demo-reward-001' \
  -H 'Content-Type: application/json' \
  -d '{"item_key":"health_potion","quantity":1,"reason":"demo_reward"}'
```

<details>
<summary>All demo credentials (local use only)</summary>

| Purpose | Value |
|---|---|
| Dashboard | `admin@realmstack.local` / `RealmStackLocal!2026` |
| Clean workspace, no projects | `admin` / `RealmStackLocal!2026` |
| Player | `player@realmstack.local` / `PlayerLocal!2026` |
| Public environment ID | `pub_realmstack_demo_dev` |
| Server credential | `rs_demo.realmstack-local-server-secret` |

They are seeded only when `APP_ENV=local` and `DEMO_MODE=true`. Never reuse them anywhere reachable.

</details>

<details>
<summary>Run from source</summary>

You need Go 1.27 and a PostgreSQL 17 database. The API reads environment variables and does not load `.env` itself:

```sh
cp .env.example .env    # set DATABASE_URL and JWT_SECRET
set -a; . ./.env; set +a
go run ./cmd/api
```

Migrations run on startup. Set `DATABASE_DIRECT_URL` if `DATABASE_URL` goes through PgBouncer.

</details>

To run it for real, follow the [self-hosting guide](https://github.com/zykosince94/realmstack-frontend/blob/main/src/features/docs/content/deployment-self-hosting.md).

## Testing

- **Real database:** integration tests run against PostgreSQL 17, each in its own schema, and cover cross-tenant access, retries and concurrency.
- **Contract:** a test fails if the router and [`api/openapi.yaml`](api/openapi.yaml) disagree in either direction.
- **CI:** formatting, `go vet`, the full suite with the race detector on PostgreSQL and Redis, then an image build.
- **Load:** a [k6 suite](loadtest/README.md) runs three API instances behind PgBouncer against 500,000 seeded players, with latency thresholds that fail the run.

```sh
go test -count=1 ./...                                     # unit tests
docker compose -f docker-compose.test.yml run --rm test    # full suite on PostgreSQL 17
```

## Reference

The full contract is [`api/openapi.yaml`](api/openapi.yaml). Guides for every feature are in the [dashboard documentation](https://github.com/zykosince94/realmstack-frontend/tree/main/src/features/docs/content), which a running dashboard serves at `#/docs`.

<details>
<summary><b>API basics</b>: authentication, routes, responses and idempotency</summary>

| Caller | Credential | Can reach |
|---|---|---|
| Dashboard user | `Authorization: Bearer <token>` | Projects they own |
| Player | `Authorization: Bearer <token>` | Their own state |
| Game server | `X-Server-Credential: <prefix.secret>` | Any player in the credential's environment |
| Public | `environment_id` or `X-Public-Environment` | Public leaderboards |

| Routes | Purpose |
|---|---|
| `/v1/auth`, `/v1/projects/...` | Dashboard: projects, configuration, player management, AI proposals |
| `/v1/players/...` | Player registration and login; a player's own data under `/me` |
| `/v1/server/...` | Trusted grants, credits, XP, stats, claims, saves and batches |
| `/v1/leaderboards/...` | Rankings and score submission |

Responses share one envelope:

```json
{ "data": {}, "meta": { "request_id": "..." } }
```

```json
{ "error": { "code": "INSUFFICIENT_FUNDS", "message": "...", "details": {} }, "meta": { "request_id": "..." } }
```

Validation errors name the exact field, such as `achievements[2].conditions[0].stat_key`. Idempotency keys are separate for players, servers and admins, and expire after 30 days.

</details>

<details>
<summary><b>Configuration rules</b>: what publishing can and cannot change</summary>

- Edits change only the draft. The runtime reads only the published version.
- Removed definitions are deactivated, not deleted, so old ledger rows keep their meaning.
- Players stay on the XP curve version they started with.
- A leaderboard with scores keeps its direction and season, a used stat keeps its kind, and an accepted quest keeps its existing stages in order. Use a new key for a new meaning.
- Rewards paid by a claim never count toward another goal.

</details>

<details>
<summary><b>Security</b></summary>

- Passwords use bcrypt, and unknown emails take the same path to avoid revealing accounts. Refresh tokens are stored as hashes.
- Login and registration are rate limited, projects have quotas, and request bodies are capped at 1 MiB.
- AI provider keys are encrypted with AES-256-GCM and can never be read back. User-supplied provider URLs must be public HTTPS addresses, checked again when connecting, unless the operator allows private ones.
- Outside local mode, the API refuses to start with a placeholder `JWT_SECRET`.
- Logs carry request IDs but never passwords, tokens, provider keys or prompts.
- `POST /v1/auth/register` is open: anyone who can reach the API can create a dashboard account with its own projects. Restrict that route at your proxy if you need to.

</details>

<details>
<summary><b>Operations and scaling</b></summary>

| Concern | How it works |
|---|---|
| Leaderboards | Best scores maintained as scores arrive; optional Redis projection fed by a transactional outbox |
| Ledger growth | Monthly partitions, with goal totals kept alongside |
| Connections | Works with PgBouncer in transaction mode; optional read replica for reads that tolerate lag |
| Quotas | Request, write and batch limits per project, shared between instances |
| Bans | Cached on each instance and synced every `BAN_SYNC_INTERVAL` |

```sh
realmstack-admin migrate
realmstack-admin maintenance             # partitions and expired records
realmstack-admin verify                  # recompute derived data, exit non-zero on a mismatch
realmstack-admin rebuild-leaderboards
realmstack-admin rebuild-projection
realmstack-admin rebuild-goal-totals
```

</details>

<details>
<summary><b>Project layout</b></summary>

```text
cmd/api/                 server startup and graceful shutdown
cmd/realmstack-admin/    operator commands
internal/httpapi/        routes, middleware, integration and contract tests
internal/platform/       transactions, idempotency, tenancy, errors
internal/<domain>/       players, inventory, economy, goals, quests, ai, ...
migrations/              numbered SQL migrations
api/openapi.yaml         the API contract
loadtest/                k6 suite and multi-instance stack
```

Imports point downward only: `httpapi` → `quests` → `achievements` → `goals` → `inventory`, `economy`, `progression`, `stats` → `platform`.

</details>

## Open source

RealmStack is licensed under [Apache 2.0](LICENSE): use it, change it and run it commercially. Issues and pull requests are welcome; start with [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md). Release notes are in the [changelog](CHANGELOG.md).

Built by **Rishabh Pandey** · [zykosince94.github.io](https://zykosince94.github.io)
