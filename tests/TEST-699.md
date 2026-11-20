# TEST-699: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonPreviewPipeline.test.ts tests/unit/comparisonPreviewPipelineIntegration.test.ts tests/unit/stagedViPreviewValidatorFactory.test.ts tests/unit/windowsContainerViCompareWorkflow.test.ts tests/unit/linuxContainerViCompareWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-699.

- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › runs staging, preview-left, preview-right, validation, comparison, then unstaging in one pass
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › treats an idempotent already-staged re-run as a valid staging outcome (VHS-REQ-699.5)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › rejects at VALIDATION and skips the comparison when the left preview fails (VHS-REQ-699.2)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › rejects at VALIDATION and names the right side when the right preview fails (VHS-REQ-699.2)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › fails closed at STAGING, skipping previews and the comparison (VHS-REQ-699.5)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › surfaces a genuine comparison failure after both previews render (VHS-REQ-699.1)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › always runs UNSTAGING with its diagnostic status, even on a genuine comparison failure (VHS-REQ-699.6)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › converts an UNSTAGING throw into a failed status without masking the comparison result (VHS-REQ-699.6)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › quiesces the runtime once after VALIDATION admits and before COMPARISON runs (VHS-REQ-699.10)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › never quiesces the runtime when VALIDATION rejects and the comparison is skipped (VHS-REQ-699.10)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › lets COMPARISON proceed when the quiesce boundary throws, never masking the compare outcome (VHS-REQ-699.10)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › meters every executed state with the shared cycle meter, recording inter-state latency (VHS-REQ-699.3)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › leaves the skipped comparison unmetered but still meters staging/previews/unstaging (VHS-REQ-699.2)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline (VHS-REQ-699.1) › runs purely through injected boundaries and never reads the preview cache in this pass (VHS-REQ-699.4)
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline fallback + guard branches (VHS-REQ-699) › defaults the staging failure reason when a failed staging result carries none
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline fallback + guard branches (VHS-REQ-699) › defaults each preview failure reason when a render fails without one
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline fallback + guard branches (VHS-REQ-699) › defaults the comparison failure reason when the comparison fails without one
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline fallback + guard branches (VHS-REQ-699) › coerces a non-Error unstaging throw into a string failure reason
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline fallback + guard branches (VHS-REQ-699) › swallows a rejected pre-comparison quiesce hook and still runs the comparison
- `tests/unit/comparisonPreviewPipeline.test.ts` › runComparisonPreviewPipeline fallback + guard branches (VHS-REQ-699) › attempts idempotent cleanup and rethrows when a boundary throws (safety net)
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › maps a clean pass to six ordered state records with timing
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › marks a preview-validation rejection, naming the side, and skips the comparison
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › does not classify a staging failure as a preview-validation failure
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › does not classify a genuine comparison failure as a preview-validation failure
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › carries the UNSTAGING diagnostic status and reason into its evidence record
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › carries the actual removed/retained staged artifacts into the UNSTAGING record
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › omits empty removed/retained arrays from the UNSTAGING record
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration › omits interCycleGapMs from the first (staging) state record
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration record mappers (untimed / no-gap branches) › omits durationMs and interCycleGapMs from a cycle record with no timing
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration record mappers (untimed / no-gap branches) › retains durationMs but omits interCycleGapMs when a cycle carries duration without a gap
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration record mappers (untimed / no-gap branches) › omits timing from a staging record with no cycle
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration record mappers (untimed / no-gap branches) › retains both durationMs and interCycleGapMs when a staging cycle carries a gap
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration record mappers (untimed / no-gap branches) › omits timing from an unstaging record with no cycle
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts` › comparisonPreviewPipelineIntegration record mappers (untimed / no-gap branches) › retains durationMs but omits interCycleGapMs when an unstaging cycle has no gap
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › classifyStagedPreviewRender › treats a rendered preview as a passed gate carrying the html
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › classifyStagedPreviewRender › treats a blocked preview (unavailable runtime) as a passed gate, not a failure
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › classifyStagedPreviewRender › treats a failed preview as a failed gate carrying the reason
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › classifyStagedPreviewRender › defaults the failure reason to preview-render-failed when the render omits one
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildStagedViPreviewValidator › renders via the injected override and classifies the result
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildStagedViPreviewValidator › classifies an injected render failure as a failed gate
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildStagedViPreviewValidator › passes the gate without rendering when no preview runtime is available
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › resolves the staging base to the materialized tree root when known
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › omits the staging-base resolver when no tree root is known
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › resolves the staging base to the RIGHT tree root for the selected-side VI (VHS-REQ-624)
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › falls back to the right tree root when the VI path matches neither staged side
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › falls back to the left tree root when neither side matches and no right tree exists
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › enumerates only LabVIEW source files with sizes, and cleans up
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › returns an empty source list when the directory cannot be read
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › pathExists reports true for an existing file and false otherwise
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › creates a fresh workspace directory under the OS temp root
- `tests/unit/stagedViPreviewValidatorFactory.test.ts` › buildNodeViPreviewRenderDeps › skips a source-named entry that is a directory, not a file
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › is manual-only and cannot run on pull requests, pushes, or schedules
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › runs on a GitHub-HOSTED pinned Windows runner (windows-2022), not latest or self-hosted
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › ensures the Docker daemon is running before container use
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › declares read-only permissions and refuses Marketplace tokens
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › drives the VHS-REQ-699 windows-container pipeline driver
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › clones the fixture repository so the compare has real revisions
- `tests/unit/windowsContainerViCompareWorkflow.test.ts` › Windows container VI compare (hosted) workflow (VHS-REQ-699.8) › captures a signal without failing by default and always uploads evidence
- `tests/unit/linuxContainerViCompareWorkflow.test.ts` › Linux container VI compare (hosted) workflow (VHS-REQ-699.9) › is manual-only and cannot run on pull requests, pushes, or schedules
- `tests/unit/linuxContainerViCompareWorkflow.test.ts` › Linux container VI compare (hosted) workflow (VHS-REQ-699.9) › runs on a pinned GitHub-hosted Ubuntu runner (ubuntu-24.04), not latest
- `tests/unit/linuxContainerViCompareWorkflow.test.ts` › Linux container VI compare (hosted) workflow (VHS-REQ-699.9) › declares read-only permissions and refuses Marketplace tokens
- `tests/unit/linuxContainerViCompareWorkflow.test.ts` › Linux container VI compare (hosted) workflow (VHS-REQ-699.9) › drives the SAME linux-container pipeline driver a local docker run uses (parity)
- `tests/unit/linuxContainerViCompareWorkflow.test.ts` › Linux container VI compare (hosted) workflow (VHS-REQ-699.9) › clones the fixture repository so the compare has real revisions
- `tests/unit/linuxContainerViCompareWorkflow.test.ts` › Linux container VI compare (hosted) workflow (VHS-REQ-699.9) › captures a signal without failing by default and always uploads evidence
