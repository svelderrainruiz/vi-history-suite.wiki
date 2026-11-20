# VHS-REQ-133: Explicit Compare Pair Workflow

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

The history panel shall let users select two retained revisions and
initiate comparison through an explicit selected/base pair action.

## Acceptance Criteria

- Exactly two distinct retained revisions resolve to one selected/base pair.
- The newer of the two selected revisions becomes selected and the older
  becomes base, derived from the row commit-index ordering.
- Selecting a third revision is prevented so at most two revisions are ever
  selected.
- Compare controls remain explicit user actions with no auto-compare or
  auto-generate behavior when the second checkbox is selected; selecting the
  second revision only enables the Compare button.
- Compare runtime feedback (provider, acquisition, and blocked-runtime
  remediation) is surfaced through notifications rather than an in-panel
  preflight section, and a blocked runtime never silently prevents the user
  from invoking Compare.
- The explicit revision selection persists across a panel reload: the panel is
  retained when hidden, and the selected commit hashes are persisted to webview
  state and restored on load, so switching to another panel (for example
  Runtime & Report Settings) or an in-place re-render does not clear the user's
  selection.

## Agent Work Scope

- Change panel rendering, command message handling, and runtime preflight
  together when changing compare workflow.

## Implementation References

- `src/ui/historyPanel.ts`
- `src/commands/openViHistoryCommand.ts`
- `src/reporting/comparisonReportPreflight.ts`
- `src/reporting/comparisonReportAction.ts`

## Verification References

- `tests/unit/explicitComparePairWorkflow.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/comparisonReportPreflight.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/integration/suite/extensionHost.test.ts`

## Evidence Files

- `tests/unit/explicitComparePairWorkflow.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/comparisonReportPreflight.test.ts`
- `tests/unit/comparisonReportAction.test.ts`

## Change Guidance

- Keep pair selection explicit and reviewable.

## TestID

[[TEST-133]]
