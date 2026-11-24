<!-- docs-synced-at: c0ae33bc3764 -->

# Docs router

Where things live and what to read before changing them. Agents and docs tooling parse the table
below, so keep its three columns and the glob syntax.

## If you change X, read Y

| Doc                                                  | Covers                                                                                                   | Paths                                                                           |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [ARCHITECTURE.md](ARCHITECTURE.md)                   | Modules, boundaries, data flow, providers                                                                | `packages/contracts/src/**`, `apps/api/src/**`, `apps/web/src/**`, `scripts/**` |
| [DEVELOPMENT-STANDARDS.md](DEVELOPMENT-STANDARDS.md) | Language, formatting, ESLint security rules, errors, logging                                             | `packages/contracts/src/**`, `apps/api/src/**`, `apps/web/src/**`, `scripts/**` |
| [TESTING-GUIDE.md](TESTING-GUIDE.md)                 | Offline Vitest/Supertest runners, fixtures, step checks                                                  | `packages/contracts/test/**`, `apps/api/test/**`                                |
| [CODE-REVIEW-STANDARDS.md](CODE-REVIEW-STANDARDS.md) | Review lenses, severity ladder, known failure modes                                                      | `**`                                                                            |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md)             | Node 24, workspace builds, bundle scan, CI gates                                                         | `package.json`, `.nvmrc`, `**/*.config.*`                                       |
| [api/contracts.md](api/contracts.md)                 | Shared Zod schemas and types (`@workshop/contracts`)                                                     | `packages/contracts/src/**`                                                     |
| [features/api.md](features/api.md)                   | Express API, auth, tenant isolation, providers, synthetic data                                           | `apps/api/src/**`, `data/*.json`                                                |
| [features/web.md](features/web.md)                   | Angular UI, demo login, session storage, safe text rendering                                             | `apps/web/src/**`, `apps/web/angular.json`, `apps/web/proxy.conf.json`          |
| [features/scripts.md](features/scripts.md)           | Workshop scripts, step checks, bundle scan, attack fixtures, HTTP requests                               | `scripts/**`, `workshop.json`, `STEP.md`, `fixtures/**`, `requests/**`          |
| [trust-boundaries.md](trust-boundaries.md)           | Security model, trust boundaries, controls per exercise                                                  | `apps/api/src/**`, `apps/web/src/**`                                            |
| [rls.md](rls.md)                                     | Row-Level Security as an optional extra tenant layer (docs only, no DB)                                  | `apps/api/src/auth/**`, `apps/api/src/data/**`                                  |
| [before-after.md](before-after.md)                   | Closing summary (`step-1` -> `main`), plus [CHECKLIST.md](../CHECKLIST.md) and [EXTRAS.md](../EXTRAS.md) | `workshop.json`, `CHECKLIST.md`, `EXTRAS.md`                                    |
| [maintainers.md](maintainers.md)                     | Linear branch maintenance (`step-1` -> `main`), restacking, verifying                                    | `scripts/restack.sh`, `scripts/verify-steps.sh`, `workshop.json`                |
| [AGENT-SUPPORT.md](AGENT-SUPPORT.md)                 | Multi-tool `.agents/` layout, sync script, and generated instruction files                               | `AGENTS.md`, `.agents/**`, `scripts/agents-sync.mjs`                            |
| [decisions/](decisions/README.md)                    | Architecture decision records                                                                            | `**`                                                                            |
| [specs/](specs/README.md)                            | Feature specs in progress                                                                                | `**`                                                                            |

## Additional workshop references

- [README.md](../README.md#scripts) — workshop overview, quick start, and scripts reference
- [AGENTS.md](../AGENTS.md) — mandatory workflow, commands, and hard rules
- [CHECKLIST.md](../CHECKLIST.md) — production security checklist
- [EXTRAS.md](../EXTRAS.md) — after-workshop extra tests and challenges

## Conventions for this folder

- One topic per file, UPPER-KEBAB-CASE names for core guides, H1 is the title, first paragraph says when to read it.
- Generated docs start with a `docs-synced-at` marker so tooling can detect drift against the code.
- Update docs in the same PR as the code they describe.
