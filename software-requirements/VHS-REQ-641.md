# VHS-REQ-641: Working-Tree (Uncommitted) Comparison Against a Prior Revision

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

The extension shall let users compare the uncommitted working-tree
version of a tracked LabVIEW VI against a prior committed revision, so changes
can be reviewed before they are committed.

## Acceptance Criteria

- When the selected VI has uncommitted tracked changes, the history panel
  presents a selectable working-tree entry alongside the committed revisions,
  and a VI with at least one commit plus uncommitted changes is eligible even
  when it has fewer than two commits.
- Selecting the working-tree entry together with any one committed revision
  compares the on-disk file bytes (newer side) against that selected revision
  (older side); both sides pass the VI signature preflight before the runtime
  is invoked.
- The working-tree side resolves in-repo dependencies against the committed
  tree so the loose VI loads its siblings.
- Working-tree comparisons are labeled as uncommitted; committed-pair
  behavior is unchanged. A working-tree comparison that produces a
  content-addressed snapshot identity is retained (see the retention-index
  criterion below) rather than discarded, and is surfaced in the dashboard as
  a non-reproducible uncommitted snapshot.
- The working-tree comparison is read-only and never writes into the user's
  working directory, and the comparison-report webview keeps scripts disabled.
- A working-tree comparison records the content-addressed identity of the
  compared uncommitted snapshot (a hash of the staged on-disk bytes) as
  provenance in the retained runtime diagnostic notes, so the evidence names
  which uncommitted content was compared; this is provenance only and does not
  add the comparison to the reproducible retained dashboard pair evidence.
- A persisted per-VI working-tree snapshot retention index
  (`vi-history-suite/worktree-snapshot-index@v1`) provides a pure, I/O-free
  data model that records each retained working-tree comparison
  content-addressed by the staged on-disk bytes and applies a keep-last-N
  retention limit (a limit of 0 disables retention), de-duplicating a repeated
  comparison of unchanged content so it is idempotent while changed content
  yields a distinct entry, and fails closed when parsing a malformed index; it
  lets retained working-tree snapshots be enumerated independently of the
  commit list. When a working-tree comparison produces a content-addressed
  snapshot identity, it is archived under a content-addressed retained pair-ID,
  appended to that index, and surfaced in the dashboard as a non-reproducible
  "uncommitted snapshot" entry (re-running compares current on-disk bytes and
  may differ), while evicted snapshots beyond the retention limit have their
  retained archive directories garbage-collected; the retention limit is
  user-configurable through `viHistorySuite.comparison.worktreeSnapshotRetentionLimit`
  (default 5, 0 disables). A working-tree comparison that produced no snapshot
  identity (for example a blocked or daemon-down run that never staged bytes)
  stays unarchived.

## Agent Work Scope

- Change the eligibility model, panel working-tree selection row,
  preflight/runtime revision readers, and their tests together; use the
  reserved working-tree revision sentinel rather than overloading a commit hash.

## Implementation References

- `src/git/gitCli.ts`
- `src/services/viHistoryModel.ts`
- `src/reporting/comparisonReportPreflight.ts`
- `src/reporting/comparisonReportRuntimeExecution.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/reporting/comparisonReportPacket.ts`
- `src/commands/openViHistoryCommand.ts`
- `src/ui/historyPanel.ts`
- `src/dashboard/worktreeSnapshotIndex.ts`
- `src/dashboard/comparisonReportArchive.ts`
- `src/dashboard/multiReportDashboard.ts`
- `package.json`

## Verification References

- `tests/unit/gitCli.test.ts`
- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/comparisonReportPreflight.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/worktreeSnapshotIndex.test.ts`
- `tests/unit/comparisonReportArchive.test.ts`
- `tests/unit/multiReportDashboard.test.ts`

## Evidence Files

- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/worktreeSnapshotIndex.test.ts`
- `tests/unit/comparisonReportArchive.test.ts`
- `tests/unit/multiReportDashboard.test.ts`
- 5 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep the working-tree side read-only (never write to the user's working
  directory). Working-tree comparisons are retained only when a
  content-addressed snapshot identity is available, under a content-addressed
  pair-ID and a bounded keep-last-N index; do not weaken the committed
  two-revision flow.

## TestID

[[TEST-641]]
