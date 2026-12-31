# AGENTS.md

Hypertest is a cloud-based test distribution system: it runs each test file in a separate Lambda function for maximum parallelization. TypeScript monorepo (npm workspaces).

## Commands

```bash
npm i                                     # install dependencies
npm run build                             # build all packages (tsc; also the typecheck)
npm run build --workspace=packages/core   # build one package
npm test                                  # full test suite
npm test --workspace=packages/core        # one package's tests
# one test file (from the package dir):
#   node --import tsx/esm --test src/__tests__/<file>.test.ts
npm run lint                              # biome check, all packages
npm run lint --workspace=packages/core    # lint one package
npm run docker                            # build Docker image for Playwright tests
HYPERTEST_DEV=true npx hypertest invoke   # demo mode: mocked run (14 tests), no AWS needed
HYPERTEST_DEV=true npx hypertest deploy   # demo mode: simulated deploy steps
HYPERTEST_DEV_SPEED=5                     # demo speed multiplier (default 10×); lower = slower
```

CLI commands (run from playground or a user project):

```bash
npx hypertest init                # create hypertest.config.js interactively
npx hypertest deploy              # build + push image to ECR + update Lambda
npx hypertest invoke              # run tests in cloud
npx hypertest invoke --dry-run    # simulate invoke without Lambda calls
npx hypertest invoke --quiet      # plain text output, no Ink UI (CI/non-TTY)
npx hypertest doctor              # validate configuration and cloud provider setup
```

Tests use Node's built-in test runner with `tsx/esm` (TypeScript + JSX) and `ink-testing-library` for Ink components. Lint/format: Biome (`biome.json`, all rules except a11y). TypeScript: strict, ES2016 target, NodeNext resolution.

## Structure

- `packages/core`: CLI entry point (`hypertest` binary) and orchestration
- `packages/types`: shared interfaces (`TestRunnerPluginDefinition`, `CloudProviderPluginDefinition`)
- `packages/plugin-playwright`: Playwright test framework integration
- `packages/runner-aws-playwright`: Lambda handler that executes Playwright tests
- `packages/provider-cloud-aws`: AWS cloud provider (ECR, Lambda, S3)
- `packages/playground`: example implementation for testing
- `packages/docs`: VitePress documentation site
- `packages/internal-playwright-container`: container utilities for Playwright in Lambda

Key files:

- CLI entry: `packages/core/src/cli.tsx`; orchestration: `packages/core/src/index.ts`; events: `packages/core/src/events.ts`
- Types: `packages/types/src/index.ts`, `run-result.ts` (`HypertestRunResult`, `HypertestTestResult`), `events.ts` (`HypertestEvents`, `HypertestEvent`, `DeployStep`)
- Lambda handler: `packages/runner-aws-playwright/src/index.ts`; report parser: `packages/runner-aws-playwright/src/utils/parsePlaywrightReport.ts`
- Core tests: `packages/core/src/__tests__/` (`apps/`, `components/`, `reporters/`, plus top-level `*.test.ts`)

## Definition of Done

- Tests for new behavior pass; full suite passes; lint and typecheck clean.
- The agent verified the change itself (tests, and for UI: app run + screenshots) before handing over.
- `specs/<feature>/decisions.md` updated with any non-obvious decision.
- Deliberate limits marked with `shortcut:` comments.

## Docs and agent config

- Architecture: `docs/architecture.md`
- Product direction: `docs/vision.md` (read before non-trivial changes; never edit without approval)
- Conventions: `docs/styleguide.md`
- Domain language: `docs/GLOSSARY.md`; decisions: `docs/adr/`
- Feature work: `specs/<yyyy-mm>-<feature>/`
- This repo and its issues are public: everything in `docs/`, `specs/` and issues must be fit to publish. No private notes, credentials, client names or unpublished plans.
- Issue tracker: `.agents/issue-tracker.md`; labels: `.agents/triage-labels.md`
- Package-specific notes: `packages/core/CLAUDE.md`, `packages/docs/CLAUDE.md`

## Project-specific rules

- `types` must build first (workspace ordering in root `package.json`).
- Event bus and logger are separate output streams; never mix them (see `docs/architecture.md`).
- Windows compatibility: test scripts use quoted glob patterns (`"src/__tests__/**/*.test.ts"`) so Node 22 expands them; never bash `$(find ...)`.
- Windows compatibility: `spawn()` in `runCommand.ts` uses `{ shell: true }`, not `spawn('sh', ['-c', cmd])`.
- `deployStarted` flag in `cli.tsx`: call `reporter.abort()` only when `setupHypertest()` itself throws (before any events are emitted), never after Ink has mounted.
- `TooManyRequestsException: Rate Exceeded` from Lambda: request a concurrency quota increase via AWS Service Quotas.
