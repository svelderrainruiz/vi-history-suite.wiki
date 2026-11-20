# TEST-696: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/controlPlaneWriteScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-696.

- `tests/unit/controlPlaneWriteScript.test.ts`
