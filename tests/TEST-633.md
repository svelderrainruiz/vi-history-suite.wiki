# TEST-633: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportAction.test.ts tests/unit/runtimeAvailabilityNotice.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-633.

- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/runtimeAvailabilityNotice.test.ts`
