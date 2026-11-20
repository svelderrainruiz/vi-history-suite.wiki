# VHS-REQ-007: NUL-Safe Git Path Parsing

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Git History Eligibility

## Statement

The Git adapter shall parse NUL-delimited Git path output safely
whenever Git commands return path lists.

## Acceptance Criteria

- Paths containing spaces are parsed correctly.
- Empty trailing records are ignored.
- Enumeration errors fail closed at the caller boundary.

## Agent Work Scope

- Change Git CLI parsing and Git adapter tests when altering path-list
  parsing.

## Implementation References

- `src/git/gitCli.ts`

## Verification References

- `tests/unit/gitCli.test.ts`

## Evidence Files

- `tests/unit/gitCli.test.ts`

## Change Guidance

- Do not switch to newline parsing for Git path lists, and do not treat this
  parsing requirement as permission to scan every VI before opening one
  selected file.

## TestID

[[TEST-007]]
