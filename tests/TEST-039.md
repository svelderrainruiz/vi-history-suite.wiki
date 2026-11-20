# TEST-039

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/historyReviewPacket.test.ts tests/unit/openViHistoryCommand.test.ts tests/unit/historyPanelTracker.test.ts tests/unit/packageManifest.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-039.

- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › renders direct factual fields and per-retained-commit subject and body facts (VHS-REQ-040.1, VHS-REQ-040.3)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › uses factual fallback text for unavailable origin and empty retained history (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › uses a factual fallback for retained commits with an empty body (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › keeps copied packet content plain-text-safe for multiline and markup-like facts (VHS-REQ-040.2)
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › renders a not-eligible signature and an undefined commit body as factual fallbacks
- `tests/unit/historyReviewPacket.test.ts` › historyReviewPacket › summarizes every history-window mode and truncation combination
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains the last opened panel summary and increments open count
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains the last action summary and increments action count
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › dispatches the retained panel message handler when one is recorded and no-ops otherwise
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains dashboard panel summaries, dispatchers, and artifact actions separately from history panels
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › retains a copyReviewPacket action summary with copiedTextLength (VHS-REQ-039)
- `tests/unit/historyPanelTracker.test.ts` › HistoryPanelTracker › clears retained panel, action, and dispatcher state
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

Not verified here: `tests/integration/suite/extensionHost.test.ts`: it needs a VS Code extension host, which the evidence does not run.
