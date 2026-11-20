# VHS-REQ-003: Optional Strict RSRC Header

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Detection

## Statement

The extension shall support an optional strict mode that requires
the leading `RSRC` header bytes in addition to the offset-8 VI signature.

## Acceptance Criteria

- Strict mode rejects a buffer with only the offset-8 signature.
- Non-strict mode preserves the default signature behavior.
- The package manifest exposes the strict header setting.

## Agent Work Scope

- Change the VI magic core and package configuration together when changing
  strict detection behavior.

## Implementation References

- `src/domain/viMagicCore.ts`
- `package.json`

## Verification References

- `tests/unit/viMagic.test.ts`
- `tests/unit/packageManifest.test.ts`

## Evidence Files

- `tests/unit/viMagic.test.ts`

## Change Guidance

- Keep strict mode opt-in unless a separate requirement changes the default.

## TestID

[[TEST-003]]
