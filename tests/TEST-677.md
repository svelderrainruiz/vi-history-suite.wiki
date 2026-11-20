# TEST-677: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/devToolsResolver.test.ts tests/unit/viSemanticMcpServerProvider.test.ts tests/unit/codespacePreviewCacheTemplate.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-677.

- `tests/unit/devToolsResolver.test.ts` › normalizeDevToolsVersionSetting (VHS-REQ-677.1) › treats unset, empty, and "bundled" as the bundled build
- `tests/unit/devToolsResolver.test.ts` › normalizeDevToolsVersionSetting (VHS-REQ-677.1) › pins a devtools-v tag or bare semver
- `tests/unit/devToolsResolver.test.ts` › normalizeDevToolsVersionSetting (VHS-REQ-677.1) › fails closed on a malformed version rather than silently bundling
- `tests/unit/devToolsResolver.test.ts` › release tag parsing (VHS-REQ-677.1) › parses valid devtools-v tags and rejects others
- `tests/unit/devToolsResolver.test.ts` › release tag parsing (VHS-REQ-677.1) › detects prerelease versions
- `tests/unit/devToolsResolver.test.ts` › release tag parsing (VHS-REQ-677.1) › selects a release by exact pinned tag
- `tests/unit/devToolsResolver.test.ts` › resolveDevToolsMcpLaunch (VHS-REQ-677.2) › launches the bundled script under the bundled root
- `tests/unit/devToolsResolver.test.ts` › resolveDevToolsMcpLaunch (VHS-REQ-677.2) › launches a pinned version under its per-version install dir
- `tests/unit/devToolsResolver.test.ts` › decideDevToolsLaunch (VHS-REQ-677.2) › is always ready for the bundled build
- `tests/unit/devToolsResolver.test.ts` › decideDevToolsLaunch (VHS-REQ-677.2) › is ready for a verified pin in a trusted workspace
- `tests/unit/devToolsResolver.test.ts` › decideDevToolsLaunch (VHS-REQ-677.2) › blocks a pin in an untrusted workspace
- `tests/unit/devToolsResolver.test.ts` › decideDevToolsLaunch (VHS-REQ-677.2) › requires install when the pin is not verified
- `tests/unit/devToolsResolver.test.ts` › planDevToolsUpdateCheck / formatDevToolsUpdateNotice (VHS-REQ-677.4) › surfaces only the latest STABLE version
- `tests/unit/devToolsResolver.test.ts` › planDevToolsUpdateCheck / formatDevToolsUpdateNotice (VHS-REQ-677.4) › reports no update when current is already latest stable
- `tests/unit/devToolsResolver.test.ts` › planDevToolsUpdateCheck / formatDevToolsUpdateNotice (VHS-REQ-677.4) › never claims an update against the bundled build (no current version)
- `tests/unit/devToolsResolver.test.ts` › planDevToolsUpdateCheck / formatDevToolsUpdateNotice (VHS-REQ-677.4) › formats a notice only when an update exists
- `tests/unit/devToolsResolver.test.ts` › verifyDevToolsInstallation (VHS-REQ-677.3) › passes a byte-identical tree
- `tests/unit/devToolsResolver.test.ts` › verifyDevToolsInstallation (VHS-REQ-677.3) › fails closed on a missing file
- `tests/unit/devToolsResolver.test.ts` › verifyDevToolsInstallation (VHS-REQ-677.3) › fails closed on a digest mismatch
- `tests/unit/devToolsResolver.test.ts` › verifyDevToolsInstallation (VHS-REQ-677.3) › fails closed when the aggregate content digest disagrees
- `tests/unit/devToolsResolver.test.ts` › verifyDevToolsInstallation (VHS-REQ-677.3) › fails closed on an empty manifest
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › installs, verifies, and marks a good release
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › refuses to install in an untrusted workspace
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › fails closed when the pinned release is not published
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › removes a partial install and fails when verification fails
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › fails closed when the downloaded manifest version disagrees
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › fails closed when the download fails
- `tests/unit/devToolsResolver.test.ts` › installDevToolsRelease (VHS-REQ-677.3) › fails closed on an invalid version
- `tests/unit/devToolsResolver.test.ts` › constants › mirrors the bundled MCP script tail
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
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › is valid jsonc that parses to a devcontainer object (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › directs users to pin the dev-tools version instead of installing a dev-tools VSIX (VHS-REQ-677.5)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › enables Docker-in-Docker because a live preview render is Docker-only (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › installs the VI History Suite extension by its Marketplace id (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › enables the Docker-only preview feature and aggressive background warming (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › documents the headless worker invocation over gh codespace ssh (VHS-REQ-671.7)
