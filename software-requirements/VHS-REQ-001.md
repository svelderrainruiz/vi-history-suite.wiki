# VHS-REQ-001: VI Content Signature Detection

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Detection

## Statement

The extension shall detect candidate LabVIEW VI files by reading
bytes 8 through 11 and accepting the `LVIN` or `LVCC` signatures.

## Acceptance Criteria

- Positive fixtures with either signature classify as LabVIEW VI candidates.
- Negative fixtures without either signature do not classify as candidates.
- Detection behavior is independent of the file path extension.

## Agent Work Scope

- Change `src/domain/viMagicCore.ts`, `src/domain/viMagic.ts`, and related
  unit tests when changing signature logic.

## Implementation References

- `src/domain/viMagicCore.ts`
- `src/domain/viMagic.ts`

## Verification References

- `tests/unit/viMagic.test.ts`
- `tests/unit/viMagicWrapper.test.ts`

## Evidence Files

- `tests/unit/viMagic.test.ts`
- `tests/unit/viMagicWrapper.test.ts`

## Change Guidance

- Do not replace content detection with extension-only detection.

## TestID

[[TEST-001]]
