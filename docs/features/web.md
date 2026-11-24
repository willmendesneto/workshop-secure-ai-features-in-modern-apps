<!-- docs-synced-at: c0ae33bc3764 -->

# Web UI (`@workshop/web`) (`/ (http://127.0.0.1:4200)`)

> **Current state:** Angular 21 standalone-components SPA (`apps/web/src/app/`) with signal-based state and `OnPush` change detection. Proxies `/api` calls to `http://localhost:3000` during development and renders validated insights strictly as escaped text.

## When to read this doc

- Before editing Angular components, templates, styles, services, `angular.json`, or `proxy.conf.json`.
- Before changing how sessions, API errors, or assistant output are rendered in the browser.

## Route and access

| Route | Purpose                                                                                |
| ----- | -------------------------------------------------------------------------------------- |
| `/`   | Single-page view switching between `app-login` (signed out) and `app-chat` (signed in) |

- Layout / shell: Root shell `App` (`apps/web/src/app/app.ts` / `app.html`) with header showing the active user email, role, tenant, and logout button, and `<main>` rendering `<app-login />` or `<app-chat />` based on `SessionService.session()`.
- Auth gate: Client-side view switch on `SessionService.session()` backed by `localStorage` key `workshop.session`. Server endpoints enforce real authorization via `Authorization: Bearer <token>`; a `401` response in `AssistantService` automatically calls `sessions.logout()`.
- Roles or plans: Demo login buttons in `Login` (`apps/web/src/app/login/login.ts`): `alice@acme` (analyst), `bob@globex` (analyst), and `carol@acme` (viewer — API returns `403` on assistant requests).

## Page sections

| Section        | Component           | Data                                                                                                         |
| -------------- | ------------------- | ------------------------------------------------------------------------------------------------------------ |
| Root shell     | `App (app-root)`    | `SessionService.session()`                                                                                   |
| Demo login     | `Login (app-login)` | Static `DemoUser[]` list; calls `SessionService.login(email)`                                                |
| Assistant chat | `Chat (app-chat)`   | Local signals (`question`, `tooLong`, `loading`, `error`, `insight`); calls `AssistantService.ask(question)` |

## Data flow

| Data                             | How it is fetched or mutated                                                                            | Auth                                              |
| -------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| User session (`{ token, user }`) | `POST /api/auth/login` via `SessionService.login(email)` using Angular `HttpClient` (`withFetch()`)     | Unauthenticated email lookup (workshop demo only) |
| Structured insight (`Insight`)   | `POST /api/assistant` with `{ question }` via `AssistantService.ask(question)` (never sends `tenantId`) | `Authorization: Bearer <session.token>`           |

## Feature flags and experiments

None. Dev proxy target (`http://localhost:3000`) is configured in `apps/web/proxy.conf.json`; dev server binds to `127.0.0.1:4200` (`apps/web/angular.json`).

## Analytics

None.

## Known limits

- `localStorage` session storage is a workshop-only shortcut (any XSS can read it); production apps should use `HttpOnly`, `Secure`, `SameSite` cookies or OIDC.
- Client-side `tooLong` check (`MAX_QUESTION_LENGTH = 2000`) is a UX hint only; the API enforces the real limit.
- Production bundle budgets in `apps/web/angular.json`: initial `750kB` warn / `1MB` error; component styles `4kB` warn / `8kB` error.
- ESLint (`eslint.config.mjs`) forbids `[innerHTML]` in templates and `bypassSecurityTrust*` in TypeScript; `scripts/check-bundle.mjs` forbids API-key patterns in `apps/web/dist`.

## Testing

| Area                                       | Where                                                      |
| ------------------------------------------ | ---------------------------------------------------------- |
| Template, accessibility & security linting | `eslint.config.mjs (apps/web/**/*.ts, apps/web/**/*.html)` |
| Type checking & production build           | `apps/web/tsconfig.app.json, apps/web/angular.json`        |
| Built bundle API-key scan                  | `scripts/check-bundle.mjs`                                 |

## Key source files

- `apps/web/src/main.ts`
- `apps/web/src/app/app.config.ts`
- `apps/web/src/app/app.ts`
- `apps/web/src/app/app.html`
- `apps/web/src/app/session/session.service.ts`
- `apps/web/src/app/assistant/assistant.service.ts`
- `apps/web/src/app/login/login.ts`
- `apps/web/src/app/login/login.html`
- `apps/web/src/app/chat/chat.ts`
- `apps/web/src/app/chat/chat.html`
- `apps/web/angular.json`
- `apps/web/proxy.conf.json`

## Related documentation

- [ARCHITECTURE](../ARCHITECTURE.md)
- [API feature doc](api.md)
- [Contracts API](../api/contracts.md)
- [Trust boundaries](../trust-boundaries.md)
