# TEST-695: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/controlPlaneBoardSyncScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-695.

- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: buildBoardSyncItems (VHS-REQ-695.1) › joins board items with verified closures, never inferring closure
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: buildBoardSyncItems (VHS-REQ-695.1) › accepts a Map of closures and treats unknown numbers as not-closed
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: buildBoardSyncItems (VHS-REQ-695.1) › drops malformed items and defaults missing fields to empty strings
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: renderShadowPlan (VHS-REQ-695.2) › reports in-sync when there are no updates
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: renderShadowPlan (VHS-REQ-695.2) › lists the updates that WOULD apply and marks the run report-only
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: collectBoardSyncPlan (VHS-REQ-695.2) › mirrors only directly-verified closures into a plan (never writes)
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: collectBoardSyncPlan (VHS-REQ-695.2) › produces an empty plan when the board already matches truth
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: fail-closed on auth (VHS-REQ-695.3) › propagates a board-read auth failure instead of degrading to in-sync
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › runGh returns stdout on success
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › runGh throws BoardSyncAuthError on a spawn error
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › runGh throws BoardSyncAuthError with stderr on a nonzero exit
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › defaultReadProjectItems parses only issue/PR content items
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › defaultReadProjectItems throws BoardSyncAuthError on unparseable JSON
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › defaultReadVerifiedClosures marks only CLOSED+COMPLETED numbers
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync: live gh boundaries (VHS-REQ-695.3) › defaultReadVerifiedClosures skips a number whose JSON is unparseable
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync residual branch coverage (#2333) › buildBoardSyncItems treats a non-array items argument as empty
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync residual branch coverage (#2333) › buildBoardSyncItems coerces a nullish closure map to an empty Map (never inferring closure)
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync residual branch coverage (#2333) › renderShadowPlan treats a non-array updates argument as in-sync
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync residual branch coverage (#2333) › renderShadowPlan omits the report-only note when the write path is enabled
- `tests/unit/controlPlaneBoardSyncScript.test.ts` › controlPlaneBoardSync residual branch coverage (#2333) › runGh falls back to "unknown error" when a nonzero gh exit carries no stderr
