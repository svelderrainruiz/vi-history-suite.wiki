# VHS-REQ-039: Copy Review Packet

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

History Panel

## Statement

The extension shall expose a command that copies a factual review
packet for the selected VI.

## Acceptance Criteria

- The extension contributes a `labviewViHistory.copyReviewPacket` Command
  Palette command that copies the review packet for the selected VI.
- The command writes plain text to the VS Code clipboard.
- The command applies the same workspace-trust and eligibility gates as opening
  the panel, surfacing a factual message when the selection is untrusted,
  unresolvable, or ineligible.

## Agent Work Scope

- Change command registration, review packet rendering, and their tests
  together.

## Implementation References

- `src/ui/historyPanel.ts`
- `src/commands/openViHistoryCommand.ts`
- `src/extension.ts`

## Verification References

- `tests/unit/historyReviewPacket.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/historyPanelTracker.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/integration/suite/extensionHost.test.ts`

## Evidence Files

- `tests/unit/historyReviewPacket.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/historyPanelTracker.test.ts`

## Change Guidance

- Keep copied review packets grounded in the same model the panel renders.

## TestID

[[TEST-039]]
