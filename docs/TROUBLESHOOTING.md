<!-- docs-synced-at: c0ae33bc3764 -->

# Troubleshooting

**When to read:** when install, build, test or run fails on your machine or in CI.

## Environment

### Node version

Required: 24 (.nvmrc). With nvm: `nvm use`. A different major usually shows up as native module build errors or syntax errors in dependencies.

### Install

`npm ci`. Delete `node_modules` and the lockfile cache before retrying only when the lockfile itself is suspected; otherwise keep the lockfile.

## Build

- **`Cannot find module '@workshop/contracts'`**: run `npm run build:contracts` first (root `build`, `lint`, `typecheck`, and `test` scripts run it automatically).
- **Bundle budget or key-scan failure (`npm run check:bundle`)**: `apps/web` enforces a `750kB` warning / `1MB` error initial bundle budget (`apps/web/angular.json`), and `scripts/check-bundle.mjs` fails if `apps/web/dist` contains strings matching `AIza...`, `sk-...`, or `wsk_demo_...` (exit 2 if `apps/web/dist` does not exist yet).
- **Missing `NODE_ENV=production` secret**: starting the built API with `NODE_ENV=production` requires `AUTH_SECRET` of at least 32 non-default characters (`openssl rand -base64 32`).
- **`Cannot find module @rollup/rollup-darwin-arm64` (or `linux-arm64-gnu`)**: `node_modules/` contains native optional binaries for another OS (for example, after running inside `.devcontainer`). Run `npm ci` on the current host OS.

## Tests

- **`Network access is disabled in tests`**: `apps/api/test/setup.ts` replaces `globalThis.fetch` so any real HTTP call throws. Use `createMockProvider` or inject a custom `LlmProvider` via `createApp({ provider })`.
- **Empty test failures**: `apps/api/vitest.config.ts` enables `expect.requireAssertions: true`; every test must execute at least one assertion.
- **Step check expectations**: `npm run check:step` reads `workshop.json` (`step: 5` on `main` runs exercises A–D; `step: 1..4` runs that single exercise and fails before attendees solve it). Use `node scripts/check-step.mjs --exercise B` to run one exercise check explicitly.

## Gates in CI but not locally

CI (`.github/workflows/ci.yml`) runs `npm run validate`, `npm run check:bundle:ci` (which checks `workshop.json` so `step-1` expects the planted leak while `step-2..main` require a clean bundle), and runs `npm run check:step` only on `main`. Locally, run `scripts/verify-steps.sh` to verify every branch (`step-1..main`) and scan full git history for real-looking keys.

## Add an entry

Title the problem with the exact error text, then cause, then fix. Link the PR that fixed it.
