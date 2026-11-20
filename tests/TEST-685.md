# TEST-685: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/integrationHostStage.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-685.

- `tests/unit/integrationHostStage.test.ts` › integrationHostStage (VHS-REQ-685.1) › resolveIntegrationHostStageEntries › appends a node_modules path for every runtime dependency after the fixed entries
- `tests/unit/integrationHostStage.test.ts` › integrationHostStage (VHS-REQ-685.1) › resolveIntegrationHostStageEntries › returns only the fixed entries when the manifest declares no dependencies
- `tests/unit/integrationHostStage.test.ts` › integrationHostStage (VHS-REQ-685.1) › stageExtensionForWindowsHost › creates a prefixed stage directory and recursively copies every staged entry
