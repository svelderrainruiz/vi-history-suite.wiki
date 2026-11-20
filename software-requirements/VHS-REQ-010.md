# VHS-REQ-010: Minimal Local Probe Reads

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Detection

## Statement

The extension shall read only the bytes required for signature
probing when evaluating local file URIs.

## Acceptance Criteria

- Local file probing reads no more than the minimum detection header length.
- Probe failures fail closed without classifying the file as a VI.

## Agent Work Scope

- Change local file probe behavior in `viFile` and wrapper tests.

## Implementation References

- `src/domain/viFile.ts`
- `src/domain/viMagic.ts`

## Verification References

- `tests/unit/viFile.test.ts`
- `tests/unit/viMagicWrapper.test.ts`

## Evidence Files

- `tests/unit/viFile.test.ts`

## Change Guidance

- Keep indexing I/O bounded for large repositories.

## TestID

[[TEST-010]]
