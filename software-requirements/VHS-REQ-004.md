# VHS-REQ-004: Explorer And Editor Menu Contributions

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Extension Manifest

## Statement

The extension shall contribute the `VI History` command to both
Explorer context and editor title context menus for trusted LabVIEW-like files.

## Acceptance Criteria

- Explorer context contributes `labviewViHistory.open`.
- Editor title context contributes `labviewViHistory.open`.
- Menu visibility requires a trusted workspace.

## Agent Work Scope

- Change menu entries and manifest tests together.

## Implementation References

- `package.json`

## Verification References

- `tests/unit/packageManifest.test.ts`

## Evidence Files

- None: reason code generic-evidence-only, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Runtime eligibility must remain stricter than these visible menu hints.

## TestID

[[TEST-004]]
