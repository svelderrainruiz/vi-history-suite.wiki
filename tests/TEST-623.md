# TEST-623

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportExecutionPlan.test.ts tests/unit/comparisonReportRuntimeExecution.test.ts tests/unit/localRuntimeSettingsCli.test.ts tests/unit/runWindowsRuntimeMatrixScript.test.ts tests/unit/requirementsDocs.test.ts`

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
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › restores the active requirements package
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps active SRS requirements and RTM rows on the same ID set (VHS-REQ-601.2)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps active SRS requirement blocks agent-targetable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps RTM implementation and verification references resolvable (VHS-REQ-601.11)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps every requirements CSV row aligned to its header column count (VHS-REQ-601)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps requirements cross-references resolvable (VHS-REQ-601)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps historical IDs discoverable through the ID index (VHS-REQ-601.3)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › does not reintroduce retired authority or release-control claims into active requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the core implementation areas represented as agent targets
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps lightweight hosted CI traceability and docs link gating documented (VHS-REQ-597.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps coverage intelligence traceable for VHS-REQ-613
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the coverage floor ratchet at or above the initial baseline (VHS-REQ-613.6)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps coverage instrumentation scoped to product code and requirement-supporting scripts (VHS-REQ-613.5)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps VS Code test harness architecture traceable for VHS-REQ-614 (VHS-REQ-614.3, VHS-REQ-614.4)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps Definition-of-Done operating requirement traceable for VHS-REQ-615 (VHS-REQ-615.2, VHS-REQ-615.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps command and history flow coverage mapped to existing requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps comparison orchestration coverage mapped to active comparison requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps dependency maintenance automation targetable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps trusted maintainer evidence contract traceable for VHS-REQ-598
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps diagnostic test VSIX distribution traceable for VHS-REQ-608
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps governed branch promotion and Marketplace release automation traceable (VHS-REQ-609.11)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps dashboard aggregate review traceable for VHS-REQ-610
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps installed bundled documentation traceable for VHS-REQ-611
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps installed runtime settings CLI preparation traceable for VHS-REQ-612
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the LabVIEW CLI open gate traceable for VHS-REQ-627
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps pre-panel runtime open-gate wiring traceable for VHS-REQ-631 and VHS-REQ-634
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps onboarding feedback traceable to source evaluation and Marketplace metadata
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps VI Preview custom-editor contribution traceable for VHS-REQ-659 (VHS-REQ-659.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the requirement-targeted issue template aligned with the agent contract (VHS-REQ-601.4, VHS-REQ-601.5, VHS-REQ-601.6, VHS-REQ-601.7, VHS-REQ-601.8, VHS-REQ-601.9, VHS-REQ-601.10)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps agent customization contract surfaces synchronized
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps workspace customization files structurally aligned
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps customization frontmatter quality and safety defaults aligned
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps selected-file eligibility requirement wave traceable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps selected-file eligibility intake separated from runtime validation output (VHS-REQ-607.1, VHS-REQ-607.2, VHS-REQ-607.3, VHS-REQ-607.4, VHS-REQ-607.5)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps architecture evidence package traceable for standards review
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps traceability steward inventory traceable for VHS-REQ-601
