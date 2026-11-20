# TEST-635

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/extensionActivationLazySideEffects.test.ts tests/unit/openViHistoryCommand.test.ts tests/unit/viHistoryModel.test.ts tests/unit/viHistoryService.test.ts tests/unit/gitCli.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-635.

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
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › evaluates tracked VI eligibility with bounded commit proof (VHS-REQ-006.3, VHS-REQ-635.1, VHS-REQ-008.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › fails eligibility closed when signature or commit proof is insufficient (VHS-REQ-006.2, VHS-REQ-006.3)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › makes a single-commit VI eligible when it has uncommitted working-tree changes (VHS-REQ-641.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › probes working-tree status and exposes it for a two-commit VI with uncommitted changes (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › exposes working-tree state on the view model when the file is dirty (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › omits working-tree state when the file is clean (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › loads factual history model content with previous-hash links and full-history decision
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records capped truncation facts when the configured history window is smaller than total history
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › keeps history loading bounded when total count cannot be resolved
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › resolves the repository root via git when no repoRoot option is provided (VHS-REQ-635)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › returns an empty commit list without querying entries when the file has zero commits
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped fallback decision when total count is unknown under capped mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the auto truncated decision when loaded commits are fewer than total under auto mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped full-history decision when loaded commits equal total under capped mode
- `tests/unit/viHistoryService.test.ts` › viHistoryService › selects the most specific matching Git API repository root
- `tests/unit/viHistoryService.test.ts` › viHistoryService › matches a repository root when the target path equals the root exactly
- `tests/unit/viHistoryService.test.ts` › viHistoryService › matches Git API repository roots across slash variants
- `tests/unit/viHistoryService.test.ts` › viHistoryService › loads history using the most specific Git API root and forwarded configuration
- `tests/unit/viHistoryService.test.ts` › viHistoryService › falls back to Git CLI repository-root resolution when the Git API has no matching repository
- `tests/unit/viHistoryService.test.ts` › viHistoryService › uses the explicit capped history window when configured
- `tests/unit/viHistoryService.test.ts` › viHistoryService › delegates Git URI translation only when a Git API is available
- `tests/unit/viHistoryService.test.ts` › viHistoryService › reads the history-service settings from workspace configuration
- `tests/unit/viHistoryService.test.ts` › viHistoryService › uses maxHistoryEntries as the historyLimit in capped mode (VHS-REQ-621)
- `tests/unit/viHistoryService.test.ts` › viHistoryService › clamps maxHistoryEntries to a minimum of 2 (VHS-REQ-621)
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › returns undefined when no Git API repository matches a path
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › selects the most specific root when multiple nested repositories match (VHS-REQ-061.1)
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › does not match repositories with prefix collisions
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › handles multi-root workspace with independent repositories
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › falls back to CLI repository discovery when Git API cannot match a file path (VHS-REQ-061.2)
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › propagates CLI fallback failure when file is outside any Git repository
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › does not call CLI fallback when Git API match is available
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has unknown signature and no commits
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has valid signature but no commits (untracked) (VHS-REQ-006.1)
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has valid signature but only one commit (VHS-REQ-006.2)
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has unknown signature even with commits (VHS-REQ-006.3)
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns eligible when file has valid signature and at least two commits
- `tests/unit/viHistoryService.test.ts` › viHistoryService repository-root normalization branches (VHS-REQ-006, VHS-REQ-061) › matches a filesystem-root repository whose path normalizes to "/"
- `tests/unit/viHistoryService.test.ts` › viHistoryService repository-root normalization branches (VHS-REQ-006, VHS-REQ-061) › compares repository roots case-insensitively on a win32 host
- `tests/unit/viHistoryService.test.ts` › viHistoryService repository-root normalization branches (VHS-REQ-006, VHS-REQ-061) › resolves the repository root through the Git CLI when no Git API is present
- `tests/unit/gitCli.test.ts`
