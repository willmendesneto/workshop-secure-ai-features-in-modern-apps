<!-- docs-synced-at: c0ae33bc3764 -->

# Testing guide

**When to read:** before adding or changing tests, or when a gate fails and you need to know what it checks.

## Runners and commands

| Level                      | Runner                    | Command                           | Where tests live                          |
| -------------------------- | ------------------------- | --------------------------------- | ----------------------------------------- |
| Contract unit tests        | Vitest 5                  | `npm test -w @workshop/contracts` | `packages/contracts/test/**/*.spec.ts`    |
| API unit & HTTP tests      | Vitest 5 + Supertest      | `npm test -w @workshop/api`       | `apps/api/test/**/*.spec.ts`              |
| After-workshop extra tests | Vitest 5 + Supertest      | `npm test -w @workshop/api`       | `apps/api/test/extras/**/*.extra.spec.ts` |
| Exercise acceptance checks | Vitest 5 + check-step.mjs | `npm run check:step`              | `apps/api/test/steps/*.check.ts`          |
| Web bundle secret scan     | Node script               | `npm run check:bundle`            | `scripts/check-bundle.mjs`                |

## What to test

- Behaviour through public interfaces, not implementation details.
- Every bug fix starts with a failing test that reproduces it.
- Unhappy paths for every external call: timeouts, malformed responses, auth failures.

## Fixtures and mocks

Tests run completely offline: `apps/api/test/setup.ts` replaces `globalThis.fetch` with a function that throws on any network call. API tests use `createApp({ config: testConfig, provider })` from `apps/api/src/app.ts` and helpers in `apps/api/test/helpers.ts` (`testConfig`, `tokenFor`, `bearer`) backed by the deterministic offline mock provider (`apps/api/src/providers/mock.ts`) and synthetic JSON fixtures in `data/` (`acme.json`, `globex.json`, `users.json`). Prompt-injection and malformed-output payloads live in `fixtures/attacks/`.

<!-- pack:testing -->

### Test runner

`vitest` runs unit tests with `npm run test`. There are no end-to-end browser tests; HTTP flows run in-process through Supertest.

### Rules that apply to every test

- A test must fail when the behaviour it covers is broken. Never wrap assertions in `if`; assert presence first, then act.
- Arrange, act, assert, in that order, with a blank line between them. One behaviour per test; name it after the behaviour, not the method.
- Mock only at the boundary (HTTP, time, randomness, environment). Do not mock the module under test or sibling components.
- Pin the clock when dates matter. Never assert on `Date.now()` output.
- Prefer table-free tests: duplicated `it` blocks with clear names beat a clever `each` that hides which case failed.
- Keep fixtures small and local to the test file unless three or more files share them.

<!-- /pack:testing -->

## Coverage and CI

No coverage threshold is enforced; `apps/api/vitest.config.ts` sets `expect.requireAssertions: true` so empty tests fail. CI (`.github/workflows/ci.yml`) runs `npm run validate`, `npm run check:bundle:ci`, and on `main` runs `npm run check:step` across exercises A–D.

## Flaky or slow tests

Tests are deterministic and offline with no real network calls. Timeout tests use short `assistantTimeoutMs` and `mockSlowMs` overrides instead of the 10 s / 15 s runtime defaults. Always run `npm run build:contracts` before invoking workspace Vitest commands directly (root `npm test` does this automatically).

## Related documentation

- [DEVELOPMENT-STANDARDS.md](DEVELOPMENT-STANDARDS.md)
- [CODE-REVIEW-STANDARDS.md](CODE-REVIEW-STANDARDS.md)
