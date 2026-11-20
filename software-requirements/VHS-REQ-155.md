# VHS-REQ-155: Comparison Runtime Discovery Diagnostics

## Status

Active

## Parent

VHS-SYS-REQ-007

## Area

Runtime Discovery

## Statement

The comparison runtime resolver shall retain actionable diagnostic
notes when report generation is blocked because the LabVIEW runtime,
LabVIEWCLI, or comparison tooling is missing or unsupported.

## Acceptance Criteria

- Runtime selection records the requested provider, version, and bitness.
- Missing local tools produce corrective notes instead of silent fallback.
- Runtime doctor summaries are available to user-facing comparison flows.
- Blocked runtime outcomes retain requested provider, requested LabVIEW version,
  requested bitness, selected provider or unavailable, blocked reason, checked
  facts, provider decisions, and actionable next step.
- Compare preflight and retained report packet surfaces preserve the runtime
  doctor facts instead of replacing them with generic runtime-blocked text.
- Explicit user-selected runtime facts do not silently fall back to another
  provider, version, or bitness.

## Agent Work Scope

- Change runtime locator, runtime doctor, and comparison action behavior
  together when changing discovery or diagnostic rules.

## Implementation References

- `src/reporting/comparisonRuntimeLocator.ts`
- `src/reporting/comparisonRuntimeDoctor.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/reporting/comparisonReportPacket.ts`

## Verification References

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `manual:runtime-discovery-missing-tool-check`

## Evidence Files

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportAction.test.ts`

## Change Guidance

- Keep runtime diagnostics factual and provider-specific.

## TestID

[[TEST-155]]
