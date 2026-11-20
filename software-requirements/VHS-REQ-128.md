# VHS-REQ-128: Revision Blob VI Verification

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

Comparison preflight shall verify both selected revision blobs are
content-detected LabVIEW VI files before reporting the pair as ready.

## Acceptance Criteria

- Left and right revision blobs are checked independently.
- Non-VI or unreadable blobs block readiness.
- Blocked readiness includes side-specific reason details.

## Agent Work Scope

- Change preflight VI checks and report tests together.

## Implementation References

- `src/reporting/comparisonReportPreflight.ts`
- `src/domain/viMagicCore.ts`

## Verification References

- `tests/unit/comparisonReportPreflight.test.ts`

## Evidence Files

- `tests/unit/comparisonReportPreflight.test.ts`

## Change Guidance

- Do not invoke external comparison tooling before content checks pass.

## TestID

[[TEST-128]]
