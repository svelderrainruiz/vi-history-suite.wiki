# VHS-REQ-016: History Webview Panel

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

History Panel

## Statement

The VI History command shall open a webview panel for an eligible
selected file.

## Acceptance Criteria

- No selected resource produces an informational message.
- Ineligible files produce a factual informational message stating the reason
  (unrecognized file format, no Git history, or insufficient commits) and a
  next action.
- Untrusted workspaces produce a factual warning message with available
  alternatives.
- Files outside Git repositories produce a factual error message with next
  steps.
- Eligible files open a webview panel with review content.

## Agent Work Scope

- Change command orchestration, history service loading, and integration tests
  together.

## Implementation References

- `src/commands/openViHistoryCommand.ts`
- `src/ui/historyPanel.ts`
- `src/services/viHistoryService.ts`

## Verification References

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/integration/suite/extensionHost.test.ts`
- `tests/unit/viHistoryService.test.ts`

## Evidence Files

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryService.test.ts`

## Change Guidance

- Keep user-facing stops explicit instead of silent.
- Blocked or empty states must include factual reasons and next actions.

## TestID

[[TEST-016]]
