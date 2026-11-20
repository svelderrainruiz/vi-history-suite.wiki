# TEST-617

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runtimeAvailabilityNotice.test.ts tests/unit/runtimeCommands.test.ts tests/unit/runtimeAvailabilityWatcher.test.ts tests/unit/extensionActivationLazySideEffects.test.ts tests/unit/requirementsDocs.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-617.

- `tests/unit/runtimeAvailabilityNotice.test.ts`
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
- `tests/unit/requirementsDocs.test.ts`
