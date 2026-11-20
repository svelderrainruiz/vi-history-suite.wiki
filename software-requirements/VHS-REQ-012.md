# VHS-REQ-012: Workspace Trust Gate

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

Workspace Safety

## Statement

The extension shall gate selected-file VI History evaluation and
external process execution on VS Code workspace trust.

## Acceptance Criteria

- Invoking VI History in an untrusted workspace does not evaluate selected-file
  eligibility.
- Invoking VI History in an untrusted workspace stops with a warning.
- External comparison execution does not proceed from an untrusted workspace.
- Warning messages explain why VI History and comparison are disabled and what
  low-risk paths remain available.

## Agent Work Scope

- Change command and manifest trust behavior together.

## Implementation References

- `src/commands/openViHistoryCommand.ts`
- `package.json`

## Verification References

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/integration/suite/extensionHost.test.ts`

## Evidence Files

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Trust checks are safety boundaries, not convenience prompts.

## TestID

[[TEST-012]]
