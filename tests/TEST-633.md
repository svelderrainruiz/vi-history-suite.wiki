# TEST-633: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportAction.test.ts tests/unit/runtimeAvailabilityNotice.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-633.

- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/runtimeAvailabilityNotice.test.ts`
