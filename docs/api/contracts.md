<!-- docs-synced-at: c0ae33bc3764 -->

# @workshop/contracts

> **Current state:** Single-entrypoint workspace library (`packages/contracts/src/index.ts`) providing all shared Zod 4 runtime schemas and inferred TypeScript types consumed by `apps/api` and `apps/web`. Built with `tsc -p tsconfig.build.json` into `packages/contracts/dist`.

## When to read this doc

- Before adding or changing any API request/response body shape, session user field, or company report field.
- Before changing `MAX_QUESTION_LENGTH` or `InsightSchema` validation rules.
- Before importing a new shared type in `apps/api` or `apps/web`.

## Public API

| Export                                      | Kind          | Signature                                                                                                   | Notes                                                                               |
| ------------------------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `RiskLevelSchema / RiskLevel`               | schema / type | `z.enum(['low', 'medium', 'high'])`                                                                         | Allowed risk levels on generated insights                                           |
| `InsightSchema / Insight`                   | schema / type | `{ summary: string (1..2000), riskLevel: RiskLevel, recommendations: string[] (1..5 items, 1..500 chars) }` | Structured assistant output contract validated server-side                          |
| `MAX_QUESTION_LENGTH`                       | const         | `2000`                                                                                                      | Maximum trimmed character length accepted by `AskRequestSchema` and shown in `Chat` |
| `AskRequestSchema / AskRequest`             | schema / type | `{ question: string.trim().min(1).max(2000) }`                                                              | Base body schema for `POST /api/assistant`                                          |
| `RoleSchema / Role`                         | schema / type | `z.enum(['analyst', 'viewer'])`                                                                             | User authorization roles (`viewer` is denied risk reports)                          |
| `UserSchema / SessionUser`                  | schema / type | `{ userId, email, tenantId, role }`                                                                         | Stored in `data/users.json` and embedded in signed session tokens                   |
| `LoginRequestSchema / LoginRequest`         | schema / type | `{ email: string.min(1) }`                                                                                  | Body for `POST /api/auth/login`                                                     |
| `SeveritySchema / Severity`                 | schema / type | `z.enum(['low', 'medium', 'high'])`                                                                         | Risk severity enum on quarterly risk items                                          |
| `RiskSchema / Risk`                         | schema / type | `{ id, title, severity, detail }`                                                                           | Single risk entry inside a quarterly report                                         |
| `QuarterSchema / Quarter`                   | schema / type | `{ quarter: /^\d{4}-Q[1-4]$/, revenue >= 0, grossMargin, churn >= 0, risks: Risk[] }`                       | One quarter of synthetic company data                                               |
| `CompanyReportSchema / CompanyReport`       | schema / type | `{ tenantId, company, quarters: Quarter[] }`                                                                | Full tenant report validated at API startup from `data/<tenantId>.json`             |
| `AssistantSuccessSchema / AssistantSuccess` | schema / type | `{ insight: Insight }`                                                                                      | 200 response contract for `POST /api/assistant`                                     |
| `AssistantFailureSchema / AssistantFailure` | schema / type | `{ error: string, fallback?: { message: string } }`                                                         | Error and safe fallback contract for `POST /api/assistant`                          |

## Options and defaults

No runtime options or environment variables. `MAX_QUESTION_LENGTH` is fixed at `2000`. All exports live in the single package entrypoint `@workshop/contracts` (`exports['.']` -> `./dist/index.js` and `./dist/index.d.ts`).

## Behaviour and edge cases

- `AskRequestSchema` trims whitespace before enforcing `min(1)` and `max(2000)`, so whitespace-only questions fail validation.
- `InsightSchema` enforces non-empty `summary` (max 2000 chars), enum `riskLevel`, and 1 to 5 non-empty `recommendations` (max 500 chars each).
- `QuarterSchema` validates `YYYY-Q[1-4]` quarter strings and non-negative `revenue` and `churn`.
- `AssistantFailureSchema` allows an optional `fallback.message` used by `apps/api` on `502 invalid_model_output` and parsed by `apps/web` `AssistantService`.

## Bundle and compatibility

- Formats: ESM (`"type": "module"`) with TypeScript declarations in `packages/contracts/dist/`
- Peer dependencies: None (direct runtime dependency: `zod` `^4.6.7`, pinned via root `overrides`)
- Size budget: None (private workspace package, bundled into `apps/web` under the Angular 750 kB / 1 MB initial budget)

## Testing

| Area                     | Where                                     |
| ------------------------ | ----------------------------------------- |
| InsightSchema validation | `packages/contracts/test/insight.spec.ts` |

## Key source files

- `packages/contracts/src/index.ts`
- `packages/contracts/package.json`
- `packages/contracts/tsconfig.build.json`
- `packages/contracts/test/insight.spec.ts`

## Related documentation

- [ARCHITECTURE](../ARCHITECTURE.md)
- [API feature doc](../features/api.md)
- [Web feature doc](../features/web.md)
