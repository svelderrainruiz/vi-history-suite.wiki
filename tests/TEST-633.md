# TEST-633: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportAction.test.ts tests/unit/runtimeAvailabilityNotice.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-633.

- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/runtimeAvailabilityNotice.test.ts`
