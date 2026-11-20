# VHS-REQ-084: Limited Untrusted Workspace Capability

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

Extension Manifest

## Statement

The manifest shall declare limited untrusted-workspace support and
restrict external runtime configuration in untrusted workspaces.

## Acceptance Criteria

- The manifest declares limited untrusted workspace support.
- Runtime provider, LabVIEW version, and bitness settings are restricted.
- The description explains disabled selected-file history evaluation and
  comparison execution.

## Agent Work Scope

- Change untrusted-workspace manifest capability only with matching runtime
  safety behavior.

## Implementation References

- `package.json`

## Verification References

- `tests/unit/packageManifest.test.ts`

## Evidence Files

- None: reason code generic-evidence-only, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep manifest capability claims aligned with runtime behavior.

## TestID

[[TEST-084]]
