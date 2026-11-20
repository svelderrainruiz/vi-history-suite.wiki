# TEST-680: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/devToolsRuntime.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-680.

- `tests/unit/devToolsRuntime.test.ts` › installPinnedDevTools (VHS-REQ-679.2) › does nothing (info) when the setting is bundled
- `tests/unit/devToolsRuntime.test.ts` › installPinnedDevTools (VHS-REQ-679.2) › fails closed (error) on a malformed version setting
- `tests/unit/devToolsRuntime.test.ts` › installPinnedDevTools (VHS-REQ-679.2) › refuses to install in an untrusted workspace
- `tests/unit/devToolsRuntime.test.ts` › installPinnedDevTools (VHS-REQ-679.2) › installs a pinned version and reports success
- `tests/unit/devToolsRuntime.test.ts` › installPinnedDevTools (VHS-REQ-679.2) › reports a failed install with its detail
- `tests/unit/devToolsRuntime.test.ts` › runDevToolsUpdateCheck (VHS-REQ-679.3) › is a no-op when checkForUpdates is off
- `tests/unit/devToolsRuntime.test.ts` › runDevToolsUpdateCheck (VHS-REQ-679.3) › is a no-op in an untrusted workspace
- `tests/unit/devToolsRuntime.test.ts` › runDevToolsUpdateCheck (VHS-REQ-679.3) › is a no-op when the version is bundled (not pinned)
- `tests/unit/devToolsRuntime.test.ts` › runDevToolsUpdateCheck (VHS-REQ-679.3) › surfaces a notice when a newer stable version exists
- `tests/unit/devToolsRuntime.test.ts` › runDevToolsUpdateCheck (VHS-REQ-679.3) › swallows network errors (best-effort)
- `tests/unit/devToolsRuntime.test.ts` › uninstallDevTools (VHS-REQ-679.4) › reports nothing to remove when no installs exist
- `tests/unit/devToolsRuntime.test.ts` › uninstallDevTools (VHS-REQ-679.4) › cancels cleanly when no version is picked
- `tests/unit/devToolsRuntime.test.ts` › uninstallDevTools (VHS-REQ-679.4) › removes the chosen version
- `tests/unit/devToolsRuntime.test.ts` › uninstallDevTools (VHS-REQ-679.4) › warns when the removed version is still the pinned one
- `tests/unit/devToolsRuntime.test.ts` › reportDevToolsStatus (VHS-REQ-680.1) › reports bundled with no pin
- `tests/unit/devToolsRuntime.test.ts` › reportDevToolsStatus (VHS-REQ-680.1) › reports a pinned-but-not-installed version as bundled-active
- `tests/unit/devToolsRuntime.test.ts` › reportDevToolsStatus (VHS-REQ-680.1) › reports a pinned-and-installed version as pinned-active
- `tests/unit/devToolsRuntime.test.ts` › reportDevToolsStatus (VHS-REQ-680.1) › reports a malformed setting as bundled (fail-closed) via an injected listing (VHS-REQ-680.2)
- `tests/unit/devToolsRuntime.test.ts` › consumer documentation of the dev-tools pinning lifecycle (VHS-REQ-680.3) › documents pinning + install/uninstall/status + update check in devtools-release.md
- `tests/unit/devToolsRuntime.test.ts` › consumer documentation of the dev-tools pinning lifecycle (VHS-REQ-680.3) › notes the pinned-build launch in mcp-server.md
- `tests/unit/devToolsRuntime.test.ts` › devToolsRuntime additional dependency-boundary coverage (VHS-REQ-679) › falls back to result.reason when a failed install has no detail
- `tests/unit/devToolsRuntime.test.ts` › devToolsRuntime additional dependency-boundary coverage (VHS-REQ-679) › swallows a malformed pinned setting during the update check before any network call
- `tests/unit/devToolsRuntime.test.ts` › devToolsRuntime additional dependency-boundary coverage (VHS-REQ-679) › reports a not-installed outcome when the chosen version was already gone
- `tests/unit/devToolsRuntime.test.ts` › devToolsRuntime additional dependency-boundary coverage (VHS-REQ-679) › reads installed versions through the default fs boundary when deps are omitted
- `tests/unit/devToolsRuntime.test.ts` › devToolsRuntime real dependency-factory fallbacks (VHS-REQ-679.2) › constructs real install deps when installPinnedDevTools receives no deps
- `tests/unit/devToolsRuntime.test.ts` › devToolsRuntime real dependency-factory fallbacks (VHS-REQ-679.2) › constructs real uninstall deps and reports none-installed for an empty store
