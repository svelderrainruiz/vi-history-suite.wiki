# TEST-614

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/vscodeTestHarness.test.ts tests/unit/traceabilityAuditScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-614.

- `tests/unit/vscodeTestHarness.test.ts` › VS Code unit test harness (VHS-REQ-614) › provides reusable fakes for commands, webviews, storage, fs, clipboard, progress, and output
- `tests/unit/vscodeTestHarness.test.ts` › VS Code unit test harness (VHS-REQ-614) › supports open command coverage with workspace trust and user message fakes
- `tests/unit/vscodeTestHarness.test.ts` › VS Code unit test harness (VHS-REQ-614) › supports comparison and dashboard action coverage with context and progress seams
- `tests/unit/vscodeTestHarness.test.ts` › VS Code unit test harness (VHS-REQ-614) › supports installed runtime settings CLI coverage with context, fs, env, and stream fakes
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › exports valid classification constants (VHS-REQ-601.19)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › defines implementation and test glob patterns
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › parses CSV with quoted fields and semicolons
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › parses CSV with escaped doubled quotes inside a quoted field
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › parses CSV with CRLF line endings
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › returns an empty inventory when the inventory file is absent
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › splits references on semicolons
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › converts glob patterns to regex
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › extracts RTM paths from implementation and verification refs
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › loads the committed traceability inventory
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › uses only valid classifications in the inventory
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › has required columns in the inventory CSV
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › has unique paths in the inventory
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › marks mapped files correctly against RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › runs successfully against the repository baseline
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails closed when the inventory file is missing
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails closed when the RTM file is missing but the inventory exists
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › flags invalid classifications and unmapped implementation/test candidates
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › reports gap count as informational
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › reports total inventory entries
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails when inventory RtmCoverage disagrees with RTM membership
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails when gap entries are already represented in RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › keeps genuine gap entries informational when they are not in RTM (VHS-REQ-601.21)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails closed when an inventory row still carries the retired dev-only classification (VHS-REQ-701.1)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › exposes dev-only as retired so it fails closed while staying parseable (VHS-REQ-701.2)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › flags missing inventory entries across expanded traceability surface (VHS-REQ-601.20, VHS-REQ-601.22)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability policy documentation › documents the traceability inventory in requirements README
- `tests/unit/traceabilityAuditScript.test.ts` › traceability policy documentation › documents agent response for unmapped code (VHS-REQ-601.23)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability policy documentation › defines classification categories
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › parseCsv drops an all-empty row while keeping rows with content
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › extractRtmPaths ignores a reference that cleans down to an empty path
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › records a gap-classified entry that is already represented in the RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › does not flag an implementation file absent from inventory but present in the RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › does not flag a test file absent from inventory but present in the RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › falls back to process.stdout/process.stderr when streams are not injected
