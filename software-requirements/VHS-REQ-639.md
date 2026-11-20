# VHS-REQ-639: Commit Body In History Panel

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

History Panel

## Statement

The history panel shall display the full Git commit message body
for each retained revision in place of the adjacent-pair chronology column.

## Acceptance Criteria

- Each retained-revision row renders a dedicated commit body column populated
  from the Git commit message body for that revision.
- The commit body column replaces the prior adjacent-pair column; adjacent
  hash-pair text is no longer rendered as a row column.
- Commit body text is captured per revision from existing bounded Git history
  reads without additional unbounded reads (no regression of [[VHS-REQ-008]]).
- Multi-line commit body content is preserved in rendered output and is
  escaped in HTML text and attribute contexts (no regression of [[VHS-REQ-017]]
  escaping rules).
- Revisions with an empty commit body render a factual fallback rather than a
  blank or misleading cell.
- Explicit selected/base compare selection remains unchanged and independent
  of the removed adjacent-pair column (no regression of [[VHS-REQ-133]]).

## Agent Work Scope

- Change Git history capture, history-panel rendering, and their tests
  together.

## Implementation References

- `src/git/gitCli.ts`
- `src/services/viHistoryModel.ts`
- `src/ui/historyPanel.ts`

## Verification References

- `tests/unit/gitCli.test.ts`
- `tests/unit/historyPanelRendering.test.ts`
- `tests/integration/suite/extensionHost.test.ts`

## Evidence Files

- `tests/unit/gitCli.test.ts`
- `tests/unit/historyPanelRendering.test.ts`

## Change Guidance

- Keep panel content factual; render Git commit text without inferred
  summaries.

## TestID

[[TEST-639]]
