# VHS-REQ-147: Staged Comparison Inputs

## Status

Active

## Parent

VHS-SYS-REQ-004

## Area

Comparison Reports

## Statement

Runtime execution shall stage selected revision blobs to stable
left/right input paths before launching comparison tooling.

## Acceptance Criteria

- Selected and base blobs are staged before execution.
- Staged filenames remain deterministic for the pair.
- File-move scenarios keep selected/base blob identity clear in retained evidence.
- Staging failures fail closed with a retained reason.
- Timed-out or failed executions reject stale generated reports with retained evidence that explains why.

## Agent Work Scope

- Change runtime execution staging and tests together.

## Implementation References

- `src/reporting/comparisonReportRuntimeExecution.ts`
- `src/reporting/comparisonReportPlan.ts`

## Verification References

- `tests/unit/comparisonReportRuntimeExecution.test.ts`

## Evidence Files

- `tests/unit/comparisonReportRuntimeExecution.test.ts`

## Change Guidance

- Keep external tool invocations decoupled from Git blob access.
- When the single-pass comparison-preview pipeline is wired ([[VHS-REQ-699]]), its
  `UNSTAGING` state owns cleanup of the staged inputs after the comparison —
  removing the staged left/right VI files and the materialized dependency tree,
  and enumerating the actual removed/retained artifacts — so the legacy
  retained-tree prune is skipped for that path (the staged pair is no longer
  kept as retained evidence; the retained report and metadata are).

## TestID

[[TEST-147]]
