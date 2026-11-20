# VHS-REQ-006: Tracked History Eligibility

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Git History Eligibility

## Statement

The selected target file shall be eligible for VI History only
when it is tracked in Git, content-detected as a VI, and has at least two
modifying commits.

## Acceptance Criteria

- The selected file is not eligible when Git cannot resolve it as tracked in
  the selected repository.
- The selected file is not eligible when fewer than two modifying commits are
  available for that file.
- Content detection is part of selected-file eligibility evaluation.

## Agent Work Scope

- Change shared history model, history service, command stops, and Git helper
  behavior together when selected-file eligibility rules change.

## Implementation References

- `src/commands/openViHistoryCommand.ts`
- `src/services/viHistoryModel.ts`
- `src/services/viHistoryService.ts`
- `src/git/gitCli.ts`

## Verification References

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/viHistoryService.test.ts`
- `tests/unit/gitCli.test.ts`

## Evidence Files

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/viHistoryService.test.ts`
- `tests/unit/gitCli.test.ts`

## Change Guidance

- Keep eligibility stricter than menu visibility hints.

## TestID

[[TEST-006]]
