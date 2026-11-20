# TEST-633: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportAction.test.ts tests/unit/runtimeAvailabilityNotice.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-633.

- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/runtimeAvailabilityNotice.test.ts`
