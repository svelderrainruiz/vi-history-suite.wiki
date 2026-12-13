# TEST-039

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/historyReviewPacket.test.ts tests/unit/openViHistoryCommand.test.ts tests/unit/historyPanelTracker.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-039.

- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › renders direct factual fields and per-retained-commit subject and body facts (VHS-REQ-040.1, VHS-REQ-040.3)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › uses factual fallback text for unavailable origin and empty retained history (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › uses a factual fallback for retained commits with an empty body (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › keeps copied packet content plain-text-safe for multiline and markup-like facts (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › renders a not-eligible signature and an undefined commit body as factual fallbacks
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › summarizes every history-window mode and truncation combination
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains the last opened panel summary and increments open count
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains the last action summary and increments action count
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › dispatches the retained panel message handler when one is recorded and no-ops otherwise
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains dashboard panel summaries, dispatchers, and artifact actions separately from history panels
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains a copyReviewPacket action summary with copiedTextLength (VHS-REQ-039)
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › clears retained panel, action, and dispatcher state
