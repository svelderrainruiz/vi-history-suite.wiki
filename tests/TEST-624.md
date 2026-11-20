# TEST-624: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportRuntimeExecution.test.ts tests/unit/comparisonReportPacket.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-624.

- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportPacket.test.ts`
