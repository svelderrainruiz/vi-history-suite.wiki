# TEST-611

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/bundledDocumentation.test.ts tests/unit/bundledDocumentationAction.test.ts tests/unit/packageManifest.test.ts tests/unit/extensionActivationLazySideEffects.test.ts tests/unit/requirementsDocs.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-611.

- `tests/unit/bundledDocumentation.test.ts` › bundled documentation › retains a curated extension-user bundle instead of mirroring every published wiki page
- `tests/unit/bundledDocumentation.test.ts` › bundled documentation › returns undefined when the requested page id is absent from the manifest
- `tests/unit/bundledDocumentation.test.ts` › bundled documentation › falls back to the manifest default page id when no page id is requested
- `tests/unit/bundledDocumentation.test.ts` › bundled documentation › loads concise bundled pages that stay free of private authority links and standards-only pages
- `tests/unit/bundledDocumentation.test.ts` › bundled documentation › ships a concise Copilot agent-mode page for the in-product docs bundle
- `tests/unit/bundledDocumentationAction.test.ts` › bundledDocumentationAction › fails closed when bundled documentation assets are unavailable
- `tests/unit/bundledDocumentationAction.test.ts` › bundledDocumentationAction › returns a stable unknown-page result when the requested page is absent from the manifest
- `tests/unit/bundledDocumentationAction.test.ts` › bundledDocumentationAction › opens, reuses, and records bundled documentation panels while routing internal and external links
- `tests/unit/bundledDocumentationAction.test.ts` › bundledDocumentationAction › renders with an unknown version fallback and ignores commandless / hrefless panel messages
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
- `tests/unit/requirementsDocs.test.ts`

Not verified here: `tests/integration/suite/extensionHost.test.ts`: it needs a VS Code extension host, which the evidence does not run.
