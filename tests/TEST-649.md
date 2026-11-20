# TEST-649: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/openRuntimeReportPanelCommand.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-649.

- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › blocks outside trusted workspaces and does not open a panel (VHS-REQ-620.5)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › opens the panel and renders the settings surface (VHS-REQ-645.5)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › reveals the existing panel on a second invocation
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › persists a selected runtime provider to the three runtime keys (VHS-REQ-620.5)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › writes the inverse ignore flag when an include checkbox is toggled (VHS-REQ-645.5)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › ignores an unknown setReportFormat message (format option removed, VHS-REQ-645.5, #545)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › persists and clears the container image version selection (VHS-REQ-651.2)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › discovers container image versions through the injected boundaries (VHS-REQ-657.9)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › degrades to the current container image selection when discovery is unavailable (VHS-REQ-651.3)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › labels image versions "local presence unknown" when the Docker engine is offline (VHS-REQ-649.3)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › renders the docker provider option as just "Docker" without version/bitness (VHS-REQ-657.9, VHS-REQ-651.1)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › hides the container image section when the comparison runtime is host (VHS-REQ-657.9, VHS-REQ-651.4)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand (VHS-REQ-620 / VHS-REQ-645) › clamps and persists a CLI connect-timeout edit from the panel (VHS-REQ-620.8)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › presenceLabel (VHS-REQ-649) › reports pulled-locally first, regardless of engine-offline flag
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › presenceLabel (VHS-REQ-649) › reports unknown presence when the Docker engine is offline (not pulled locally)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › presenceLabel (VHS-REQ-649) › distinguishes available-to-pull from available when the engine is online
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › toPanelProviderOption (VHS-REQ-657) › maps a host option with a version/bitness label
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › toPanelProviderOption (VHS-REQ-657) › maps a docker option to a version-agnostic "Docker" label
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › toPanelProviderOption (VHS-REQ-657) › maps a clear option
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › buildActiveProviderSummary (VHS-REQ-620) › reports "None detected" when there is no snapshot
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › buildActiveProviderSummary (VHS-REQ-620) › reports "None detected" (with source) for a none-provider snapshot
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › buildActiveProviderSummary (VHS-REQ-620) › prefixes "Host" for a host provider snapshot
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › buildActiveProviderSummary (VHS-REQ-620) › uses the bare suffix for a docker provider snapshot
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › openRuntimeReportPanelCommand pure helpers (VHS-REQ-657 / VHS-REQ-649 / VHS-REQ-620 coverage) › buildActiveProviderSummary (VHS-REQ-620) › falls back to "None detected" (with source) when the suffix is empty
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › falls back to vscode.workspace.isTrusted when no isTrusted dependency is injected
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › clears the cached panel reference when the panel is disposed so the next open re-creates it
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › renders no provider options and ignores provider selection when detection is unavailable
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › ignores malformed panel messages and applies the preview toggle
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › resolves the persisted provider index for a docker selection (provider-only match)
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › resolves the persisted provider index for a host selection matching version and bitness
- `tests/unit/openRuntimeReportPanelCommand.test.ts` › registerOpenRuntimeReportPanelCommand default deps and message edges (VHS-REQ-645 coverage) › resolves the container platform via the injected daemon probe when no explicit platform is set
