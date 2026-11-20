# VHS-REQ-082: Primary Command Identifier

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Extension Manifest

## Statement

The primary command shall remain registered as
`labviewViHistory.open`.

## Acceptance Criteria

- The manifest contributes the command.
- Activation is command-driven for this command.
- The extension registers the corresponding runtime handler.

## Agent Work Scope

- Change manifest, extension activation, and integration tests together if the
  command identifier changes.

## Implementation References

- `package.json`
- `src/extension.ts`

## Verification References

- `tests/unit/packageManifest.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/integration/suite/extensionHost.test.ts`

## Evidence Files

- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Treat command IDs as public extension API.

## TestID

[[TEST-082]]
