# VHS-REQ-083: Lean Activation Without Indexing Side Effects

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Extension Manifest

## Statement

The extension shall activate lightly through `onStartupFinished`
and its contributed commands without eager repository indexing side effects.

## Acceptance Criteria

- The manifest's only explicit activation event is `onStartupFinished`; it
  does not use the eager `*` startup activation.
- VS Code infers `onCommand` activation from `contributes.commands`, so the
  public commands are not listed redundantly in `activationEvents`.
- Lazy activation does not create indexing side effects before command use.

## Agent Work Scope

- Change activation events and lazy side-effect tests together.

## Implementation References

- `package.json`
- `src/extension.ts`

## Verification References

- `tests/unit/packageManifest.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Evidence Files

- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Do not add broad activation events (such as `*` or unfiltered language or
  view events) without a requirement update.

## TestID

[[TEST-083]]
