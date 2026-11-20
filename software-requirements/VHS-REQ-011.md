# VHS-REQ-011: Non-File URI Probe Fallback

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Detection

## Statement

The extension shall use VS Code workspace filesystem reads for
non-file URI schemes and truncate the probe to the minimum detection header.

## Acceptance Criteria

- Non-file URI reads use `workspace.fs.readFile`.
- The returned probe is truncated before signature evaluation.
- Read failures fail closed.

## Agent Work Scope

- Change URI wrapper behavior without bypassing VS Code filesystem APIs.

## Implementation References

- `src/domain/viMagic.ts`

## Verification References

- `tests/unit/viMagicWrapper.test.ts`

## Evidence Files

- `tests/unit/viMagicWrapper.test.ts`

## Change Guidance

- Preserve remote and virtual workspace compatibility.

## TestID

[[TEST-011]]
