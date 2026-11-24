<!-- docs-synced-at: c0ae33bc3764 -->

# Architecture

**When to read:** before adding a module, changing a boundary between modules, or touching how data
flows in and out of the system.

## What this project is

Workshop application ("Company Insights Assistant") demonstrating how to secure an AI feature in a modern TypeScript monorepo. Attendees fix intentional flaws across four linear branches (`step-1` -> `step-2` -> `step-3` -> `step-4` -> `main`), while `main` serves as the green answer key.

Kind: app. Stack: npm workspaces monorepo on Node 24 (`>=24`) and TypeScript 5.9: Express 5 API (`apps/api`), Angular 21 standalone-components UI (`apps/web`), shared Zod 4 runtime contracts (`packages/contracts`), Vitest 5 + Supertest offline tests, ESLint 10 flat config, and Prettier 3.

## Modules

| Module               | Responsibility                                                                                                                                                                                      | Entry points                                                                                          | Doc                                        |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `packages/contracts` | Shared Zod 4 runtime schemas and TypeScript types (`Insight`, `AskRequest`, `SessionUser`, `CompanyReport`, `AssistantSuccess`, `AssistantFailure`)                                                 | `packages/contracts/src/index.ts`                                                                     | [api/contracts.md](api/contracts.md)       |
| `apps/api`           | Express 5 HTTP API: session token auth, tenant/role authorization, rate limiting, timeout handling, prompt building, LLM provider adapters, structured redacted logging, and synthetic data loading | `apps/api/src/server.ts`, `apps/api/src/app.ts`                                                       | [features/api.md](features/api.md)         |
| `apps/web`           | Angular 21 standalone-components UI: demo login, session storage, assistant question form, and safe text-only rendering of structured insights                                                      | `apps/web/src/main.ts`, `apps/web/src/app/app.ts`                                                     | [features/web.md](features/web.md)         |
| `scripts`            | Workshop verification and maintenance tooling: web bundle API-key scanner, per-exercise step checker, branch restacking, and multi-branch clean-checkout verification                               | `scripts/check-step.mjs`, `scripts/check-bundle.mjs`, `scripts/restack.sh`, `scripts/verify-steps.sh` | [features/scripts.md](features/scripts.md) |

## Boundaries

- **Contracts (`@workshop/contracts`)** are the single shared schema boundary between `apps/api` and `apps/web`. Build `@workshop/contracts` first before linting, typechecking, testing, or building the apps.
- **Configuration (`apps/api/src/config.ts`)** is the only file in `apps/api` allowed to read `process.env` (enforced by ESLint). Every other module receives a typed `Config` object.
- **Authentication & authorization (`apps/api/src/auth/`)**: `requireAuth` validates `Authorization: Bearer <token>` and attaches `res.locals.user`. Routes read the caller via `sessionUser(res)` and must call `assertCanRead(user, resource)` before loading tenant data. A request body `tenantId` is only compared against the session tenant.
- **Browser isolation (`apps/web`)**: the web app never holds provider keys, never builds prompts, and never talks directly to LLM providers. All `/api/*` calls proxy to `http://localhost:3000` in dev (`apps/web/proxy.conf.json`). Model output is rendered only with Angular `{{ }}` interpolation (ESLint forbids `[innerHTML]` and `bypassSecurityTrust*`).
- **LLM providers (`apps/api/src/providers/`)**: every adapter implements `LlmProvider.generate({ system, user }, { signal })` and returns raw untrusted text that `apps/api/src/routes/assistant.ts` parses and validates with `InsightSchema` before responding.

## Data flow

1. **Sign-in**: `apps/web` `Login` -> `SessionService.login(email)` -> `POST /api/auth/login` -> `findUserByEmail` (`data/users.json`) -> `signToken` (HMAC-SHA256, 8h TTL) -> `{ token, user }` stored in `localStorage` (`workshop.session`, workshop-only shortcut).
2. **Ask assistant**: `Chat` -> `AssistantService.ask(question)` -> `POST /api/assistant` with `Authorization: Bearer <token>` -> `requireAuth` -> per-user `express-rate-limit` -> `AssistantRequestSchema.safeParse` -> `assertCanRead` (same tenant, non-`viewer` role) -> `getReport(user.tenantId)` (allow-listed `data/acme.json` or `data/globex.json`) -> `buildPrompt(report, question)` -> `provider.generate` under `AbortController` timeout (`assistantTimeoutMs`) -> `JSON.parse` + `InsightSchema.safeParse` -> `{ insight }` (200) or safe fallback/error (`400`/`401`/`403`/`429`/`502`/`504`).
3. **Direct report read**: `POST /api/data/report` follows the same `requireAuth` + `assertCanRead` + `getReport(user.tenantId)` path.
4. **Offline simulated provider**: mounted at `/fake-provider` only when `config.provider === 'mock'` and `config.nodeEnv !== 'production'`.

## External dependencies and integrations

- **LLM providers (`apps/api/src/providers/`)**: default offline `mock` provider (`ok`, `malformed`, `injection-echo`, `slow` scenarios); optional server-side `gemini` (`generativelanguage.googleapis.com`, `x-goog-api-key` header) and `openai` (`api.openai.com`, `Authorization: Bearer` header) adapters via Node `fetch`.
- **Synthetic data (`data/`)**: local JSON files (`acme.json`, `globex.json`, `users.json`) loaded at startup and validated with Zod. No database is used in this repository (see [rls.md](rls.md) for optional database RLS notes).
- **CI (`.github/workflows/ci.yml`)**: GitHub Actions on `main` and `step-*` branches running Node 24, `npm ci`, `npm run validate`, `npm run check:bundle:ci`, and `npm run check:step` on `main`.

## Build and runtime

- Build: `npm run build`
- Output: `packages/contracts/dist`, `apps/api/dist`, and `apps/web/dist` (built in order starting with `@workshop/contracts`)

## Known constraints and debt

- **Linear branch history**: `step-1` -> `step-2` -> `step-3` -> `step-4` -> `main`. Any fix affecting earlier steps must be committed on the earliest affected branch and restacked with `scripts/restack.sh` (see [maintainers.md](maintainers.md)).
- **Workshop-only auth shortcut**: fake email-only login and `localStorage` token storage are intentional for offline simplicity; production notes live in `CHECKLIST.md` and `docs/trust-boundaries.md`.
- **No web unit tests yet**: `apps/web/angular.json` skips test schematics and `apps/web/package.json` has no `test` script; web verification relies on `tsc`, `eslint` (including `angular-eslint` template/a11y/security rules), `ng build`, and `scripts/check-bundle.mjs`.
- **Synthetic data & fake keys only**: never commit real API keys or `.env` files; demo keys use the `wsk_demo_` prefix.

## Related documentation

- [DEVELOPMENT-STANDARDS.md](DEVELOPMENT-STANDARDS.md)
- [TESTING-GUIDE.md](TESTING-GUIDE.md)
- [decisions/](decisions/README.md)
