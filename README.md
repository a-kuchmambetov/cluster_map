_This project has been created as part of the 42 curriculum by akuchmam, vlundaev, mklevero, vmoroka, and piyu._

# Cluster Map

## Description

**Cluster Map** is a web application that shows, in real time, which seats in the
Hive (42 network) campus clusters are free and which are taken. The map follows
each room's physical layout. Every seat is labelled with its row and place number,
and colour plus a text status show whether it is free or taken. Selecting an
occupied seat shows who is sitting there.

The goal is to help students find a free workstation quickly, from a desktop or a
phone, without walking between rooms.

### Key features

- **Interactive cluster map.** Rows, numbered places, and gaps match each room's
  real layout, loaded from a validated JSON configuration file.
- **Live occupancy.** Server-Sent Events push only the seats that changed. The UI
  recovers after database or network failures and keeps the last known map
  visible, marked as stale.
- **Peer details.** Click, tap, or use the keyboard on an occupied seat to see the
  peer's login, display name, and avatar. Hover alone is never required, and
  email addresses are never exposed on the map.
- **Accounts with administrator approval.** Users sign in with GitHub OAuth. An
  administrator must approve new accounts before they can see the map.
- **Admin console.** Administrators list users, approve pending accounts, and
  delete accounts at `/admin/users`.
- **Responsive, themed UI.** A mobile layout, dark mode, and a component library
  based on Untitled UI and React Aria, adapted to the Hive brand.
- **Privacy Policy and Terms of Service.** Public pages at `/privacy` and `/terms`,
  linked from the footer and the auth screens.
- **Occupancy simulator.** An optional demo process that makes synthetic users
  take and free seats, so real-time updates can be shown during evaluation.
- **Documentation site.** A Docusaurus site covering architecture, the API,
  configuration, deployment, and operations.
- **CI/CD.** GitHub Actions runs checks on pull requests to `main` and `staging`, publishes images to
  GHCR, and deploys to staging and production through Coolify. Runtime secrets
  come from Infisical.

## Team Information

| Member                 | Role(s)                                         | Responsibilities                                                                                                                                                                                                                    |
| ---------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Artem Kuchmambetov** | Tech Lead / Architect, Full-stack Developer, PO | Defines the architecture and tech stack. Reviews critical changes. Owns the monorepo setup, CI/CD, deployment, and documentation site. Built the admin, 2FA (since removed) and OAuth UI flows, the legal pages, and the simulator. |
| **Maxim Kleverov**     | Frontend Developer, PM                          | Builds the cluster map UI: rows, seats, popups, colour system, theming, dark mode, and the mobile layout. Integrates the frontend with the API.                                                                                     |
| **Vitalii Lundaev**    | Backend Developer, PO                           | Builds the Express API: cluster endpoints, the SSE polling pool, authentication (Better Auth, GitHub OAuth, TOTP 2FA since removed), and the API unit and integration tests. Wrote the API and DB contracts.                        |
| **Valentine Moroka**   | Backend / Database Developer                    | Sets up PostgreSQL and Drizzle. Designed the initial schema and migrations.                                                                                                                                                         |
| **Ping Yu**            | DevSecOps / PO                                  | Designed the CI/CD architecture. Participated in the build of docker and security layer. Owns the project README.                                                                                                                   |

## Project Management

- **Work organisation.** Work is split by area (API, web, database, docs,
  security), and each area has a long-lived development branch: `dev-api`,
  `dev-web`, `dev-db`, and `dev-docs`. Work is merged into `staging` first,
  then into `main`. Pull requests use
  [Conventional Commits](https://www.conventionalcommits.org/) titles and are
  squash-merged.
- **Code review.** Every pull request to `staging` or `main` must pass CI
  (formatting, lint, type checks, all test suites, and builds) and be approved
  by other team members.
- **Meetings.** Bi-weekly on-site or online meetings plus ad-hoc pairing
  sessions.
- **Tools.**
  - **Trello** for the task board and backlog.
  - **GitHub** for issues, pull requests, and Actions.
  - **Docusaurus** docs site for recording decisions and documenting the project.
- **Communication.** Discord for day-to-day messages.

## Instructions

### Prerequisites

| Tool                    | Version                                                   |
| ----------------------- | --------------------------------------------------------- |
| Node.js                 | 24 (the version used in the Dockerfiles and CI)           |
| pnpm                    | 11.5.2 (pinned in the root `package.json`)                |
| Docker + Docker Compose | Any recent version (runs the database or whole dev stack) |
| OpenSSL                 | Used to generate the auth secret                          |
| GitHub OAuth App        | Optional; only needed to test GitHub sign-in              |

### 1. Install and configure

```bash
pnpm install
cp .env.example .env
openssl rand -base64 32   # paste the output into BETTER_AUTH_SECRET
```

Minimum `.env` for local development:

```dotenv
API_PORT=5001
WEB_ORIGIN=http://localhost:5173
VITE_API_URL=http://localhost:5001
PG_USER=app
PG_DB=app
PG_PASSWORD=app
PG_HOST=localhost
PG_PORT=5432
BETTER_AUTH_SECRET=<at-least-32-characters>
BETTER_AUTH_URL=http://localhost:5001
GITHUB_CLIENT_ID=<your-client-id-or-any-non-empty-dummy>
GITHUB_CLIENT_SECRET=<your-client-secret-or-any-non-empty-dummy>
```

`GITHUB_*` values are required for the API to start. Any non-empty value works
locally. For real GitHub sign-in, set the OAuth App callback to
`http://localhost:5001/api/auth/callback/github`. Never commit `.env`. See
[Environment Variables](apps/docs/docs/reference/environment-variables.mdx) for
the full list.

### Run everything with Docker (alternative to host pnpm)

```bash
docker compose -f docker-compose.dev.yml up --build
```

This starts PostgreSQL, the migration/admin worker, API, Vite web app, and
Docusaurus without Infisical. Only Docker Compose is required; `.env` is optional.
Compose supplies development auth settings and dummy GitHub credentials when
values are missing or empty. Real GitHub sign-in requires your OAuth credentials.
The worker must finish successfully before the API starts.

Open the web app at http://localhost:5173, API at http://localhost:5001, and docs
at http://localhost:3000. Application source is mounted for automatic reloads.
Re-run with `--build` after changing dependencies, shared packages, or unmounted
configuration. Compose reads `.env` for overrides; restart with `up -d` after
changing it. Inside containers the database address is always `db:5432`.

To add demo accounts and occupancy, run in another terminal:

```bash
docker compose -f docker-compose.dev.yml exec api pnpm db:seed
# Optional, after seeding:
docker compose -f docker-compose.dev.yml --profile simulator up -d simulator
```

Demo accounts have no password and cannot sign in, so the map can only be viewed
with GitHub sign-in. To make yourself an administrator, sign in with GitHub once,
set `ADMIN_EMAIL` in `.env` to that account's email, and restart the worker.

Stop with `docker compose -f docker-compose.dev.yml --profile simulator down`;
database data is preserved. The equivalent shortcuts are `pnpm dev:docker` and
`pnpm dev:docker:down`. For host-based development, continue below.

### 2. Prepare the database

```bash
pnpm db:up                         # start PostgreSQL (docker-compose.dev.yml)
pnpm --filter @repo/api... build   # build the API and shared packages
pnpm db:migrate                    # apply Drizzle migrations
pnpm db:seed                       # optional demo data (refuses NODE_ENV=production)
```

The demo seed fills cluster 1 partly, leaves cluster 2 empty, and fills cluster 3
completely. It creates these accounts, none of which can sign in:

| Email                          | State                               |
| ------------------------------ | ----------------------------------- |
| `demo-admin@example.test`      | Approved administrator (no sign-in) |
| `demo-member-<n>@example.test` | Approved members (no sign-in)       |
| `demo-pending@example.test`    | Pending approval; awaiting approval |

To promote an existing account without demo data, set `ADMIN_EMAIL` in `.env` to
an account that has already signed in with GitHub and run `pnpm worker:dev`.

### 3. Run

```bash
pnpm dev          # web + API; also runs the migration worker once
pnpm start:docs   # documentation site (separate)
```

| Service | URL                                                        |
| ------- | ---------------------------------------------------------- |
| Web     | http://localhost:5173                                      |
| API     | http://localhost:5001 (`/api/health`, `/api/health/ready`) |
| Docs    | http://localhost:3000                                      |

### 4. Optional: live occupancy simulator

After seeding, set `SIMULATOR_ENABLED=true` in `.env` and run
`pnpm simulator:start`. Synthetic `sim-member-*` users then take and free seats,
and the map updates live. It will not start when `NODE_ENV=production`.

### 5. Checks and tests

```bash
pnpm typecheck && pnpm lint && pnpm fmt:check
pnpm --filter @repo/api test
pnpm --filter @repo/api test:integration
pnpm --filter @repo/web test
pnpm --filter @repo/worker test
pnpm simulator:test
node --test scripts/deploy/*.test.mjs
```

### Deployment

Each app (`api`, `web`, `docs`, `worker`, `simulator`) has its own Dockerfile at
`deploy/<app>/Dockerfile`. Build each one with the repository root as the build
context, for example `docker build -f deploy/api/Dockerfile .`.
Pushes to `staging` and `main` build the changed images, publish them to GHCR,
and trigger a Coolify webhook. API, worker, and simulator containers load their
secrets from Infisical at startup. See
[Deployment](apps/docs/docs/operations/deployment.mdx) for details.

## Technical Stack

| Layer         | Technologies                                                                                                |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| Frontend      | React, Vite, TypeScript, Tailwind CSS, Untitled UI components on React Aria (adapted to the Hive brand)     |
| Backend       | Node.js, Express (REST + Server-Sent Events), TypeScript, Better Auth (sessions, GitHub OAuth), Zod         |
| Database      | PostgreSQL 17 with Drizzle ORM and Drizzle migrations                                                       |
| Testing       | Vitest, Supertest, happy-dom, Node test runner                                                              |
| Tooling       | pnpm workspaces (monorepo), Oxlint, Oxfmt                                                                   |
| DevOps        | Docker, GitHub Actions (hosted + self-hosted runners), GHCR, Coolify, Infisical, Nginx, Hetzner, Cloudflare |
| Documentation | Docusaurus (https://docs.map-hive.pp.ua/)                                                                   |

### Justification of major choices

- **React + Vite.** A mature ecosystem, fast development builds, and good
  accessibility primitives through React Aria.
- **Express.** A minimal, familiar framework. It makes it easy to hold long-lived
  SSE connections and to write custom middleware for auth, validation, logging,
  and errors.
- **Server-Sent Events rather than WebSockets.** Occupancy data only flows from
  server to client. SSE runs over plain HTTP, sends cookies automatically, and
  works through proxies with less setup.
- **PostgreSQL.** The data is relational (cluster → row → position → holder), and
  database constraints enforce seat consistency: a seat is either free with no
  holder, or occupied with both a holder and a taken time.
- **Drizzle ORM.** Type-safe schemas shared across the monorepo, SQL-like
  queries, and generated migrations.
- **Better Auth.** Secure sessions and OAuth, without writing cryptography
  ourselves.
- **pnpm monorepo.** API and web share DTOs through `@repo/types` (auth, admin,
  and cluster-map types). API, worker, and simulator use `@repo/db`; API
  application errors use `@repo/errors`.

## Database Schema

```mermaid
erDiagram
    user ||--o{ session : has
    user ||--o{ account : "has (credential / github)"
    user ||--o| two_factor : has
    user ||--o| user_hive_info : "is (1:1)"
    cluster ||--o{ row : contains
    row ||--o{ position : contains
    user_hive_info ||--o{ position : "holds (restrict)"

    user {
        text id PK
        text name
        text email UK
        boolean email_verified
        text image
        text role "user | admin"
        boolean approved
        boolean two_factor_enabled
        timestamp created_at
    }
    session {
        text id PK
        text token UK
        timestamp expires_at
        text ip_address
        text user_agent
        text user_id FK
    }
    account {
        text id PK
        text account_id
        text provider_id
        text password "unused"
        text user_id FK
    }
    verification {
        text id PK
        text identifier
        text value
        timestamp expires_at
    }
    two_factor {
        text id PK
        text secret
        text backup_codes
        text user_id FK
    }
    user_hive_info {
        text id PK "FK -> user.id"
        varchar login UK
        varchar cohort
    }
    cluster {
        serial id PK
        varchar name UK "matches layout config id"
    }
    row {
        serial id PK
        integer cluster_id FK
        integer number "unique per cluster"
    }
    position {
        serial id PK
        integer row_id FK
        integer seat_number "unique per row"
        boolean occupied
        text holder_id FK
        timestamp taken_at
    }
```

- **Auth tables** (`user`, `session`, `account`, `verification`) are managed by
  Better Auth. `account.password`, `two_factor`, and `user.two_factor_enabled` are
  no longer written; they remain until a migration removes them. Migration 0004
  drops the obsolete `user.approval_token` column; approval is now by user ID.
- **Hive tables** (`cluster`, `row`, `position`, `user_hive_info`) store occupancy.
  A check constraint keeps `occupied`, `holder_id`, and `taken_at` consistent.
- **Deleting a user** cascades to their sessions, accounts, and Hive identity. It is blocked while that identity still holds a seat.
- **The physical layout** (seat order, gaps, stagger) lives in
  `apps/api/src/config/clusters.json`, not in the database. The frontend combines
  the layout with occupancy by `(row, place)`.

## Features List

| Feature                             | Description                                                                                    | Member(s)                  |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------- |
| Cluster map UI                      | Cluster picker, staggered rows, seats and gaps, free-seat count, peer popup, and mobile layout | Maxim, Artem               |
| Theme and design system             | Colour palette, typography, dark mode, and Untitled UI-based components                        | Maxim, Artem               |
| Layout configuration and validation | JSON layout with Zod validation; endpoint that detects config/DB mismatches                    | Vitalii, Artem             |
| Cluster REST API                    | Cluster list, layout, occupancy, and config-validation endpoints                               | Vitalii, Artem             |
| Real-time updates (SSE)             | Shared poller per cluster, change-only events, keepalive, session recheck, client recovery     | Vitalii, Artem             |
| Admin approval and logout           | Approval by user ID, current-role checks, logout, approval rate limiting                       | Vitalii, Artem             |
| GitHub OAuth                        | Sign-in via GitHub (new accounts still need approval)                                          | Vitalii (API), Artem (web) |
| Admin user management               | List, approve, and delete users                                                                | Artem                      |
| Database schema and migrations      | PostgreSQL + Drizzle schemas and migrations                                                    | Valentine, Artem           |
| Migration worker                    | One-shot migrations plus optional promotion of an existing account to admin                    | Artem                      |
| Demo seed and occupancy simulator   | Static demo data and a live simulator for seat changes                                         | Artem                      |
| Privacy Policy and Terms of Service | Public legal pages linked from the footer                                                      | Artem                      |
| Health and readiness checks         | `/api/health` and `/api/health/ready`                                                          | Artem, Vitalii             |
| CI/CD and deployment                | PR checks, change-based image builds, GHCR, Coolify, Infisical                                 | Artem, Ping                |
| WAF                                 | Cloudflare Cloud-based WAF with OWASP Core Ruleset                                             | Artem, Ping                |
| Documentation site                  | Docusaurus: architecture, API reference, operations                                            | Artem, Vitalii, Ping       |
| Project README                      | Evaluation README: requirements coverage, team, modules, schema, instructions                  | Ping                       |

## Modules

Target modules and points (from
[Transcendence requirements](apps/docs/docs/overview/transcendence-requirements.mdx)):

| #   | Module (subject requirement)                                                                                        | Type  | Points | Member(s)                 | Details (our implementation)                                                                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------- | ----- | -----: | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Web: Use a framework for both the frontend and backend                                                              | Major |      2 | All                       | React + Vite frontend (`apps/web`); Express backend (`apps/api`)                                                                                                                  |
| 2   | Web: Implement real-time features using WebSockets or similar technology                                            | Major |      2 | Vitalii, Artem, Maxim     | Server-Sent Events: one shared poller per cluster pushes seat changes only; keepalive and session recheck; client recovers from disconnects via snapshot                          |
| 3   | Cybersecurity: Implement WAF/ModSecurity (hardened) + HashiCorp Vault for secrets                                   | Major |      2 | Artem, Ping               | Cloudflare cloud WAF with OWASP Core Ruleset in place of ModSecurity; Infisical in place of Vault (encrypted secrets per service and environment, injected when containers start) |
| 4   | Modules of choice: Major custom module                                                                              | Major |      2 | Artem, Ping               | Automated CI/CD: PR checks, change-based image builds, publishing to GHCR, Coolify deploys for staging and production, runtime secrets from Infisical                             |
| 5   | Web: Use an ORM for the database                                                                                    | Minor |      1 | Valentine, Vitalii, Artem | Drizzle ORM with PostgreSQL 17; shared schemas in `@repo/db`, migrations applied by a one-shot worker                                                                             |
| 6   | User Management: Implement remote authentication with OAuth 2.0                                                     | Minor |      1 | Vitalii, Artem            | GitHub OAuth through Better Auth; new GitHub accounts still need admin approval                                                                                                   |
| 7   | User Management: Implement a complete 2FA system for the users                                                      | Minor |      1 | Vitalii, Artem            | Not implemented. Removed with email/password sign-in.                                                                                                                             |
| 8   | Web: Custom-made design system with reusable components, colour palette, typography, and icons (min. 10 components) | Minor |      1 | Maxim, Artem              | Untitled UI components on React Aria, adapted to the Hive brand; theme tokens, typography, dark mode. Untitled Ui + custom components. Count ≥ 10 components.                     |
| 9   | Accessibility: Support for additional browsers (at least 2)                                                         | Minor |      1 | Maxim                     | Chrome, Firefox, Edge.                                                                                                                                                            |
| 10  | Modules of choice: Minor custom module                                                                              | Minor |      1 | Artem, Vitalii            | Docusaurus documentation platform (architecture, API reference, operations), with its own Docker image and domain                                                                 |
|     | **Total**                                                                                                           |       | **14** |                           |                                                                                                                                                                                   |

### How each module is implemented and why it was chosen

1. **Frameworks (React + Express).** React/Vite SPA in `apps/web`, Express API in
   `apps/api`, with shared TypeScript packages. Chosen for team familiarity and
   ecosystem support.
2. **Real-time (SSE).** `GET /api/clusters/:n/events` streams `occupancy-delta`
   events (`occupied[]` / `freed[]`) from one shared poller per cluster in each API
   process. Every connection starts with a full `occupancy-snapshot`, and the
   poller runs every 30 s. Keepalive comments and a session recheck happen every
   20 s. On a disconnect the client closes the stream and reconnects; the new
   connection's snapshot repairs anything missed. Seat occupancy is the core
   value of the product, so it has to stay current without reloading the page.
3. **WAF + secrets management.**
   - **WAF:** Traffic passes through Cloudflare's cloud-based WAF, with the OWASP
     Core Ruleset enabled, before it reaches the Coolify reverse proxy. The API
     trusts only the configured proxy hops (`TRUST_PROXY_HOPS`), so rate limiting
     applies per real client IP.
   - **Secrets:** We use **Infisical** instead of HashiCorp Vault. The API,
     worker, and simulator containers authenticate to Infisical with Universal
     Auth when they start. The entrypoint then injects secrets such as database
     credentials, the auth secret, and OAuth keys into the process environment.
     Secrets are stored encrypted in Infisical and scoped per service (`/api`,
     `/worker`, `/simulator`) and per environment (staging, production). They are
     never baked into images or committed to Git.
   - **Why:** Both are managed services that fit our Coolify and Cloudflare
     deployment. Self-hosting ModSecurity and Vault would add operational work.
     An earlier self-hosted ModSecurity prototype (`dev-security` branch) was
     explored and not adopted.
4. **Module of choice (Major): Automated deployment pipeline.**
   - **Why:** Five deployable apps share one monorepo. Rebuilding and deploying by
     hand was slow and error-prone.
   - **Technical challenges:** Detecting which apps changed since the last
     successful deploy (`scripts/deploy/changed-apps.mjs`, which has its own
     tests). Building images only for those apps on self-hosted runners. Tagging
     images per environment. Triggering Coolify webhooks. Injecting secrets from
     Infisical at runtime instead of baking them into images.
   - **Value:** Pushes to `staging` or `main` build and deploy the changed apps
     automatically, and pull requests to those branches run the full test suite
     against a disposable PostgreSQL.
   - **Why Major:** It covers CI, image publishing, change detection,
     multi-environment deployment, and secret management.
   - Deployment workflows build selected images and call Coolify after
     successful image publication. They do not wait for CI; configure required
     checks through repository protection. Health-based acceptance of a
     deployment is configured in Coolify, outside this repository.
5. **ORM.** Drizzle schemas in `packages/db/src/schema`, with generated
   migrations applied by the one-shot worker.
6. **OAuth 2.0.** GitHub provider through Better Auth
   (`/api/auth/sign-in/github`, `/api/auth/callback/github`). New GitHub accounts
   still need administrator approval.
7. **2FA.** Removed. The TOTP flows depended on email/password sign-in, which
   has been removed, so this module is not currently implemented.
8. **Design system.** Untitled UI components adapted to the Hive brand, built on
   React Aria, with theme tokens and typography in `apps/web/src/styles`.
9. **Additional browsers.** Tested in Chrome, Firefox, Edge.
10. **Module of choice (Minor): Documentation platform.**
    - **Why:** The project spans five apps and outside infrastructure. A shared,
      versioned knowledge base keeps the team aligned.
    - **Technical challenges:** A Docusaurus site with light/dark diagrams, a
      separate build, and its own Docker image and domain.
    - **Value:** Onboarding, API reference, and operations runbooks live in one
      place.
    - **Why Minor:** It adds real value but is less complex technically than a
      major module.

## Individual Contributions

### Artem Kuchmambetov — Tech Lead / Architect

- Set up the monorepo architecture, tooling, and shared packages.
- Built the frontend auth flows (GitHub sign-in) and the admin user-management
  page.
- Contributed to the API (health and readiness checks, proxy trust) and to the
  database schema and migrations.
- Built the migration worker, the demo seed, and the live occupancy simulator.
- Built the CI/CD workflows, change-based image selection, Coolify and Infisical
  integration, and the Docusaurus documentation site.
- Wrote the Privacy Policy and Terms of Service pages.

### Maxim Kleverov — Frontend Developer

- Built the cluster map UI: rows, seat components, popup logic, and the frontend
  integration with the API.
- Designed the colour system, theming, dark mode, and the mobile layout.
- Contributed shared cluster-map types in `@repo/types`.

### Vitalii Lundaev — Backend Developer

- Built the Express API: cluster endpoints, Zod validation, the error envelope,
  and the SSE polling pool.
- Implemented authentication: Better Auth sessions, GitHub OAuth, and the related
  environment validation.
- Wrote the API unit and integration tests (Vitest + Supertest).
- Wrote the original API and DB contracts, and parts of the docs.

### Valentine Moroka — Backend / Database Developer

- Designed the DB schema.
- Set up PostgreSQL and Drizzle, and wrote the initial schema and migration.

### Ping Yu — DevSecOps / Documentation

- Wrote the original CI/CD implementation plan and implemented the docker
  configuration files.
- ModSecurity prototyping and testing with local stack and ci job (not adopted).
- Wrote the README. Mapped the subject's README and module requirements onto the
  implemented project.

## Known Limitations

- Email/password sign-in and two-factor authentication have been removed. Local
  demo accounts cannot sign in.
- There is no general profile page, and no Hive/42 OAuth yet.
- Data is marked stale only after a failure, not after a set age.

## Resources

### References

- [React](https://react.dev/) · [Vite](https://vite.dev/) · [Tailwind CSS](https://tailwindcss.com/) · [React Aria](https://react-spectrum.adobe.com/react-aria/) · [Untitled UI](https://www.untitledui.com/)
- [Express](https://expressjs.com/) · [Express behind proxies](https://expressjs.com/en/guide/behind-proxies/)
- [Better Auth](https://www.better-auth.com/docs) (sessions, GitHub OAuth, two-factor plugin)
- [Drizzle ORM](https://orm.drizzle.team/) · [PostgreSQL](https://www.postgresql.org/docs/)
- [Zod](https://zod.dev/)
- [MDN: Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [RFC 6238: TOTP](https://datatracker.ietf.org/doc/html/rfc6238) · [OAuth 2.0 (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749)
- [OWASP ModSecurity Core Rule Set](https://coreruleset.org/)
- [Docusaurus](https://docusaurus.io/) · [GitHub Actions](https://docs.github.com/actions) · [Coolify](https://coolify.io/docs) · [Infisical](https://infisical.com/docs)
- [Conventional Commits](https://www.conventionalcommits.org/)
- Project documentation: [`apps/docs/docs/`](apps/docs/docs/) (published at https://docs.map-hive.pp.ua/)

### Use of AI

AI assistants (Claude Code, Codex, Opencode) were used for:

- **Documentation:** drafting and proofreading Docusaurus pages and this README.
- **Code review and debugging:** explaining errors, checking edge cases in the SSE
  recovery and auth flows, and suggesting test cases.
- **Boilerplate and repetitive work:** test scaffolding, configuration files
  (Dockerfiles, GitHub Actions YAML), and seed/fixture data.
- **Research:** comparing SSE and WebSockets, and reading library documentation
  (Better Auth, Drizzle, ModSecurity).

All AI-generated content was reviewed, tested, and adapted by the team member
responsible for that area. Every member can explain the code they submitted.
