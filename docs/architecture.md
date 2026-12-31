# Architecture

Hypertest is a cloud-based test distribution system that runs each test file in a separate Lambda function for maximum parallelization. Built as a TypeScript monorepo. Package layout and key files: see `AGENTS.md`.

## Plugin System

Two plugin interfaces in `types`:

**TestRunnerPlugin** (`test-runner-plugin.ts`):
- `getInvokePayloadContext()`: Returns invoke payload context (one per test file)
- `getTestDir()`: Returns path to test directory (used for drift detection hashing)
- `buildImage()`: Builds Docker image with tests

**CloudProviderPlugin** (`cloud-provider.ts`):
- `pullBaseImage()`: Pull pre-built base image
- `pushImage()`: Push built image to registry
- `invoke(payload)`: Invoke cloud function
- `updateManifest(contexts, testDirHash)`: Store invoke payload contexts + test dir hash to cloud (called during deploy)
- `pullManifest()`: Fetch manifest from cloud (called during invoke)
- `updateLambdaImage()`: Update Lambda with new image
- `uploadRunResult(runId, content)`: Upload serialized results file to cloud storage at `{runId}/{resultsFileName}` (default: `hypertest.results.json`)

## Execution Flow

**Deploy** (`packages/core/src/index.ts`):
1. Pull base image from ECR
2. Build target image (base + user tests)
3. Push to ECR
4. Build manifest (store invoke payload contexts + test dir hash to cloud via `updateManifest`)
5. Update Lambda function

**Invoke** (`packages/core/src/index.ts`):
1. Generate unique `runId`
2. Pull manifest from cloud (`pullManifest`) — contains pre-built invoke payload contexts and `testDirHash`
3. Hash local test dir; compare with manifest hash (drift detection via `driftDetectionPolicy`)
4. Invoke Lambdas concurrently (up to `concurrency` limit) using manifest payloads
5. Write results file locally (CWD) and upload to cloud storage at `{runId}/{resultsFileName}` (default: `hypertest.results.json`)

## Configuration

Projects use `hypertest.config.js`:

```javascript
import { defineConfig } from '@hypertest-cloud/core';
import playwright from '@hypertest-cloud/plugin-playwright';
import aws from '@hypertest-cloud/provider-cloud-aws';

export default defineConfig({
  concurrency: 30,
  imageName: 'your-app/hypertest-playwright',
  testRunner: playwright({}),
  cloudProvider: aws({
    baseImage: 'account.dkr.ecr.region.amazonaws.com/hypertest/base-playwright:latest',
    region: 'eu-central-1',
    ecrRegistry: 'account.dkr.ecr.region.amazonaws.com',
    functionName: 'your-function-name',
    bucketName: 'your-artifacts-bucket',
  }),
});
```

## Events System

Core emits typed events via `HypertestEvents` (`packages/types/src/events.ts`).
Pass custom `events` to `setupHypertest()` to hook into: `run:start`, `run:end`, `test:start`, `test:end`, `deploy:step`, `doctor:check`, `doctor:done`.
`packages/core/src/cli.tsx` consumes these events for terminal output via a reporter selected at runtime: Ink (rich TUI) when stdout is a TTY and `--quiet` is not passed; plain text otherwise. Both implement the `Reporter` interface (`packages/core/src/ui/reporters/`).

## Two-Stream Output Architecture

hypertest has two separate output streams that must not be mixed:
- **Event bus** (`HypertestEvents`): lifecycle signals driving the terminal UI (Ink or plain reporter)
- **Logger** (`config.logger`, Winston): operational/debug messages routed to stderr

When Ink is active (`silent=true` in `setupHypertest`), `config.logger.silent` is set to `true` automatically — this prevents Winston stderr writes from corrupting Ink's cursor-position tracking. The logger is fully functional in non-TTY and `--quiet` modes. See `packages/core/src/index.ts` and `packages/core/src/logger.ts`.

## Drift Detection

On invoke, hypertest hashes local test dir and compares with deployed manifest hash.
Control behavior via `driftDetectionPolicy` config option:
- `'warning'` (default): emit log warning and continue
- `'error'`: throw and abort
- `'silence'`: ignore

## Artifact Handling

Tests use `HT_TEST_ARTIFACTS_OUTPUT_PATH` environment variable for cloud artifact storage:

```javascript
await page.screenshot({
  path: `${process.env.HT_TEST_ARTIFACTS_OUTPUT_PATH}/screenshots/test.png`,
});
```

## Dev / Demo Mode

Set `HYPERTEST_DEV=true` to run the CLI with mocked data — no AWS credentials needed. Useful for developing the Ink UI without a real cloud deployment. Commands: see `AGENTS.md`.

## CI/CD Workflows

Two-workflow pattern with `repository_dispatch` for sequential triggering:

1. **runner-aws-playwright-base-image-dev.yml**: Builds base image on runner package changes, triggers playground workflow
2. **playground-image-dev.yml**: Builds and deploys playground on changes or when triggered by runner workflow

## AWS Requirements

- ECR repository for container images
- Lambda function (container image type)
- S3 bucket for test artifacts
- IAM permissions for ECR, Lambda, S3, ServiceQuotas

If you encounter `TooManyRequestsException: Rate Exceeded`, request Lambda concurrency quota increase via AWS Service Quotas console.
