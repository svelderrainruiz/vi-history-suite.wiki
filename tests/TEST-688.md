# TEST-688: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/developerEnvironmentConfig.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-688.

- `tests/unit/developerEnvironmentConfig.test.ts` › developerEnvironmentConfig structural shape (VHS-REQ-688) › tsconfig.json compiles only src/**/*.ts into out under strict Node16 (VHS-REQ-688.1)
- `tests/unit/developerEnvironmentConfig.test.ts` › developerEnvironmentConfig structural shape (VHS-REQ-688) › workspace launch/tasks/extensions stay structurally intact (VHS-REQ-688.2)
- `tests/unit/developerEnvironmentConfig.test.ts` › developerEnvironmentConfig structural shape (VHS-REQ-688) › stryker.config.mjs stays advisory and scoped to src/domain (VHS-REQ-688.3)
