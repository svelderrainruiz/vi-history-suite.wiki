# TEST-620

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runtimeAvailabilityNotice.test.ts tests/unit/runtimeAvailabilityWatcher.test.ts tests/unit/runtimeReportPanel.test.ts tests/unit/openRuntimeReportPanelCommand.test.ts tests/unit/comparisonReportAction.test.ts tests/unit/dockerDaemonPlatform.test.ts tests/unit/containerImageCatalog.test.ts tests/unit/pickRuntimeProviderCommand.test.ts tests/unit/runtimeCommands.test.ts tests/unit/requirementsDocs.test.ts tests/unit/packageManifest.test.ts tests/unit/comparisonReportExecutionPlan.test.ts tests/unit/comparisonReportOptionSelection.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-620 and VHS-REQ-645.

- `tests/unit/runtimeAvailabilityNotice.test.ts`
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › renders the auto-detection recommendation when no persisted selection is set (VHS-REQ-620.4)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › re-renders the label from cached detection when persisted keys flip via onDidChangeConfiguration (VHS-REQ-620.3, VHS-REQ-620.4)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › silently falls back to the recommendation when the persisted selection becomes unsatisfiable
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › re-renders the docker label with the selected container image version when it flips via onDidChangeConfiguration (VHS-REQ-620)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › warns when the docker image platform conflicts with the confirmed daemon mode (VHS-REQ-620.7)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › re-probes the daemon mode on an image-version change instead of trusting a stale cache (VHS-REQ-620.7)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › surfaces a true mismatch warning after an image-version change once the re-probe resolves (VHS-REQ-620.7)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › ignores configuration changes that do not affect viHistorySuite
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › re-detects on focused window changes while throttling repeated focus events (VHS-REQ-617.3)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › disposes the focus listener, configuration listener, and status bar item
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › logs detection failures without throwing out of activation (VHS-REQ-617.5)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › warns when the selected docker image platform conflicts with the confirmed daemon mode (VHS-REQ-620.7)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › does not warn when the daemon mode is unknown (probe inconclusive) (VHS-REQ-620.7)
- `tests/unit/runtimeAvailabilityWatcher.test.ts` › createRuntimeAvailabilityWatcher reactivity (VHS-REQ-620) › does not probe the daemon when the active provider is host (VHS-REQ-620.7)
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
- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/dockerDaemonPlatform.test.ts` › resolveHostContainerPlatform (VHS-REQ-649) › maps win32 to windows and everything else to linux
- `tests/unit/dockerDaemonPlatform.test.ts` › resolveConfirmedContainerPlatform (VHS-REQ-649/650) › returns the probed Docker daemon mode when the probe succeeds (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › resolveConfirmedContainerPlatform (VHS-REQ-649/650) › returns undefined (unknown) when the probe is inconclusive, not a host guess (VHS-REQ-649.6, VHS-REQ-650.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › resolveConfirmedContainerPlatform (VHS-REQ-649/650) › returns undefined when the probe rejects, never blocking selection (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › resolveConfirmedContainerPlatform (VHS-REQ-649/650) › returns the explicit override without probing the daemon (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › probes docker info and maps a windows OSType to the windows container platform (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › maps a trimmed, case-insensitive linux OSType to the linux container platform (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › resolves undefined (unknown) for unrecognized daemon output (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › resolves undefined when the child process errors (Docker unavailable) (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › resolves undefined when spawning throws synchronously (Docker CLI missing) (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › resolves undefined and kills a wedged daemon when the probe times out (VHS-REQ-649.6)
- `tests/unit/dockerDaemonPlatform.test.ts` › defaultProbeDockerDaemonPlatform (VHS-REQ-649) › settles once and ignores late events after resolving
- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/pickRuntimeProviderCommand.test.ts` › buildPickRuntimeProviderItems (VHS-REQ-620) › emits one entry per host installation, one for docker, plus a clear option (VHS-REQ-620.5, VHS-REQ-657.7)
- `tests/unit/pickRuntimeProviderCommand.test.ts` › buildPickRuntimeProviderItems (VHS-REQ-620) › omits the docker entry when the docker CLI is unavailable
- `tests/unit/pickRuntimeProviderCommand.test.ts` › buildPickRuntimeProviderItems (VHS-REQ-620) › returns an empty list when no runtimes are detected (no clear option)
- `tests/unit/pickRuntimeProviderCommand.test.ts` › buildPickRuntimeProviderItems (VHS-REQ-620) › surfaces the detected LabVIEWCLI path in the host option detail when present (VHS-REQ-620.5)
- `tests/unit/pickRuntimeProviderCommand.test.ts` › applyPickRuntimeProviderSelection (VHS-REQ-620) › writes all three keys to Global target for a host pick (VHS-REQ-620.5)
- `tests/unit/pickRuntimeProviderCommand.test.ts` › applyPickRuntimeProviderSelection (VHS-REQ-620) › clears all three keys (sets undefined) for a clear pick (VHS-REQ-620.5)
- `tests/unit/pickRuntimeProviderCommand.test.ts` › applyPickRuntimeProviderSelection (VHS-REQ-620) › writes the provider and clears version/bitness for a docker pick (VHS-REQ-620.5, VHS-REQ-657.7)
- `tests/unit/pickRuntimeProviderCommand.test.ts` › applyViPreviewEnabledSelection (VHS-REQ-659.7) › writes preview.enabled=true to the Global target
- `tests/unit/pickRuntimeProviderCommand.test.ts` › applyViPreviewEnabledSelection (VHS-REQ-659.7) › writes preview.enabled=false to the Global target
- `tests/unit/runtimeCommands.test.ts` › buildRuntimeSummaryLine › summarizes a host installation
- `tests/unit/runtimeCommands.test.ts` › buildRuntimeSummaryLine › summarizes a docker recommendation
- `tests/unit/runtimeCommands.test.ts` › buildRuntimeSummaryLine › summarizes the missing-runtime case
- `tests/unit/runtimeCommands.test.ts` › buildRuntimeSummaryReport › lists host installations and persisted settings (VHS-REQ-617.9)
- `tests/unit/runtimeCommands.test.ts` › buildRuntimeSummaryReport › reports unset persisted settings as (unset) (VHS-REQ-617.9)
- `tests/unit/runtimeCommands.test.ts` › buildDriftSummaryLine (VHS-REQ-620.6) › reports none when nothing is persisted
- `tests/unit/runtimeCommands.test.ts` › buildDriftSummaryLine (VHS-REQ-620.6) › reports none when persisted matches the recommendation
- `tests/unit/runtimeCommands.test.ts` › buildDriftSummaryLine (VHS-REQ-620.6) › reports unsatisfiable fallback when the persisted host install is missing
- `tests/unit/runtimeCommands.test.ts` › buildDriftSummaryLine (VHS-REQ-620.6) › reports unsatisfiable fallback when persisted is partial
- `tests/unit/runtimeCommands.test.ts` › buildDriftSummaryLine (VHS-REQ-620.6) › reports a satisfiable diverging selection
- `tests/unit/runtimeCommands.test.ts` › registerRuntimeRuntimeCommands trust gating › blocks all three commands in untrusted workspaces with a warning (VHS-REQ-617.6)
- `tests/unit/runtimeCommands.test.ts` › labviewViHistory.detectRuntimeNow › forces the watcher to refresh and surfaces the recommendation toast (VHS-REQ-617.7)
- `tests/unit/runtimeCommands.test.ts` › labviewViHistory.resetFirstRunNotice › clears the globalState flag after modal confirmation (VHS-REQ-617.8)
- `tests/unit/runtimeCommands.test.ts` › labviewViHistory.resetFirstRunNotice › does not clear the globalState flag when the modal is cancelled
- `tests/unit/runtimeCommands.test.ts` › labviewViHistory.showRuntimeSummary › writes the multi-line report to a singleton output channel and copies on confirm (VHS-REQ-617.9)
- `tests/unit/runtimeCommands.test.ts` › labviewViHistory.showRuntimeSummary › does not copy when the information modal is dismissed
- `tests/unit/runtimeCommands.test.ts` › registerRuntimeRuntimeCommands default dependencies (VHS-REQ-617) › falls back to vscode.workspace.isTrusted when no isTrusted dependency is injected
- `tests/unit/runtimeCommands.test.ts` › buildRuntimeSummaryReport docker recommendation (VHS-REQ-617.9) › reports the docker CLI path and a docker recommendation
- `tests/unit/requirementsDocs.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/unit/comparisonReportExecutionPlan.test.ts`
- `tests/unit/comparisonReportOptionSelection.test.ts` › applyComparisonReportOptionSelection (VHS-REQ-645.5) › writes ignore=true when an include checkbox is deselected
- `tests/unit/comparisonReportOptionSelection.test.ts` › applyComparisonReportOptionSelection (VHS-REQ-645.5) › writes ignore=false when an include checkbox is selected
