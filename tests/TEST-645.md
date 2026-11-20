# TEST-645: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportExecutionPlan.test.ts tests/unit/runtimeReportPanel.test.ts tests/unit/comparisonReportOptionSelection.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-645.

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
- `tests/unit/runtimeReportPanel.test.ts` › VI Preview toggle (VHS-REQ-659) › hides the VI Preview toggle when Docker is not the effective runtime
- `tests/unit/runtimeReportPanel.test.ts` › VI Preview toggle (VHS-REQ-659) › renders the VI Preview toggle checked when enabled on Docker
- `tests/unit/runtimeReportPanel.test.ts` › VI Preview toggle (VHS-REQ-659) › renders the VI Preview toggle unchecked when disabled on Docker
- `tests/unit/runtimeReportPanel.test.ts` › REPORT_OPTION_DESCRIPTORS (VHS-REQ-645.2) › maps the five difference filters to their ignore settings and CLI flags
- `tests/unit/runtimeReportPanel.test.ts` › deriveReportIncludeFlags (VHS-REQ-645.5) › treats an absent or false ignore flag as included (checked)
- `tests/unit/runtimeReportPanel.test.ts` › deriveReportIncludeFlags (VHS-REQ-645.5) › inverts a true ignore flag to a deselected (unchecked) include flag
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders the title, active provider, and the selected provider marker
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › hides the container section when it is not visible (VHS-REQ-651.4)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › shows the container section with a discover affordance when visible (VHS-REQ-651.1)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders discovered container versions as a select with the current tag selected (VHS-REQ-651.1)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › escapes panel values and neutralizes inline script boundaries (VHS-REQ-017.6)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › reflects the include flags as checkbox state (deselected = unchecked) (VHS-REQ-645.5)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders the fixed single-file format note and no format selector (VHS-REQ-645.5, #545)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders only an untrusted banner without interactive sections when untrusted
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › surfaces a no-detection banner when detection has not completed (VHS-REQ-620.5)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml advanced runtime section (VHS-REQ-620.8) › renders the CLI connect-timeout number input with the current value and bounds
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml advanced runtime section (VHS-REQ-620.8) › reflects the current persisted timeout value in the input
- `tests/unit/comparisonReportOptionSelection.test.ts` › applyComparisonReportOptionSelection (VHS-REQ-645.5) › writes ignore=true when an include checkbox is deselected
- `tests/unit/comparisonReportOptionSelection.test.ts` › applyComparisonReportOptionSelection (VHS-REQ-645.5) › writes ignore=false when an include checkbox is selected
