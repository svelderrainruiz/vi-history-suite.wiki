# VHS-REQ-061: Most-Specific Git Repository Resolution

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Git History Eligibility

## Statement

When multiple Git repositories can match a target path, the
service shall select the most specific matching repository root.

## Acceptance Criteria

- Nested repositories resolve to the nearest matching root.
- The service falls back to CLI root discovery when the Git API cannot match.

## Agent Work Scope

- Change repository resolution in `viHistoryService` and corresponding unit
  tests.

## Implementation References

- `src/services/viHistoryService.ts`
- `src/git/gitCli.ts`
- `src/git/gitApi.ts`

## Verification References

- `tests/unit/viHistoryService.test.ts`
- `tests/unit/gitApi.test.ts`

## Evidence Files

- `tests/unit/viHistoryService.test.ts`

## Change Guidance

- Keep Git API and CLI fallback behavior aligned.

## TestID

[[TEST-061]]
