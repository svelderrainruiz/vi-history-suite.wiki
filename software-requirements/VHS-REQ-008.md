# VHS-REQ-008: Bounded Commit Queries

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

Git History Eligibility

## Statement

The Git adapter shall use bounded commit queries when determining
minimum history eligibility for the selected file.

## Acceptance Criteria

- Selected-file eligibility can be established by querying at most two commit
  hashes for that file.
- File history queries normalize relative Git paths.
- Rename following remains best effort and scoped to single-file history.

## Agent Work Scope

- Change `gitCli` and history model tests when changing history query shape.

## Implementation References

- `src/git/gitCli.ts`
- `src/services/viHistoryModel.ts`

## Verification References

- `tests/unit/gitCli.test.ts`
- `tests/unit/viHistoryService.test.ts`
- `tests/unit/viHistoryModel.test.ts`

## Evidence Files

- `tests/unit/gitCli.test.ts`
- `tests/unit/viHistoryModel.test.ts`

## Change Guidance

- Keep minimum eligibility reads scoped to the requested file rather than
  introducing repository-wide VI scans.

## TestID

[[TEST-008]]
