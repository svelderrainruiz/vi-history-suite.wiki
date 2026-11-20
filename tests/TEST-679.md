# TEST-679: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/devToolsInstaller.test.ts tests/unit/devToolsRuntime.test.ts tests/unit/viSemanticMcpServerProvider.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-679.

- `tests/unit/devToolsInstaller.test.ts` › foldContentDigest matches the release builder (VHS-REQ-679.1) › folds sorted path:sha256 lines identically to computeContentDigest
- `tests/unit/devToolsInstaller.test.ts` › ustar extraction round-trips the release packer (VHS-REQ-679.1) › extracts the exact files the deterministic packer wrote
- `tests/unit/devToolsInstaller.test.ts` › ustar extraction round-trips the release packer (VHS-REQ-679.1) › skips non-regular entries and stops at the zero-block terminator
- `tests/unit/devToolsInstaller.test.ts` › parseDevToolsReleaseManifest (VHS-REQ-679.1) › narrows a valid manifest to version/contentDigest/files
- `tests/unit/devToolsInstaller.test.ts` › parseDevToolsReleaseManifest (VHS-REQ-679.1) › throws on a malformed manifest (fail-closed)
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps end-to-end install (VHS-REQ-679.2) › lists, downloads, extracts, and yields a verifiable install into a real dir
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps end-to-end install (VHS-REQ-679.2) › returns undefined when the tag or its assets are missing (fail-closed)
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps end-to-end install (VHS-REQ-679.2) › defaults the source repo to the official repository
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps end-to-end install (VHS-REQ-679.2) › refuses to extract a path-traversal entry outside the install dir
- `tests/unit/devToolsInstaller.test.ts` › install management: list + uninstall (VHS-REQ-679.4) › lists only verified installs and uninstalls by version
- `tests/unit/devToolsInstaller.test.ts` › defaultDevToolsInstallFsClient over a real temp dir (VHS-REQ-679) › writes, hashes, lists, checks existence, and removes on the real filesystem
- `tests/unit/devToolsInstaller.test.ts` › defaultDevToolsHttpClient over a stubbed fetch (VHS-REQ-679) › getJson returns parsed JSON on ok and throws on a non-ok status
- `tests/unit/devToolsInstaller.test.ts` › defaultDevToolsHttpClient over a stubbed fetch (VHS-REQ-679) › getBuffer returns a Buffer on ok and throws on a non-ok status
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps marker + fail-closed asset branches (VHS-REQ-679) › markVerified writes a marker JSON naming the version and official source repo
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps marker + fail-closed asset branches (VHS-REQ-679) › returns undefined when the matched release carries no assets (fail-closed)
- `tests/unit/devToolsInstaller.test.ts` › createDevToolsInstallDeps marker + fail-closed asset branches (VHS-REQ-679) › returns undefined when the manifest asset is missing (fail-closed)
- `tests/unit/devToolsInstaller.test.ts` › parseUstarTar tolerates an empty numeric size field (VHS-REQ-679.1) › treats an all-NUL size field as zero-length content
- `tests/unit/devToolsInstaller.test.ts` › parseUstarTar prefix join and NUL-typeflag entries (VHS-REQ-679.1) › joins a ustar prefix with the name and includes NUL-typeflag regular entries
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
- `tests/unit/viSemanticMcpServerProvider.test.ts` › resolveViSemanticMcpServerScriptPath › resolves the bundled stdio entrypoint under the extension out directory
- `tests/unit/viSemanticMcpServerProvider.test.ts` › resolveViSemanticMcpLaunch (VHS-REQ-677.2) › launches the bundled build by default
- `tests/unit/viSemanticMcpServerProvider.test.ts` › resolveViSemanticMcpLaunch (VHS-REQ-677.2) › launches a verified pin from global storage in a trusted workspace
- `tests/unit/viSemanticMcpServerProvider.test.ts` › resolveViSemanticMcpLaunch (VHS-REQ-677.2) › fails closed to the bundled build when a pin is unverified
- `tests/unit/viSemanticMcpServerProvider.test.ts` › resolveViSemanticMcpLaunch (VHS-REQ-677.2) › fails closed to the bundled build in an untrusted workspace
- `tests/unit/viSemanticMcpServerProvider.test.ts` › resolveViSemanticMcpLaunch (VHS-REQ-677.2) › fails closed to the bundled build on a malformed setting
- `tests/unit/viSemanticMcpServerProvider.test.ts` › buildViSemanticMcpServerDefinitionFields › builds stdio fields launching the entrypoint with the given node runtime
- `tests/unit/viSemanticMcpServerProvider.test.ts` › buildViSemanticMcpServerDefinitionFields › omits the version when it is not supplied
- `tests/unit/viSemanticMcpServerProvider.test.ts` › buildViSemanticMcpServerDefinitionFields › forwards VIHS_SEMANTICS_PROVIDER=lvkit in the env when the lvkit provider is selected
- `tests/unit/viSemanticMcpServerProvider.test.ts` › buildViSemanticMcpServerDefinitionFields › sets VIHS_SEMANTICS_PROVIDER=labview explicitly for the default provider
- `tests/unit/viSemanticMcpServerProvider.test.ts` › buildViSemanticMcpServerEnv › forwards only the opt-in lvkit provider (case-insensitive, trimmed)
- `tests/unit/viSemanticMcpServerProvider.test.ts` › buildViSemanticMcpServerEnv › sets the provider to labview explicitly for labview, unset, or unknown values
- `tests/unit/viSemanticMcpServerProvider.test.ts` › registerViSemanticMcpServerProvider › registers the provider under the manifest provider id and tracks the disposable
- `tests/unit/viSemanticMcpServerProvider.test.ts` › registerViSemanticMcpServerProvider › provides a stdio server definition launching the bundled entrypoint with the extension version
- `tests/unit/viSemanticMcpServerProvider.test.ts` › registerViSemanticMcpServerProvider › forwards the lvkit provider setting into the launched server env
- `tests/unit/viSemanticMcpServerProvider.test.ts` › registerViSemanticMcpServerProvider › is a no-op on hosts without the stable MCP provider API
