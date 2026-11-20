# TEST-623

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportExecutionPlan.test.ts tests/unit/comparisonReportRuntimeExecution.test.ts tests/unit/localRuntimeSettingsCli.test.ts tests/unit/runWindowsRuntimeMatrixScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-156 and VHS-REQ-623.

- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › blocks with preflight reason when preflight is not ready
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › blocks with runtime reason when runtime selection is blocked
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › blocks unsupported runtime providers
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › builds ready labview-cli execution plans (VHS-REQ-640.1)
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › VHS-REQ-645.3: defaults to single-file HTML with no suppression filters when no options are given
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › VHS-REQ-645.2: applies all difference-suppression filters and keeps the fixed single-file format
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › VHS-REQ-645.2: emits only the enabled suppression filters and keeps the single-file default format
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › adds headless mode for container providers and LV_RTE_HEADLESS win32 fallback (VHS-REQ-156.3, VHS-REQ-640.1)
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › runs linux host-native LabVIEWCLI invocations headless by default (VHS-REQ-156.1)
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › keeps linux host-native headless even with LV_RTE_LINUX_HEADLESS=0 (no opt-out) (VHS-REQ-156.1)
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › keeps the linux-container provider headless regardless of LV_RTE_LINUX_HEADLESS (VHS-REQ-156.2, VHS-REQ-640.1)
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › blocks labview-cli plans when selection is incomplete
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › builds ready lvcompare execution plans and blocks incomplete selections
- `tests/unit/comparisonReportExecutionPlan.test.ts` › buildComparisonReportExecutionPlan › blocks when no supported runtime engine is selected
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › emits LogToConsole FALSE when logToConsole is explicitly false
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › omits -c and -o when createOutputDirectory and overwrite are false
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › appends -LabVIEWPath, -PortNumber, and -description when provided
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › omits -PortNumber for a zero or non-integer port and blank optional strings
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › throws when a required VI path is empty
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › buildComparisonReportFilename composes report-type and filename
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › buildLvComparePlan includes -lvpath only when a labviewPath is supplied
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › buildStagedRevisionPlan labels sides and nests staged VIs at repo-relative depth
- `tests/unit/comparisonReportExecutionPlan.test.ts` › comparisonReportPlan builders (direct option branches) › buildStagedRevisionPlan falls back to flat, bare-side labels for missing/unsafe inputs
- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/localRuntimeSettingsCli.test.ts`
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`
