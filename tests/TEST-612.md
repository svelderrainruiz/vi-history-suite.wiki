# TEST-612

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/localRuntimeSettingsCli.test.ts tests/unit/packageManifest.test.ts tests/unit/extensionActivationLazySideEffects.test.ts tests/unit/requirementsDocs.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-612.

- `tests/unit/localRuntimeSettingsCli.test.ts`
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › preserves the Marketplace identity while moving source metadata to the org repo
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › bumps the engine floor to the stable MCP provider API and contributes the VI semantic MCP server
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › activates on startup without redundant per-command activation events or manifest-level Git activation (VHS-REQ-082.1, VHS-REQ-082.2, VHS-REQ-083.1, VHS-REQ-083.2)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes the runtime convenience commands under the VI History category (VHS-REQ-617.6)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes the dev-tools install, uninstall, and status commands under the VI History category (VHS-REQ-679.2, VHS-REQ-679.4, VHS-REQ-680.1)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › documents every contributed command ID in the quick reference (docs drift guard)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › documents every contributed setting ID in the quick reference (docs drift guard)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes the visibility gate in explorer and editor title menus (VHS-REQ-004.1, VHS-REQ-004.2, VHS-REQ-004.3, VHS-REQ-013.1)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes comparison report title-bar actions while the report panel is active (VHS-REQ-626.1, VHS-REQ-638.1)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps desktop extension boundaries and runtime settings configuration (VHS-REQ-084.1, VHS-REQ-084.2, VHS-REQ-084.3, VHS-REQ-012.3, VHS-REQ-633.1, VHS-REQ-649.1)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes native comparison report suppression settings without a report format setting (VHS-REQ-645.1, VHS-REQ-645.4)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps the container image picker out of contributed command surfaces (VHS-REQ-651.5)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps VI Preview opt-in and background warming docker-only by default (VHS-REQ-659.7, VHS-REQ-659.12)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps the interactive block-diagram presentation opt-in (VHS-REQ-659.19)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps host-native preview rendering opt-in (VHS-REQ-659.20)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › defaults the dev-tools version to the bundled build and update-tracking off (VHS-REQ-677.1)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes the VI Preview custom editor at default priority (VHS-REQ-659.8)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps the simplified development, CI, package, and optional Vagrant scripts (VHS-REQ-599.2)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › keeps Vagrant out of hosted CI so it stays an optional human helper (VHS-REQ-599.3)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › exposes the mandatory local Vagrant release-validation and gate scripts (VHS-REQ-666.4)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › documents Vagrant as CI-independent and its mandatory release attestation (VHS-REQ-599.1, VHS-REQ-599.4)
- `tests/unit/packageManifest.test.ts` › extension manifest public metadata › contributes the opt-in strict RSRC header detection setting (VHS-REQ-003.3)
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
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › restores the active requirements package
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps active SRS requirements and RTM rows on the same ID set (VHS-REQ-601.2)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps active SRS requirement blocks agent-targetable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps RTM implementation and verification references resolvable (VHS-REQ-601.11)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps every requirements CSV row aligned to its header column count (VHS-REQ-601)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps requirements cross-references resolvable (VHS-REQ-601)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps historical IDs discoverable through the ID index (VHS-REQ-601.3)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › does not reintroduce retired authority or release-control claims into active requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the core implementation areas represented as agent targets
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps lightweight hosted CI traceability and docs link gating documented (VHS-REQ-597.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps coverage intelligence traceable for VHS-REQ-613
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the coverage floor ratchet at or above the initial baseline (VHS-REQ-613.6)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps coverage instrumentation scoped to product code and requirement-supporting scripts (VHS-REQ-613.5)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps VS Code test harness architecture traceable for VHS-REQ-614 (VHS-REQ-614.3, VHS-REQ-614.4)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps Definition-of-Done operating requirement traceable for VHS-REQ-615 (VHS-REQ-615.2, VHS-REQ-615.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps command and history flow coverage mapped to existing requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps comparison orchestration coverage mapped to active comparison requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps dependency maintenance automation targetable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps trusted maintainer evidence contract traceable for VHS-REQ-598
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps diagnostic test VSIX distribution traceable for VHS-REQ-608
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps governed branch promotion and Marketplace release automation traceable (VHS-REQ-609.11)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps dashboard aggregate review traceable for VHS-REQ-610
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps installed bundled documentation traceable for VHS-REQ-611
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps installed runtime settings CLI preparation traceable for VHS-REQ-612
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the LabVIEW CLI open gate traceable for VHS-REQ-627
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps pre-panel runtime open-gate wiring traceable for VHS-REQ-631 and VHS-REQ-634
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps onboarding feedback traceable to source evaluation and Marketplace metadata
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps VI Preview custom-editor contribution traceable for VHS-REQ-659 (VHS-REQ-659.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the requirement-targeted issue template aligned with the agent contract (VHS-REQ-601.4, VHS-REQ-601.5, VHS-REQ-601.6, VHS-REQ-601.7, VHS-REQ-601.8, VHS-REQ-601.9, VHS-REQ-601.10)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps agent customization contract surfaces synchronized
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps workspace customization files structurally aligned
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps customization frontmatter quality and safety defaults aligned
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps selected-file eligibility requirement wave traceable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps selected-file eligibility intake separated from runtime validation output (VHS-REQ-607.1, VHS-REQ-607.2, VHS-REQ-607.3, VHS-REQ-607.4, VHS-REQ-607.5)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps architecture evidence package traceable for standards review
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps traceability steward inventory traceable for VHS-REQ-601

Not verified here: `tests/integration/suite/extensionHost.test.ts`: it needs a VS Code extension host, which the evidence does not run.
