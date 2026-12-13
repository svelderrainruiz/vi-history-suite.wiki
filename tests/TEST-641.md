# TEST-641: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viHistoryModel.test.ts tests/unit/worktreeSnapshotIndex.test.ts tests/unit/comparisonReportArchive.test.ts tests/unit/multiReportDashboard.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-641.

- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › evaluates tracked VI eligibility with bounded commit proof (VHS-REQ-006.3, VHS-REQ-635.1, VHS-REQ-008.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › fails eligibility closed when signature or commit proof is insufficient (VHS-REQ-006.2, VHS-REQ-006.3)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › makes a single-commit VI eligible when it has uncommitted working-tree changes (VHS-REQ-641.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › probes working-tree status and exposes it for a two-commit VI with uncommitted changes (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › exposes working-tree state on the view model when the file is dirty (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › omits working-tree state when the file is clean (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › loads factual history model content with previous-hash links and full-history decision
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records capped truncation facts when the configured history window is smaller than total history
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › keeps history loading bounded when total count cannot be resolved
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › resolves the repository root via git when no repoRoot option is provided (VHS-REQ-635)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › returns an empty commit list without querying entries when the file has zero commits
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped fallback decision when total count is unknown under capped mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the auto truncated decision when loaded commits are fewer than total under auto mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped full-history decision when loaded commits equal total under capped mode
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › starts empty with the versioned schema tag
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › inserts new snapshots newest-first
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › is idempotent for a repeated compare of unchanged content (no duplicate, no growth)
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › treats changed content, base, or report type as a distinct snapshot
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › applies keep-last-N retention and reports evicted records
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › disables retention when the limit is 0 (everything evicted, including the new record)
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › clamps a negative or fractional limit and falls back to the default for non-finite
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › round-trips through serialize/parse with a trailing newline
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › fails closed on invalid JSON, wrong schema, or non-array snapshots
- `tests/unit/worktreeSnapshotIndex.test.ts` › worktreeSnapshotIndex (VHS-REQ-641.7) › skips malformed records but keeps valid ones (resilient read)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › builds deterministic archive plans from pair selection
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › content-addresses the pair-ID for working-tree snapshots (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › archives available source artifacts and writes source-record metadata (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › appends to the working-tree snapshot index and garbage-collects evicted archives (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › does not write a snapshot index for a committed comparison (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › archives single-file reports without creating a sibling assets directory (VHS-REQ-640)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › maps report filenames to their assets directory name (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › builds a record-based archive plan content-addressed by the worktree snapshot id (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › throws when a record carries no storage root (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › locates the worktree snapshot index for POSIX and Windows-style storage roots (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › reads an archived source record, returning undefined when none is retained (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › self-evicts and garbage-collects the just-written snapshot when retention is disabled (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › recovers from a corrupt worktree snapshot index by starting fresh (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › decodes single-file report data-URI overview images into dashboard PNG assets (VHS-REQ-640)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › discovers retained working-tree snapshots from the per-VI index and flags them non-reproducible (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › ignores a missing working-tree snapshot index without error (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › parses the report and lists multiple retained working-tree snapshots (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › surfaces overview images that cannot be materialized for single-file reports (VHS-REQ-640)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › concentrates generated, blocked, and missing retained evidence into the dashboard record and HTML (VHS-REQ-610.1, VHS-REQ-610.2, VHS-REQ-610.3, VHS-REQ-610.5)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › degrades a single malformed retained source-record without aborting the whole dashboard (#2111)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › renders preparation and ETA evidence without mutating the retained dashboard record (VHS-REQ-610.4)
- `tests/unit/multiReportDashboard.test.ts` › renderMultiReportDashboardHtml missing commit-window hashes (VHS-REQ-610.4) › renders 'none' for an absent newest/oldest retained hash
