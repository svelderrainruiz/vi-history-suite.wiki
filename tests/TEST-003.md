# TEST-003: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viMagic.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-003.

- `tests/unit/viMagic.test.ts` › detectViSignature › accepts LVIN and LVCC at offset 8 (VHS-REQ-001.1, VHS-REQ-003.2)
- `tests/unit/viMagic.test.ts` › detectViSignature › rejects short inputs and wrong offsets (VHS-REQ-001.2)
- `tests/unit/viMagic.test.ts` › detectViSignature › supports a stricter RSRC header mode (VHS-REQ-003.1)
