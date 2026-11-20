# VHS-REQ-013: Selected-File Menu Entry And Eligibility Gate

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Menu Gating

## Statement

Explorer and editor menu hints shall remain broad while the
command validates the selected file's actual VI History eligibility at
invocation time.

## Acceptance Criteria

- The manifest may expose VI History for trusted files with LabVIEW-related
  extensions without requiring a repository-wide eligibility index.
- Invoking the command on a non-eligible selected file fails closed with a
  factual reason and next action.
- Runtime eligibility is stricter than menu visibility hints.

## Agent Work Scope

- Change package menu expectations and command ineligibility behavior
  together.

## Implementation References

- `src/commands/openViHistoryCommand.ts`
- `package.json`

## Verification References

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/packageManifest.test.ts`

## Evidence Files

- `tests/unit/openViHistoryCommand.test.ts`

## Change Guidance

- Keep command-time validation conservative even when manifest menu hints stay
  intentionally broad.

## TestID

[[TEST-013]]
