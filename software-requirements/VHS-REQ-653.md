# VHS-REQ-653: Concurrent LabVIEW Version Conflict Diagnostic

## Status

Active

## Parent

VHS-SYS-REQ-004

## Area

Runtime Settings

## Statement

When the comparison-report runtime detects a running LabVIEW
process whose major version (year) differs from the selected
`viHistorySuite.labviewVersion` while its bitness matches (a differing bitness
is already handled by [[VHS-REQ-621]]), the extension shall block the host-native
compare with a new `windows-host-version-conflict` runtime locator blocked
reason instead of admitting the running session under
`allowExistingWindowsHostRuntime`, because LabVIEW is singleton per bitness:
the selected version cannot start its own instance, so LabVIEWCLI would attach
to the already-running wrong-year session (which also listens on that install's
own VI Server port). This is the compare-time peer of the open-time
[[VHS-REQ-637]] version gate and a sibling of the compare-time [[VHS-REQ-621]] bitness
block. The resulting warning toast offers a `Pick Runtime Provider` action that
invokes `labviewViHistory.pickRuntimeProvider`.

## Acceptance Criteria

- `comparisonRuntimeLocator.locate()` infers the running LabVIEW year from the
  observed `LabVIEW.exe` path with the best-effort
  `inferLabviewYearFromExecutablePath` helper and short-circuits to
  `blockedReason='windows-host-version-conflict'` when that year is known,
  differs from the requested `viHistorySuite.labviewVersion`, the bitness is
  not a [[VHS-REQ-621]] conflict, and strict version+bitness selection is required.
- Year inference is best-effort: an unknown or unparseable running year is
  never treated as a conflict, so a matching-year session and an
  unknown-year session remain admitted under `allowExistingWindowsHostRuntime`
  with no regression of [[VHS-REQ-621]] or [[VHS-REQ-155]].
- The block defers to the [[VHS-REQ-621]] bitness conflict so the two never
  double-fire, and it is evaluated ahead of the generic
  `windows-host-runtime-surface-contaminated` arm.
- The locator retains `hostObservedLabviewVersion` (alongside
  `hostObservedLabviewBitness` and `hostObservedLabviewExecutablePath`) on the
  resulting `ComparisonRuntimeSelection` so the doctor can name the running
  year.
- `comparisonRuntimeDoctor` emits a next-action line that names the observed
  year and the selected year, references `viHistorySuite.labviewVersion`, and
  offers a Docker-backed x64 compare as one recovery option.
- The VS Code comparison-report command surfaces the
  `blockedReason='windows-host-version-conflict'` pre-launch block as a
  concise warning toast that names the running vs. selected LabVIEW year
  and steers to a single path — close the running LabVIEW, then click
  `Retry Compare` — with a `Retry Compare` action that re-runs the
  compare. The verbose provider message is suppressed for this reason
  and no comparison report webview is auto-opened (the blocked-evidence
  packet is still persisted; explicit `Export Comparison Report` still
  works), mirroring [[VHS-REQ-621]] and the concise Docker block toasts
  ([[VHS-REQ-642]]/643) (#530).
- The shared Windows runtime-conflict harness ([[VHS-REQ-622]]) exercises this
  block on real hardware through the `version-A` (host LabVIEW 2025 / selected
  2026) and `version-B` (host 2026 / selected 2025) scenarios at a shared
  bitness, asserting `runtimeBlockedReason='windows-host-version-conflict'` in
  the emitted proof JSON. The scenarios run only on the dispatch-only
  self-hosted maintainer runner and require both LabVIEW years installed at
  the scenario bitness.

## Agent Work Scope

- Reuse the existing `inferLabviewYearFromExecutablePath` seam, the
  `hostRuntimeConflictDetected` / `allowExistingWindowsHostRuntime` flow, the
  doctor blocked-reason switch, and the `Pick Runtime Provider` quick-pick. Do
  not add a new command or setting, do not mandate Docker, do not auto-switch
  `viHistorySuite.labviewVersion`, and do not change [[VHS-REQ-621]] or [[VHS-REQ-637]]
  behavior. Scope is Windows host-native LabVIEW CLI only.

## Implementation References

- `src/reporting/comparisonRuntimeLocator.ts`
- `src/reporting/comparisonRuntimeDoctor.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/commands/openViHistoryCommand.ts`
- `scripts/runWindowsRuntimeMatrix.js`
- `scripts/windows-runtime-matrix/Invoke-RuntimeMatrixSteadyState.ps1`
- `.github/workflows/windows-runtime-matrix.yml`

## Verification References

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`
- `manual:windows-runtime-matrix-version-conflict-dispatch`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`

## Change Guidance

- Keep year inference best-effort and never block on an unknown running year.
  Thread `hostObservedLabviewVersion` through any new `locate()` return site
  that carries the other observed-session facts, keep the block deferred to the
  [[VHS-REQ-621]] bitness conflict, and reuse the `Pick Runtime Provider` action
  rather than introducing a new bespoke command.

## TestID

[[TEST-621]], [[TEST-653]]
