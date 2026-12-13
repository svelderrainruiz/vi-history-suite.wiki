# TEST-651: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/openRuntimeReportPanelCommand.test.ts tests/unit/extensionActivationLazySideEffects.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-651.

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
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › auto-materializes the runtime CLI and refreshes the prepare-command contract without resolving Git (VHS-REQ-083, VHS-REQ-083.3, VHS-REQ-612.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › logs detection and seed failures without blocking activation (VHS-REQ-616.7)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › registers the primary VI History open handler and resolves its runtime lazily (VHS-REQ-082.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › registers the runtime availability watcher for extension disposal (VHS-REQ-617.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › registers the standalone container image picker command for remediation CTAs (VHS-REQ-651.5)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › allows VI History open while Git prerequisite detection is pending and registers watcher disposal (VHS-REQ-619.5, VHS-REQ-619.6)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open from the cached LabVIEW CLI gate without re-detecting (VHS-REQ-627.6, VHS-REQ-634.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open from the cached VI Server gate after earlier gates allow (VHS-REQ-631.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › warns without resolving Git when report re-entry has no active comparison report source (VHS-REQ-638.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › re-opens VI History for the active report source VI by delegating to labviewViHistory.open (VHS-REQ-638.2)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open with the bitness toast and does not resolve runtime when the bitness gate blocks (VHS-REQ-636.7)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open with the version toast and does not resolve runtime when the version gate blocks (VHS-REQ-637.6)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › keeps refreshEligibility non-enumerating and uses lazy selected-file runtime for history loading (VHS-REQ-635.2, VHS-REQ-635.5)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › fails closed on loadHistory in untrusted workspaces without invoking Git (VHS-REQ-012.1)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › invalidates cached eligibility when viHistorySuite configuration changes so isEligible cannot go stale (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › does not invalidate cached eligibility on unrelated configuration changes (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › invalidates cached eligibility when workspace folders change (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › invalidates cached eligibility on a workspace-trust transition (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › never reports cached true eligibility once the workspace becomes untrusted (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › drops a cached true when a fresh loadHistory flips the path to ineligible (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › admits documentation command in untrusted workspaces as a low-risk path (VHS-REQ-012.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › admits CLI preparation command in untrusted workspaces as a low-risk path (VHS-REQ-012.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › reports missing global storage before materializing the local runtime settings CLI
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › resolves lazy runtime for VI History open in untrusted workspaces without starting indexing
