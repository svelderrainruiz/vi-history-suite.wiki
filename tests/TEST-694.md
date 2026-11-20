# TEST-694: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/repoTruthReadModelWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-694.

- `tests/unit/repoTruthReadModelWorkflow.test.ts` › Repo-truth read-model workflow (VHS-REQ-694) › is a read-only, non-gating publisher with least-privilege permissions (VHS-REQ-694.1)
- `tests/unit/repoTruthReadModelWorkflow.test.ts` › Repo-truth read-model workflow (VHS-REQ-694) › runs on manual dispatch and a schedule, never on push (VHS-REQ-694.1)
- `tests/unit/repoTruthReadModelWorkflow.test.ts` › Repo-truth read-model workflow (VHS-REQ-694) › generates the read-model with a live token and uploads it as an artifact (VHS-REQ-694.2)
