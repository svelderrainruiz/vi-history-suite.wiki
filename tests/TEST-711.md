# TEST-711: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/emptySwapComparisonEvidence.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-711.

- `tests/unit/emptySwapComparisonEvidence.test.ts` › resolveEmptySwapOptions cross-host inputs (VHS-REQ-711.1) › resolves provider/platform/bitness/version/image and corpus revisions from env
- `tests/unit/emptySwapComparisonEvidence.test.ts` › resolveEmptySwapOptions cross-host inputs (VHS-REQ-711.1) › applies ambient defaults for absent optional values (provider defaults to host)
- `tests/unit/emptySwapComparisonEvidence.test.ts` › resolveEmptySwapOptions cross-host inputs (VHS-REQ-711.1) › fails closed when the base revision is absent
- `tests/unit/emptySwapComparisonEvidence.test.ts` › resolveEmptySwapOptions cross-host inputs (VHS-REQ-711.1) › fails closed when the selected revision is absent
- `tests/unit/emptySwapComparisonEvidence.test.ts` › resolveEmptySwapOptions cross-host inputs (VHS-REQ-711.1) › rejects an unknown provider
- `tests/unit/emptySwapComparisonEvidence.test.ts` › buildEmptySwapEvidence versioned typed record (VHS-REQ-711.2) › stamps the versioned schema and null-initializes outcome fields
- `tests/unit/emptySwapComparisonEvidence.test.ts` › buildEmptySwapEvidence versioned typed record (VHS-REQ-711.2) › carries the container image only for the docker provider
- `tests/unit/emptySwapComparisonEvidence.test.ts` › deriveReportSha256 host-line-ending stability (VHS-REQ-711.3) › is invariant to CRLF vs LF and trailing whitespace
- `tests/unit/emptySwapComparisonEvidence.test.ts` › deriveReportSha256 host-line-ending stability (VHS-REQ-711.3) › changes when meaningful content changes
- `tests/unit/emptySwapComparisonEvidence.test.ts` › summarizeComparisonOutcome record projection (VHS-REQ-711.4) › reads the runtime-execution sub-record first
- `tests/unit/emptySwapComparisonEvidence.test.ts` › summarizeComparisonOutcome record projection (VHS-REQ-711.4) › falls back to top-level fields when the sub-record is absent
- `tests/unit/emptySwapComparisonEvidence.test.ts` › summarizeComparisonOutcome record projection (VHS-REQ-711.4) › yields a well-typed summary for a null record
- `tests/unit/emptySwapComparisonEvidence.test.ts` › detectReportDifferences semantic difference detection (VHS-REQ-711.5) › counts DOM class-attribute headings and reports a real difference
- `tests/unit/emptySwapComparisonEvidence.test.ts` › detectReportDifferences semantic difference detection (VHS-REQ-711.5) › does not miscount CSS selectors as differences
- `tests/unit/emptySwapComparisonEvidence.test.ts` › classifyEmptySwapOutcome fail-closed verdict (VHS-REQ-711.6) › returns comparison-verified only when succeeded + report + difference
- `tests/unit/emptySwapComparisonEvidence.test.ts` › classifyEmptySwapOutcome fail-closed verdict (VHS-REQ-711.6) › does not verify when no difference was detected
- `tests/unit/emptySwapComparisonEvidence.test.ts` › classifyEmptySwapOutcome fail-closed verdict (VHS-REQ-711.6) › prioritizes error over every other signal
- `tests/unit/emptySwapComparisonEvidence.test.ts` › classifyEmptySwapOutcome fail-closed verdict (VHS-REQ-711.6) › reports blocked when a runtime block is present
- `tests/unit/emptySwapComparisonEvidence.test.ts` › classifyEmptySwapOutcome fail-closed verdict (VHS-REQ-711.6) › reports failed on a runtime failure or diagnostic reason
- `tests/unit/emptySwapComparisonEvidence.test.ts` › classifyEmptySwapOutcome fail-closed verdict (VHS-REQ-711.6) › reports incomplete for an unproven, unblocked, error-free state
