# TEST-690: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/checkIntegrationCoverageLaneScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-690.

- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › passes a compliant lane
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › fails closed on a missing workflow
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › fails closed on a forbidden push/pull_request/schedule trigger
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › fails closed on a write permission scope
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › fails closed when permissions are unset
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › fails closed when it does not run on the self-hosted runner
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: evaluate (VHS-REQ-690.1) › fails closed when the trusted-ref guard is missing
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: render (VHS-REQ-690.1) › renders OK when clean
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: render (VHS-REQ-690.1) › lists problems when failing
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: real repo lane (VHS-REQ-690.2) › the shipped integration-coverage lane satisfies its own security contract
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: real repo lane (VHS-REQ-690.2) › bootstraps the VS Code host (installs Xvfb) before running the integration host
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › flags a lane that lacks the workflow_dispatch trigger
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › treats a non-string workflow as a missing workflow
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › honors a custom self-hosted runner label supplied via options
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › renders OK when the result carries no problems array
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › loadLaneWorkflow returns an empty string when the read throws
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › loadLaneWorkflow uses the real fs by default against the shipped lane
- `tests/unit/checkIntegrationCoverageLaneScript.test.ts` › checkIntegrationCoverageLane: default factories and edge branches (VHS-REQ-690.3) › loadLaneWorkflow falls back to process.cwd() when no repoRoot is given
