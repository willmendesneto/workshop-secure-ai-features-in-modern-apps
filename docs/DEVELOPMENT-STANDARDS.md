<!-- docs-synced-at: c0ae33bc3764 -->

# Development standards

**When to read:** before writing or reviewing code in this repository. These are the conventions the
code already follows; keep new code consistent with them.

## Toolchain

| Concern         | Tool                                                                 | Command                |
| --------------- | -------------------------------------------------------------------- | ---------------------- |
| Language        | TypeScript 5.9 (strict mode, ESM)                                    |                        |
| Formatting      | Prettier 3                                                           | `npm run format:check` |
| Linting         | ESLint 10 (flat config + typescript-eslint + angular-eslint)         | `npm run lint`         |
| Types           | tsc (strict + exactOptionalPropertyTypes + noUncheckedIndexedAccess) | `npm run typecheck`    |
| Package manager | npm                                                                  | `npm ci`               |
| Node            | 24                                                                   | from .nvmrc            |

## File and naming conventions

- **Files**: `kebab-case` for TypeScript, scripts, and route modules (`require-auth.ts`, `fake-provider.ts`, `check-bundle.mjs`); Angular components use `feature/name.{ts,html,css}` with `app-` element selectors (`app-root`, `app-login`, `app-chat`); tests use `*.spec.ts`, `*.extra.spec.ts`, and `*.check.ts`.
- **Imports**: ESM with explicit `.js` extensions on relative TypeScript imports in `apps/api` and `packages/contracts` (`./config.js`); shared types and schemas come from `@workshop/contracts`.
- **Security ESLint guardrails (`eslint.config.mjs`)**: no `any`, no `eval`/`new Function`/implied eval, no `console` or `child_process` in `apps/api`, no `process.env` outside `apps/api/src/config.ts`, no `[innerHTML]` or `bypassSecurityTrust*` in `apps/web`.
- **Angular (`apps/web`)**: standalone components with `ChangeDetectionStrategy.OnPush`, `signal()`/`computed()` for state, `inject()` for DI, and `@if`/`@for` control flow.

<!-- pack:base-js -->

### Quality gates

Run these before handing off, in this order. All must pass.

1. `npm run format:check` (Format check)
2. `npm run lint` (Lint)
3. `npm run typecheck` (Type check)
4. `npm run test` (Unit tests)
5. `npm run build` (Build)
6. `npm run check:bundle:ci` (Bundle key scan)
7. `npm run check:step` (Workshop step checks)

### Conventions

- Code style, TypeScript and script rules live in `.agents/rules/` (synced to `.claude/rules/` and `.cursor/rules/` via `npm run agents:sync`) and are summarised here. The formatter is the source of truth for layout; do not argue with it in review.
- Commits: imperative subject under 72 characters, body explains why. One logical change per commit.

<!-- /pack:base-js -->

## Error handling and logging

- **API error responses (`apps/api/src/app.ts`, `apps/api/src/routes/`)**: JSON only; never return stack traces or internal error messages. `ForbiddenError` maps to `403 { error: 'forbidden' }`; invalid payloads return `400` with issue paths only (never echoing user input); provider timeouts return `504 { error: 'timeout' }`; provider or schema validation failures return `502` with a safe fallback (`AssistantFailureSchema`).
- **Structured logging (`apps/api/src/logger.ts`)**: `apps/api` must use `logger.info` / `logger.error` (never `console.*`). Logs emit one JSON line to `stdout` and redact keys matching `/authorization|cookie|token|api[-_]?key|^key$|secret|password/i`. Never log headers, tokens, API keys, user questions, company reports, or raw model output.
- **Web error mapping (`apps/web/src/app/assistant/assistant.service.ts`)**: maps HTTP status codes (`400`, `401`, `403`, `429`, `502`, `504`) to fixed user messages (auto-logging out on `401`) and reads `fallback.message` from validated `502` bodies.

## Dependencies

- Add a dependency only when the standard library or an existing dependency cannot do the job.
- Pin or range versions the same way the rest of `package.json` does.

## Git and commits

- Branch from `main`, pattern `feat/<slug> (workshop step fixes start on earliest step-1..step-4 and restack onto main)`.
- Commit messages: imperative subject under 72 chars; one logical change per commit.

## Related documentation

- [TESTING-GUIDE.md](TESTING-GUIDE.md)
- [CODE-REVIEW-STANDARDS.md](CODE-REVIEW-STANDARDS.md)
