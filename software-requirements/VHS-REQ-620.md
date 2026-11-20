# VHS-REQ-620: Reactive Runtime Provider Selection And Quick-Pick

## Status

Active

## Parent

VHS-SYS-REQ-004

## Area

Runtime Settings

## Statement

The extension shall keep the `VI History runtime` status bar label
and Runtime & Report Settings panel synchronized with persisted runtime and
container-image selection by sourcing the label from the user's complete and
satisfiable persisted runtime selection (`viHistorySuite.runtimeProvider`,
`viHistorySuite.labviewVersion`, `viHistorySuite.labviewBitness`), falling
back silently to the auto-detection recommendation otherwise, refreshing the
label immediately on `vscode.workspace.onDidChangeConfiguration`, opening the
status-bar-targeted `labviewViHistory.pickRuntimeProvider` panel to write or
clear the same settings keys at `ConfigurationTarget.Global`, naming the active
Docker container image as `Docker @ <tag>`, and rendering a warning label with
a conflict tooltip when the selected docker image platform conflicts with the
confirmed active Docker daemon container mode ([[VHS-REQ-650]]).

## Acceptance Criteria

- `selectActiveRuntime(detection, persisted)` honors a persisted selection
  only when it is complete and satisfiable per
  `isPersistedSelectionSatisfiable`: a host selection requires
  `runtimeProvider`, `labviewVersion`, and `labviewBitness`, while a docker
  selection is LabVIEW-agnostic and complete with `runtimeProvider` alone
  ([[VHS-REQ-657]]); otherwise it returns the auto-detection recommendation. There
  is no `mismatch` snapshot kind — unsatisfiable persisted selections cause a
  silent fallback.
- `buildAvailableStatusBarSuffix` renders the docker label as
  `Docker @ <tag>`: it uses the selected
  `viHistorySuite.container.imageVersion` tag when set and the built-in
  `DEFAULT_DOCKER_IMAGE_LABEL_TAG` (`2026q1-linux`) when unset, so the status
  bar names the LabVIEW container image symmetrically with the host label's
  version and bitness. `selectActiveRuntime` carries
  `container.imageVersion` onto the docker label independently of the
  runtime-provider triple, so the image is named whether the docker provider
  was persisted or auto-detected.
- `createRuntimeAvailabilityWatcher` caches the most recent detection,
  subscribes to `vscode.workspace.onDidChangeConfiguration` filtered to
  the `viHistorySuite` section, and re-renders the status bar from the
  cached detection (no re-detect) when those keys change. The watcher
  exposes `getLastDetection()` and `getLastSnapshot()` for downstream
  consumers and disposes the configuration listener with the watcher.
- The runtime status bar item targets the
  `labviewViHistory.pickRuntimeProvider` command. The tooltip reads
  `Selected via settings.json. Click to change.` when the label sources
  from a persisted selection and `Auto-detected. Click to override.`
  when it sources from the recommendation.
- The `labviewViHistory.pickRuntimeProvider` command opens the Runtime &
  Report Settings panel, whose runtime provider section is built from the
  cached detection: one option per detected host LabVIEW installation, one
  option for Docker when `cliAvailable` is true, plus a Clear option that
  removes the three persisted keys. Selecting an option writes to
  `ConfigurationTarget.Global` via `applyPickRuntimeProviderSelection`; the
  Docker option is labeled `Docker` and persists `runtimeProvider=docker`
  while clearing `labviewVersion`/`labviewBitness` because Docker is
  LabVIEW-agnostic ([[VHS-REQ-657]]); the
  command refuses to open in untrusted workspaces with a warning, and the
  panel surfaces an empty/no-detection state when detection has not completed
  or no runtimes are detected. The bitness/version open-gate toasts open the
  same panel through the same command id.
- The `Show Runtime Summary` report appends a `Drift:` line that reads
  `none` when no persisted selection is set or it matches the
  recommendation, `selection differs from recommendation: persisted=…,
  recommendation=…` when persisted is satisfiable but diverges, and
  `selection unsatisfiable on this host; falling back to recommendation`
  when the persisted combination cannot be served on this host.
- [[VHS-REQ-650]]: `buildStatusBarPresentation` renders the docker label in a
  warning state (`STATUS_BAR_TEXT_WARNING` prefix) with a conflict tooltip
  when the selected `container.imageVersion` platform differs from the
  confirmed active Docker daemon mode. The mode must be CONFIRMED — an
  explicit override or a successful `docker info` probe; an unknown mode
  (Docker stopped, unreachable, or the probe times out / rejects) never
  warns, so a valid selection is never flagged against a host-OS guess. The
  watcher probes the daemon mode out-of-band on the async detection path
  only when the active provider is docker, caches the confirmed mode, and
  reuses it for the synchronous re-render. Because the engine mode can be
  switched externally between probes, a change to
  `viHistorySuite.runtimeProvider` or `viHistorySuite.container.imageVersion`
  invalidates the cached mode (so the immediate render never shows a warning
  from a stale mode) and re-probes out-of-band to restore an accurate
  warning; other `viHistorySuite` changes re-render from the cached mode
  without a probe. An unset image selection is never flagged because the
  compare-time default adapts to the active platform.
- The Runtime & Report Settings panel exposes an Advanced runtime control that
  edits the LabVIEW CLI connect timeout
  (`viHistorySuite.runtime.cliConnectTimeoutSeconds`): the panel renders the
  current value with the supported range, and applying an edit clamps the
  requested value into the supported window (rounding fractional entries and
  substituting the shipped default for a non-numeric request) before
  persisting to `ConfigurationTarget.Global`, so an out-of-range or fractional
  entry never reaches user settings and the panel re-renders the normalized
  value.

## Agent Work Scope

- Keep the persisted-selection arbitration in
  `src/ui/runtimeAvailabilityNotice.ts::selectActiveRuntime` reusing
  `isPersistedSelectionSatisfiable` from
  `src/tooling/runtimeSettingsSeed.ts`. The panel command lives in
  `src/commands/openRuntimeReportPanelCommand.ts` with the pure renderer in
  `src/ui/runtimeReportPanel.ts`; it reuses the pure helpers
  (`buildPickRuntimeProviderItems`, `applyPickRuntimeProviderSelection`)
  exported from `src/commands/pickRuntimeProviderCommand.ts` so the routing
  logic is unit testable without a window. Drift classification lives in
  `src/commands/runtimeCommands.ts::buildDriftSummaryLine`.

## Implementation References

- `src/extension.ts`
- `src/ui/runtimeAvailabilityNotice.ts`
- `src/ui/runtimeReportPanel.ts`
- `src/commands/openRuntimeReportPanelCommand.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/tooling/dockerDaemonPlatform.ts`
- `src/tooling/containerImageCatalog.ts`
- `src/commands/pickRuntimeProviderCommand.ts`
- `src/commands/runtimeCommands.ts`

## Verification References

- `tests/unit/runtimeAvailabilityNotice.test.ts`
- `tests/unit/runtimeAvailabilityWatcher.test.ts`
- `tests/unit/runtimeReportPanel.test.ts`
- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/dockerDaemonPlatform.test.ts`
- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/pickRuntimeProviderCommand.test.ts`
- `tests/unit/runtimeCommands.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/runtimeAvailabilityNotice.test.ts`
- `tests/unit/runtimeAvailabilityWatcher.test.ts`
- `tests/unit/runtimeReportPanel.test.ts`
- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/dockerDaemonPlatform.test.ts`
- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/pickRuntimeProviderCommand.test.ts`
- `tests/unit/runtimeCommands.test.ts`

## Change Guidance

- Treat the persisted selection as the authoritative source of truth
  when satisfiable; do not introduce a `mismatch` UI state or repeated
  toasts that nag the user about the divergence. Keep auto-detection
  re-runs gated by the existing focus-event throttle — config-change
  refreshes must always re-render from the cached detection.

## TestID

[[TEST-620]]
