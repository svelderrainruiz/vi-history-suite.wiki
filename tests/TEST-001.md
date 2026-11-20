# TEST-001: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viMagic.test.ts tests/unit/viMagicWrapper.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-001.

- `tests/unit/viMagic.test.ts` › detectViSignature › accepts LVIN and LVCC at offset 8 (VHS-REQ-001.1, VHS-REQ-003.2)
- `tests/unit/viMagic.test.ts` › detectViSignature › rejects short inputs and wrong offsets (VHS-REQ-001.2)
- `tests/unit/viMagic.test.ts` › detectViSignature › supports a stricter RSRC header mode (VHS-REQ-003.1)
- `tests/unit/viMagicWrapper.test.ts` › viMagic URI wrapper › delegates file URIs to the file-system probe helper (VHS-REQ-011)
- `tests/unit/viMagicWrapper.test.ts` › viMagic URI wrapper › truncates non-file workspace reads to the minimum detection header length (VHS-REQ-011.1, VHS-REQ-011.2)
- `tests/unit/viMagicWrapper.test.ts` › viMagic URI wrapper › fails closed to undefined and false when wrapper probe reads throw (VHS-REQ-011.3)
- `tests/unit/viMagicWrapper.test.ts` › viMagic URI wrapper › detects by content regardless of the URI path extension (VHS-REQ-001.3)
