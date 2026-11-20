# TEST-040: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/historyReviewPacket.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-040.

- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › renders direct factual fields and per-retained-commit subject and body facts (VHS-REQ-040.1, VHS-REQ-040.3)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › uses factual fallback text for unavailable origin and empty retained history (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › uses a factual fallback for retained commits with an empty body (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › keeps copied packet content plain-text-safe for multiline and markup-like facts (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › renders a not-eligible signature and an undefined commit body as factual fallbacks
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › summarizes every history-window mode and truncation combination
