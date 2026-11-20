# VHS-REQ-148: Retained Runtime Execution Evidence

## Status

Active

## Parent

VHS-SYS-REQ-007

## Area

Comparison Reports

## Statement

Runtime execution shall retain command outcome evidence including
exit code, duration, stdout, stderr, report presence, and failure reason.

## Acceptance Criteria

- Successful executions record produced report evidence.
- Failed executions retain factual failure evidence.
- Missing report output fails closed even when the process exits successfully.
- Failed and blocked comparisons render a compact evidence summary that
  humans and agents can read without digging through raw artifacts first.
- The compact summary includes outcome, failure/blocked reason, exit code,
  duration, report existence, artifact paths, and doctor summary lines.
- HTML rendering escapes all user-controlled or path-derived values.
- Comparison execution runs the LabVIEWCLI command exactly once as a single
  attempt (a single-cycle timed loop) and surfaces its result verbatim; there
  is no cold-launch (`-350000`) or headless-session-reset retry on any
  provider — host-native or container — so a VI Server connect race or
  headless-init failure is reported as a genuine failure rather than masked by a
  second attempt. The container in-script launch runs the CLI once as well (no
  in-script `-350000` retry loop).

## Agent Work Scope

- Change execution result shape, packet rendering, and runtime tests together.

## Implementation References

- `src/reporting/comparisonReportRuntimeExecution.ts`
- `src/reporting/comparisonReportPacket.ts`
- `src/reporting/comparisonReportExecutionPlan.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/reporting/comparisonRuntimeDoctor.ts`
- `src/reporting/diagnostics/diagnosticsRecorder.ts`
- `src/reporting/runtime/labviewCliIni.ts`

## Verification References

- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/diagnosticsRecorder.test.ts`
- `tests/unit/labviewCliIni.test.ts`
- `tests/unit/windowsContainerLabviewCliScript.test.ts`
- `tests/unit/linuxContainerLabviewCliScript.test.ts`

## Evidence Files

- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/diagnosticsRecorder.test.ts`
- `tests/unit/labviewCliIni.test.ts`
- `tests/unit/windowsContainerLabviewCliScript.test.ts`
- `tests/unit/linuxContainerLabviewCliScript.test.ts`

## Change Guidance

- Treat external tool execution as evidence-producing, not inherently
  trustworthy.

## TestID

[[TEST-148]]
