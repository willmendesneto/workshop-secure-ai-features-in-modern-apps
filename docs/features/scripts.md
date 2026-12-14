<!-- docs-synced-at: c0ae33bc3764 -->

# Workshop Scripts & Tooling (`scripts/*, workshop.json, fixtures/*, requests/*`)

> **Current state:** Node and Bash scripts supporting exercise grading (`check-step.mjs`), built web bundle secret scanning (`check-bundle.mjs`), linear branch restacking (`restack.sh`), and full clean-checkout multi-branch verification (`verify-steps.sh`).

## When to read this doc

- Before changing exercise verification logic, bundle key patterns, branch maintenance workflows, or `workshop.json`.
- Before fixing a bug that affects `step-1` through `step-4`.

## Route and access

| Route                                 | Purpose                                                                                                                   |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `npm run check:step`                  | Runs `scripts/check-step.mjs` for the step in `workshop.json` (1=A, 2=B, 3=C, 4=D, 5=all A–D)                             |
| `npm run check:bundle`                | Builds `@workshop/contracts` and `@workshop/web`, then scans `apps/web/dist` for key-like strings                         |
| `npm run check:bundle:ci`             | Runs `scripts/check-bundle.mjs --expect-step` (expects planted leak on step 1, clean on step 2..main)                     |
| `scripts/restack.sh <step-1..4>`      | Rebases later branches and `main` onto a fixed step branch using `git rebase --update-refs`                               |
| `scripts/verify-steps.sh [branch...]` | Scans full git history for real keys and runs `npm ci`, `validate`, `check:bundle:ci`, and `check:step` in temp worktrees |

- Layout / shell: Standalone CLI scripts invoked from repo root via npm scripts or directly in Bash; no runtime server.
- Auth gate: None (local developer and CI tooling). `scripts/restack.sh` requires a clean git working tree and local refs for `step-1` through `main`.
- Roles or plans: Attendees run `npm run check:step` and `npm run check:bundle`; maintainers run `scripts/restack.sh` and `scripts/verify-steps.sh`.

## Page sections

| Section          | Component                  | Data                                                                                                                    |
| ---------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Bundle scanner   | `scripts/check-bundle.mjs` | Scans text assets in `apps/web/dist` against `AIza...`, `sk-...`, and `wsk_demo_...` regexes; masks output; exits 0/1/2 |
| Step checker     | `scripts/check-step.mjs`   | Reads `workshop.json` or `--exercise A                                                                                  | B   | C   | D`, builds contracts, runs `vitest.steps.config.ts`, runs `check:bundle`for A, checks no`it.todo`/`.skip`/`.only`and runs`npm test` for D |
| Branch restacker | `scripts/restack.sh`       | Rebases `step-1 -> step-2 -> step-3 -> step-4 -> main` via `--update-refs` without moving tags                          |
| Branch verifier  | `scripts/verify-steps.sh`  | Runs secret scan across `git log -p --all` and clean worktree validation for every branch                               |

## Data flow

| Data                   | How it is fetched or mutated                                                         | Auth               |
| ---------------------- | ------------------------------------------------------------------------------------ | ------------------ |
| Current exercise step  | Read from `workshop.json` (`{ "step": 1..5 }`)                                       | Local file         |
| Built web assets       | Walked recursively under `apps/web/dist` by `scripts/check-bundle.mjs`               | Local build output |
| Attack & HTTP fixtures | Manual/test inputs in `fixtures/attacks/` and REST Client files in `requests/*.http` | Local files        |

## Feature flags and experiments

`scripts/check-bundle.mjs` accepts `--expect-step`. `scripts/check-step.mjs` accepts `--exercise A|B|C|D`. `scripts/verify-steps.sh` accepts optional branch names (defaults to `step-1 step-2 step-3 step-4 main`).

## Analytics

None.

## Known limits

- `scripts/check-bundle.mjs` exits `2` if `apps/web/dist` does not exist yet.
- `scripts/check-step.mjs` enforces that core Exercise D specs (`auth`, `tenant`, `schema`, `limits`, `logs`) contain no `it.todo`, `.skip`, or `.only`; `apps/api/test/extras/**` is never checked by `check:step`.
- `scripts/restack.sh` does not move tags (`v-step-N`, `v-final`); maintainers re-tag deliberately.

## Testing

| Area                      | Where                                     |
| ------------------------- | ----------------------------------------- |
| CI validation workflow    | `.github/workflows/ci.yml`                |
| Exercise acceptance specs | `apps/api/test/steps/exercise-*.check.ts` |

## Key source files

- `scripts/check-bundle.mjs`
- `scripts/check-step.mjs`
- `scripts/restack.sh`
- `scripts/verify-steps.sh`
- `workshop.json`
- `fixtures/attacks/README.md`
- `requests/assistant.http`
- `requests/login.http`
- `requests/oversize.http`
- `requests/tenant-tamper.http`

## Related documentation

- [Maintainers guide](../maintainers.md)
- [ARCHITECTURE](../ARCHITECTURE.md)
- [TESTING-GUIDE](../TESTING-GUIDE.md)
