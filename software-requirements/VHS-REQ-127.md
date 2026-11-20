# VHS-REQ-127: Revision Blob Specifiers

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

Comparison preflight shall derive revision blob specifiers as
`<revision>:<normalized-relative-path>` before staging or report generation.

## Acceptance Criteria

- Selected and base revision blobs use normalized relative Git paths.
- Missing revision identifiers fail closed.
- Paths with spaces or Windows-style separators normalize to repo-relative Git
  paths before blob reads.
- Preflight does not read the working-tree file in place of revision blobs.

## Agent Work Scope

- Change preflight planning and tests together.

## Implementation References

- `src/reporting/comparisonReportPreflight.ts`

## Verification References

- `tests/unit/comparisonReportPreflight.test.ts`

## Evidence Files

- `tests/unit/comparisonReportPreflight.test.ts`

## Change Guidance

- Preserve revision-specific comparison, not current-file comparison.
- The single-blob guarantee covers the selected VI only; staging the
  surrounding dependency tree is governed by [[VHS-REQ-624]].

## TestID

[[TEST-127]]
