# TEST-010: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viFile.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-010.

- `tests/unit/viFile.test.ts` › viFile › returns only the bytes actually read up to the minimum header length (VHS-REQ-010.1)
- `tests/unit/viFile.test.ts` › viFile › fails closed to undefined when the filesystem signature probe cannot be completed (VHS-REQ-010.2)
- `tests/unit/viFile.test.ts` › viFile › detects the real signature of a valid VI file on disk (VHS-REQ-010.1)
- `tests/unit/viFile.test.ts` › viFile › reads the probe bytes and hands them to detection for a strict RSRC header (VHS-REQ-010.1)
