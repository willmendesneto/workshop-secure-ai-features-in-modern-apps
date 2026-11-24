<!-- docs-synced-at: c0ae33bc3764 -->

# API (`@workshop/api`) (`/api/*, /health, /fake-provider`)

> **Current state:** Express 5 HTTP server (`apps/api/src/server.ts` -> `createApp` in `apps/api/src/app.ts`) serving auth, tenant reports, and the AI assistant endpoint. Runs offline by default with the deterministic mock provider on `127.0.0.1:3000`.

## When to read this doc

- Before editing Express routes, middleware, auth/token logic, authorization, prompt building, LLM providers, config, or logging.
- Before changing `data/*.json` synthetic tenant reports or demo users.

## Route and access

| Route                                                      | Purpose                                                                                        |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `GET /health`                                              | Liveness check returning `{ status: 'ok' }`                                                    |
| `POST /api/auth/login`                                     | Workshop fake login by email (`data/users.json`); returns `{ token, user }`                    |
| `POST /api/data/report`                                    | Returns authenticated tenant `CompanyReport` after `assertCanRead`                             |
| `POST /api/assistant`                                      | Rate-limited, authenticated AI insight endpoint returning `{ insight }` or safe error/fallback |
| `POST /fake-provider/v1beta/models/:model:generateContent` | Offline simulated LLM API mounted only when `PROVIDER=mock` and `NODE_ENV !== 'production'`    |

- Layout / shell: Express 5 application created by `createApp(options?: AppOptions)` with `x-powered-by` disabled, baseline security headers (`nosniff`, `no-referrer`, `DENY`, `Cache-Control: no-store` on `/api`), `express.json({ limit: '100kb' })`, 404 handler, and JSON-only error handler.
- Auth gate: `requireAuth(config.authSecret)` (`apps/api/src/auth/require-auth.ts`) verifies `Authorization: Bearer <token>` via HMAC-SHA256 (`apps/api/src/auth/token.ts`, 8h TTL, `timingSafeEqual`) and sets `res.locals.user`. Missing/invalid/expired tokens return `401 { error: 'unauthorized' }`.
- Roles or plans: `assertCanRead(user, { kind: 'risk-report', tenantId })` (`apps/api/src/auth/authorize.ts`) denies cross-tenant access (`other_tenant`) and `viewer` role (`role`) with `ForbiddenError` -> `403 { error: 'forbidden' }`. Only `analyst` users for their own tenant can read reports or query the assistant.

## Page sections

| Section            | Component                                                                              | Data                                                                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Config loader      | `loadConfig (apps/api/src/config.ts)`                                                  | Sole `process.env` reader; validates env via Zod and enforces strong `AUTH_SECRET` (>=32 chars, non-default) when `NODE_ENV=production`     |
| Auth & token       | `authRouter, requireAuth, signToken, verifyToken`                                      | Validates emails against `data/users.json` (`apps/api/src/data/users.ts`) and verifies signed session tokens                                |
| Authorization      | `assertCanRead, ForbiddenError (apps/api/src/auth/authorize.ts)`                       | Enforces tenant match and role check before loading any tenant report                                                                       |
| Prompt & Assistant | `assistantRouter, buildPrompt (apps/api/src/routes/assistant.ts, assistant/prompt.ts)` | Applies per-user rate limit, validates request, loads report, calls `LlmProvider` under timeout, validates JSON output with `InsightSchema` |
| LLM providers      | `createProvider, createMockProvider, createGeminiProvider, createOpenAiProvider`       | Uniform `LlmProvider` interface; mock scenarios (`ok`, `malformed`, `injection-echo`, `slow`) plus optional Gemini/OpenAI HTTP adapters     |
| Structured logger  | `logger, redact (apps/api/src/logger.ts)`                                              | Writes JSON lines to stdout and recursively redacts sensitive keys                                                                          |

## Data flow

| Data                   | How it is fetched or mutated                                                                                                        | Auth                                                            |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Demo users             | Loaded & validated once at startup from `data/users.json` (`apps/api/src/data/users.ts`)                                            | Public login lookup via `POST /api/auth/login`                  |
| Tenant company reports | Loaded & validated once at startup from allow-listed `data/acme.json` and `data/globex.json` (`apps/api/src/data/reports.ts`)       | Bearer session + `assertCanRead` (`analyst` in matching tenant) |
| Structured insight     | `POST /api/assistant` -> `buildPrompt` -> `provider.generate` (AbortController timeout) -> `JSON.parse` + `InsightSchema.safeParse` | Bearer session + per-user rate limit + `assertCanRead`          |

## Feature flags and experiments

Configured via environment variables parsed in `apps/api/src/config.ts`: `PROVIDER` (`mock` | `gemini` | `openai`), `MOCK_SCENARIO` (`ok` | `malformed` | `injection-echo` | `slow`), `MOCK_SLOW_MS`, `ASSISTANT_TIMEOUT_MS`, `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX`, `HOST`, `PORT`, `NODE_ENV`, `AUTH_SECRET`, `FAKE_PROVIDER_KEY`, `GEMINI_API_KEY`/`GEMINI_MODEL`, `OPENAI_API_KEY`/`OPENAI_MODEL`.

## Analytics

Structured audit log emitted on every `/api/assistant` response finish (`method`, `path` without query string, `userId`, `tenantId`, `status`, `durationMs`). Never logs headers, tokens, keys, questions, reports, or model text.

## Known limits

- JSON request body limit: `100kb`.
- Question length limit: `1..2000` trimmed characters (`MAX_QUESTION_LENGTH`).
- Default per-user rate limit: `10` requests per `60_000 ms` (`429 { error: 'rate_limited' }`).
- Default provider timeout: `10_000 ms` (`504 { error: 'timeout' }`).
- In-memory rate limiter and static allow-listed tenant files (`acme`, `globex`); no persistence layer.

## Testing

| Area                                | Where                                              |
| ----------------------------------- | -------------------------------------------------- |
| Core security & route specs         | `apps/api/test/*.spec.ts`                          |
| After-workshop extra security specs | `apps/api/test/extras/*.extra.spec.ts`             |
| Exercise A–D acceptance checks      | `apps/api/test/steps/exercise-*.check.ts`          |
| Offline test setup & auth helpers   | `apps/api/test/setup.ts, apps/api/test/helpers.ts` |

## Key source files

- `apps/api/src/server.ts`
- `apps/api/src/app.ts`
- `apps/api/src/config.ts`
- `apps/api/src/logger.ts`
- `apps/api/src/auth/token.ts`
- `apps/api/src/auth/require-auth.ts`
- `apps/api/src/auth/authorize.ts`
- `apps/api/src/assistant/prompt.ts`
- `apps/api/src/routes/auth.ts`
- `apps/api/src/routes/data.ts`
- `apps/api/src/routes/assistant.ts`
- `apps/api/src/routes/fake-provider.ts`
- `apps/api/src/providers/index.ts`
- `apps/api/src/providers/mock.ts`
- `apps/api/src/providers/gemini.ts`
- `apps/api/src/providers/openai.ts`
- `apps/api/src/data/reports.ts`
- `apps/api/src/data/users.ts`

## Related documentation

- [ARCHITECTURE](../ARCHITECTURE.md)
- [Trust boundaries](../trust-boundaries.md)
- [Contracts API](../api/contracts.md)
- [RLS notes](../rls.md)
