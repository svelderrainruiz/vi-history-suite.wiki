# VHS-REQ-699: Single-Pass Comparison Preview Pipeline

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

When a VI change is compared, a comparison of the two staged VI
revisions shall be produced as a single pass modeled as a linear state machine
over one staged left/right pair, with explicit typed states in order —
`STAGING` (idempotently materialize the left/right pair), `PREVIEW_LEFT` and
`PREVIEW_RIGHT` (single-cycle preview load-validation of each staged VI),
`VALIDATION` (admit or reject the comparison from the two preview outcomes),
`COMPARISON` (CreateComparisonReport), and `UNSTAGING` (idempotently clean up
the staged inputs) — where `VALIDATION` admits the `COMPARISON` cycle only when
both preview cycles loaded their staged VI, so a preview cycle that fails to
render (or a `STAGING` failure) rejects the comparison, skips it, and the pass
reaches the `FAILED` terminal with the load failure as the actionable signal
rather than a confusing comparison failure; `UNSTAGING` always runs
(finally-style) carrying a diagnostic status.

## Acceptance Criteria

- `runComparisonPreviewPipeline` runs the states in the fixed order `STAGING`,
  `PREVIEW_LEFT`, `PREVIEW_RIGHT`, `VALIDATION`, `COMPARISON`, `UNSTAGING`, tags
  each result with its `state`, threads the staged pair `STAGING` produced as
  the typed input to the preview and comparison states, and reports each
  state's outcome independently; when staging succeeds, both previews render,
  `VALIDATION` admits, and the comparison runs successfully, the pass reaches
  the `COMPLETE` terminal.
- `VALIDATION` is an explicit state that admits the comparison only when both
  preview cycles rendered; when either preview cycle fails to render the staged
  VI, `VALIDATION` rejects (naming the failing side), the `COMPARISON` cycle is
  skipped (`outcome` `skipped`, `failureReason`
  `staged-vi-preview-validation-failed`), the injected comparison runner is
  never invoked, and the pass reaches the `FAILED` terminal carrying that
  reason.
- A single shared `CycleMeter` measures each executed state for per-state
  duration, monotonic cycle index, and inter-state latency gap, and a skipped
  comparison cycle is left unmetered.
- Every boundary (the idempotent stage/unstage boundaries, the per-side preview
  renderer, the comparison runner, the cycle meter, and the
  `StagedPreviewCache`) is injected so the orchestrator is pure and
  unit-testable without a LabVIEW runtime or a filesystem, and the
  `StagedPreviewCache` interface is defined for a later cache-loading slice and
  is not read in this pass.
- `STAGING` is idempotent: a re-run with the same inputs reports
  `already-staged` (never a double-stage error), and a `STAGING` failure skips
  the preview and comparison states, rejects at `VALIDATION`, and reaches the
  `FAILED` terminal carrying the staging failure reason.
- `UNSTAGING` is idempotent and always runs (finally-style) even when staging,
  a preview, or the comparison failed; it receives how the pass ended and
  carries a diagnostic status (`removed` / `already-clean` / `partial` /
  `failed`). When wired into the live comparison it OWNS cleanup of the staged
  inputs: it removes the staged left/right VI files (and clears the materialized
  dependency tree) and enumerates the actual `removedPaths` and `retainedPaths`
  (the retained report and metadata) stat-verified at unstage time, so the
  evidence names the concrete artifacts. A cleanup throw is converted to a
  `failed` status without masking the comparison result, and the `UNSTAGING`
  status never changes the pass terminal.
- The pipeline is wired into the live comparison runtime execution across
  providers (always-on): each staged VI is preview-validated before the
  comparison cycle, the per-state evidence is retained on the runtime-execution
  record as `pipelineCycles`, and a preview-validation rejection surfaces the
  `staged-vi-preview-validation-failed` failure reason without invoking the
  comparison. A preview whose runtime is merely unavailable (blocked) passes the
  gate rather than failing it, so an unavailable validator never blocks a
  comparison that would otherwise run.
- A manual-dispatch hosted-CI workflow (`windows-container-vi-compare.yml`)
  exercises the pipeline against 64-bit LabVIEW on Windows via the
  windows-container provider on a GitHub-hosted, pinned Windows runner (not
  `windows-latest`, not self-hosted) — the x64 Windows combination the 32-bit
  Vagrant VM cannot cover — and always uploads a schema-tagged evidence
  artifact; the runtime step captures its outcome as evidence and stays green by
  default unless the dispatcher opts into failing on a runtime failure.
- A parity hosted-CI workflow (`linux-container-vi-compare.yml`) exercises the
  pipeline against 64-bit LabVIEW on Linux via the linux-container provider on a
  GitHub-hosted, pinned Ubuntu runner, driving the same
  `scripts/req699-linux-container-driver.cjs`, NI LabVIEW Linux image, and
  linux-container provider that a local Linux Docker run uses, so the hosted
  signal and the local docker-container run are directly comparable; it uploads
  a schema-tagged evidence artifact and stays green by default.
- Between `VALIDATION` admitting and the `COMPARISON` cycle running, the
  pipeline invokes an optional injected runtime-quiesce boundary exactly once
  (never when the comparison is skipped), so a host-native runtime can tear down
  the LabVIEW instance the two preview renders left alive before the comparison
  cold-launches — host-native LabVIEW is single-instance per bitness, so a
  surviving preview instance otherwise blocks the comparison from owning the VI
  Server port (`-350000` `labview-cli-connection-failed`). The boundary is
  injected only for the host-native win32 runtime (process-isolated container
  providers inject nothing and are unaffected), and a quiesce throw is swallowed
  so the comparison still runs and reports its own genuine outcome.

## Agent Work Scope

- Keep the pipeline a pure, dependency-injected orchestrator in
  `src/reporting/comparisonPreviewPipeline.ts` that composes the existing
  single-cycle preview and comparison execution paths through injected
  boundaries; do not add a LabVIEW or Docker dependency to the orchestrator,
  and do not perform preview cache lookups in this pass.

## Implementation References

- `src/reporting/comparisonPreviewPipeline.ts`
- `src/reporting/runtime/cycleMeter.ts`
- `src/reporting/comparisonPreviewPipelineIntegration.ts`
- `src/reporting/viPreview/stagedViPreviewValidatorFactory.ts`
- `.github/workflows/windows-container-vi-compare.yml`
- `.github/workflows/linux-container-vi-compare.yml`
- `scripts/req699-linux-container-driver.cjs`

## Verification References

- `tests/unit/comparisonPreviewPipeline.test.ts`
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts`
- `tests/unit/stagedViPreviewValidatorFactory.test.ts`
- `tests/unit/windowsContainerViCompareWorkflow.test.ts`
- `tests/unit/linuxContainerViCompareWorkflow.test.ts`

## Evidence Files

- `tests/unit/comparisonPreviewPipeline.test.ts`
- `tests/unit/comparisonPreviewPipelineIntegration.test.ts`
- `tests/unit/stagedViPreviewValidatorFactory.test.ts`
- `tests/unit/windowsContainerViCompareWorkflow.test.ts`
- `tests/unit/linuxContainerViCompareWorkflow.test.ts`

## Change Guidance

- Keep each iteration a single-cycle timed loop (exactly one LabVIEW
  invocation, no retry) and keep the short-circuit so a staged VI that fails
  its preview validation never reaches the CreateComparisonReport iteration.
  When wiring the deferred cache-loading slice, read the `StagedPreviewCache`
  before rendering so a cached preview replaces a live render iteration.

## TestID

[[TEST-699]]
