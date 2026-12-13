# TEST-003: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viMagic.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-003.

- `tests/unit/viMagic.test.ts` › detectViSignature › accepts LVIN and LVCC at offset 8 (VHS-REQ-001.1, VHS-REQ-003.2)
- `tests/unit/viMagic.test.ts` › detectViSignature › rejects short inputs and wrong offsets (VHS-REQ-001.2)
- `tests/unit/viMagic.test.ts` › detectViSignature › supports a stricter RSRC header mode (VHS-REQ-003.1)
