# VHS-REQ-659: Single-VI Interactive Preview Rendering

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

The extension shall let a reviewer preview a single LabVIEW VI ("G
code") as a self-contained HTML document rendered by NI's
`PrintToSingleFileHtml` custom LabVIEWCLI operation (vendored under
`resources/labview-cli-operations/PrintToSingleFileHtml`, sourced from
ni/labview-for-containers), so a selected VI revision can be inspected without
a second revision to compare against. The preview reuses the configured
comparison runtime (host-native or LabVIEW container); the command-plan layer
specified here builds the host and Linux-container invocations and is the
first landed slice of the preview capability.

## Acceptance Criteria

The full text is in [[VHS-REQ-659-Acceptance-Criteria]]: this page would exceed the wiki page budget of 16384 bytes.

## Agent Work Scope

- Keep the command-plan builders pure and dependency-free so they stay
  deterministically unit-testable without a LabVIEW runtime. Reuse the
  `ComparisonCommandPlan` shape and the existing container runtime conventions
  (workspace mount, temp roots, `-350000` retry) rather than introducing a new
  execution transport. Do not change `CreateComparisonReport` behavior. The
  on-disk render stages the VI's dependency source tree, caches renders by
  staged-file identity, and reuses a warm container session so only the first
  render is slow. A history-panel per-revision preview
  (`materializeRevisionViTree`) stages any revision's VI tree from git and
  reuses the same editor, warm session, and cache. Dependency staging prefers
  the enclosing LabVIEW project (`.lvproj`) tree so dependencies outside the
  VI's containing directory resolve, with a guarded step-down to the
  containing-directory tree and then single-file staging. The Windows
  container renders per invocation through `renderViPreviewForFile` (the warm
  session and background cache warmer stay Linux-container-only); keep the
  Windows transport mirroring the comparison Windows-container recipe rather
  than introducing a new one.

## Implementation References

- `package.json`
- `src/reporting/viPreview/viPreviewCommandPlan.ts`
- `src/reporting/viPreview/viPreviewCacheInspection.ts`
- `src/reporting/viPreview/viPreviewExecution.ts`
- `src/reporting/viPreview/viPreviewFileRender.ts`
- `src/reporting/viPreview/viPreviewStaging.ts`
- `src/reporting/viPreview/viPreviewCache.ts`
- `src/reporting/viPreview/viPreviewCacheWarmer.ts`
- `src/reporting/viPreview/viPreviewRuntimeAdapter.ts`
- `src/reporting/viPreview/viPreviewWebview.ts`
- `src/reporting/viPreview/viPreviewRenderSource.ts`
- `src/reporting/viPreview/viPreviewFramesModel.ts`
- `src/reporting/viPreview/viPreviewFramesViewer.ts`
- `src/reporting/viPreview/viPreviewFlatFrames.ts`
- `src/reporting/viPreview/viPreviewRenderMode.ts`
- `src/ui/viPreviewEditor.ts`
- `src/ui/viPreviewRenderHost.ts`
- `src/ui/viPreviewCacheWarmerService.ts`
- `src/ui/viPreviewContainerSession.ts`
- `src/ui/viPreviewSessionManager.ts`
- `src/git/revisionViTree.ts`
- `src/reporting/viPreview/viPreviewSessionRuntime.ts`
- `src/reporting/viPreview/viPreviewVerification.ts`
- `src/tooling/viPreviewVerifyCli.ts`
- `src/tooling/viPreviewDiagnostics.ts`
- `resources/labview-cli-operations/PrintToSingleFileHtml/PrintToSingleFileHtml.lvclass`

## Verification References

- `tests/unit/packageManifest.test.ts`
- `tests/unit/viPreviewEditor.test.ts`
- `tests/unit/viPreviewCommandPlan.test.ts`
- `tests/unit/viPreviewCacheInspection.test.ts`
- `tests/unit/viPreviewExecution.test.ts`
- `tests/unit/viPreviewFileRender.test.ts`
- `tests/unit/viPreviewStaging.test.ts`
- `tests/unit/viPreviewCache.test.ts`
- `tests/unit/viPreviewCacheWarmer.test.ts`
- `tests/unit/viPreviewRuntimeAdapter.test.ts`
- `tests/unit/viPreviewWebview.test.ts`
- `tests/unit/viPreviewRenderSource.test.ts`
- `tests/unit/viPreviewFramesModel.test.ts`
- `tests/unit/viPreviewFramesViewer.test.ts`
- `tests/unit/viPreviewFlatFrames.test.ts`
- `tests/unit/viPreviewRenderMode.test.ts`
- `tests/unit/viPreviewSessionManager.test.ts`
- `tests/unit/viPreviewSessionRuntime.test.ts`
- `tests/unit/viPreviewVerification.test.ts`
- `tests/unit/viPreviewVerifyCli.test.ts`
- `tests/unit/viPreviewDiagnostics.test.ts`
- `tests/unit/revisionViTree.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/viPreviewEditor.test.ts`
- `tests/unit/viPreviewCache.test.ts`
- `tests/unit/viPreviewRuntimeAdapter.test.ts`
- `tests/unit/viPreviewWebview.test.ts`
- `tests/unit/viPreviewRenderSource.test.ts`
- `tests/unit/viPreviewFramesViewer.test.ts`
- `tests/unit/viPreviewSessionManager.test.ts`
- `tests/unit/viPreviewSessionRuntime.test.ts`
- 12 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- The renderer is NI's `PrintToSingleFileHtml` operation (from
  ni/labview-for-containers); it renders headless on the LabVIEW Linux
  container without the Web Services (`wsapi`) image-to-PNG dependency that
  blocks the alternative gpreview renderer. Keep the vendored operation folder
  intact and pointed at by `-AdditionalOperationDirectory` (the parent of the
  `PrintToSingleFileHtml/` class folder). Keep the container `-VI` /
  `-OutputPath` rewriting and the single-attempt (single-cycle, no cold-launch
  retry) run in lockstep with the comparison runtime so the two share launch
  behavior.
- The Windows-container transport mirrors the comparison Windows recipe
  (host PowerShell -> `docker run ... powershell -EncodedCommand`, INI connect-
  timeout hardening, optional LabVIEW pre-launch, single-attempt run with no
  cold-launch retry).
  Keep `buildWindowsContainerViPreviewCommandPlan` aligned with
  `buildWindowsContainerLabviewCliScript`/`buildWindowsContainerCommandPlan`
  so both Windows paths share cold-launch behavior; the Windows LabVIEW
  container uses backslash workspace paths and `-Headless`.

## TestID

[[TEST-659]]
