# TEST-717: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/previewTimeViScanTrigger.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-717.

- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › persists the envelope when the scan completes
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › persists when the expected content signature matches (modulo sha256: prefix) (VHS-REQ-717.3, #2363)
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › does not persist (content-changed) when the scan read different bytes than were rendered (VHS-REQ-717.3, #2363)
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › forwards the request verbatim to the scan provider
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › does not persist and reports the reason when the runtime is blocked
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › does not persist when preflight is blocked (delegated target validation)
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › does not persist when the scan fails
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › swallows a scan that throws into a typed errored outcome (never throws)
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › swallows a store write that throws into a typed errored outcome (never throws)
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › reports store-write-failed when the best-effort store write is suppressed
- `tests/unit/previewTimeViScanTrigger.test.ts` › runPreviewTimeViScan (VHS-REQ-717.1) › stringifies a non-Error thrown value
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › maps a VI inside the workspace folder to a request
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › returns undefined when there are no workspace folders
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › returns undefined for a VI outside every workspace folder
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › picks the deepest containing folder in a multi-root workspace
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › carries the runtime label through and skips folders with an empty root
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › maps an in-workspace VI whose basename begins with two dots
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › returns undefined for a revision temp tree opened outside the workspace
- `tests/unit/previewTimeViScanTrigger.test.ts` › buildPreviewTimeViScanRequest (VHS-REQ-717.2) › carries the expected content signature onto the request (#2363)
