# TEST-676: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/semver.test.ts tests/unit/buildDevToolsReleaseScript.test.ts tests/unit/devToolsReleaseWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-676.

- `tests/unit/semver.test.ts` › parseSemVer (VHS-REQ-676.1) › parses core versions with and without a leading v
- `tests/unit/semver.test.ts` › parseSemVer (VHS-REQ-676.1) › parses prerelease and build metadata identifiers
- `tests/unit/semver.test.ts` › parseSemVer (VHS-REQ-676.1) › rejects non-SemVer-2.0 strings
- `tests/unit/semver.test.ts` › parseSemVer (VHS-REQ-676.1) › allows leading zeros in build metadata identifiers (spec-legal)
- `tests/unit/semver.test.ts` › isValidSemVer (VHS-REQ-676.1) › mirrors parse success
- `tests/unit/semver.test.ts` › compareSemVer / isSemVerGreater (VHS-REQ-676.1) › orders by major, minor, patch
- `tests/unit/semver.test.ts` › compareSemVer / isSemVerGreater (VHS-REQ-676.1) › ranks a prerelease below its release
- `tests/unit/semver.test.ts` › compareSemVer / isSemVerGreater (VHS-REQ-676.1) › applies SemVer 2.0 prerelease precedence (spec example chain)
- `tests/unit/semver.test.ts` › compareSemVer / isSemVerGreater (VHS-REQ-676.1) › ignores build metadata for precedence
- `tests/unit/semver.test.ts` › compareSemVer / isSemVerGreater (VHS-REQ-676.1) › sorts invalid versions after valid ones and treats two invalids as equal
- `tests/unit/semver.test.ts` › compareSemVer / isSemVerGreater (VHS-REQ-676.1) › is a usable Array.sort comparator
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › sha256Hex matches node crypto for known bytes
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › loadToolsetManifest rejects a wrong schema or empty categories
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › loadToolsetManifest fails closed on a missing or non-SemVer version (VHS-REQ-676.2)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › resolveToolsetFiles returns a sorted, de-duplicated list honoring excludes (VHS-REQ-667.1)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › computeContentDigest is order-independent and changes when a file changes
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › readRequirementsManifestDigest returns the digest or null when absent
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › normalizeChannel defaults to prerelease and rejects unknown channels
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease helpers (DS1) › buildDevToolsReleaseManifest binds provenance fields and the content digest (VHS-REQ-667.2)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › produces a stable content digest for identical inputs
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › changes the content digest when a bundled file changes
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › stamps generatedAt from the real clock when no now dep is injected
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › parseArgs captures channel/manifest/output/json and rejects unknown flags
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › resolveOutputPath rejects empty, absolute, and escaping paths
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › main --output writes the provenance manifest and returns 0
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › main returns 1 on an unknown flag
- `tests/unit/buildDevToolsReleaseScript.test.ts` › collectDevToolsRelease + main (DS1) › publishes the JSON Schema via --schema and self-describes without drift (VHS-REQ-601)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › dev-tools payload MCP server dependency closure (#2092 regression) › resolves every out/ module the MCP server transitively requires (VHS-REQ-667.1)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease internal git/package + tar edge branches (DS1) › collectDevToolsRelease uses the real git/package resolvers when they are not injected (success paths)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease internal git/package + tar edge branches (DS1) › collectDevToolsRelease falls back to defaults when the git/package reads fail
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease internal git/package + tar edge branches (DS1) › buildUstarHeader splits long paths on a slash and rejects unsplittable ones
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease internal git/package + tar edge branches (DS1) › buildToolsetTar leaves block-aligned content unpadded (padToBlock 512-multiple)
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease main pack + summary output branches (DS1) › main --pack writes a deterministic tarball and records archive provenance
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease main pack + summary output branches (DS1) › main --pack returns 1 when writing the tarball fails
- `tests/unit/buildDevToolsReleaseScript.test.ts` › buildDevToolsRelease main pack + summary output branches (DS1) › main renders the summary to stdout and returns 0 without --output
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › triggers on manual dispatch and pushes to develop/main, with write permission
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › defaults to a dry run so it can be observed before publishing
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › builds, self-verifies, dedups on content digest, and uploads run evidence in order (VHS-REQ-667.5)
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › only creates a release on a non-dry-run when the content digest changed
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › scopes dedup to the dev-tools tag prefix AND the isPrerelease flag (#1524)
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › tags the release with the independent SemVer dev-tools version, guarding manifest agreement (VHS-REQ-676.4)
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › treats a push as dry-run unless the opt-in publish variable is set (dry-run-first)
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › prunes superseded releases keep-last-N per channel after a real release (#1532)
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › never references the Vagrant helper (VHS-REQ-599 alignment)
- `tests/unit/devToolsReleaseWorkflow.test.ts` › Dev-tools release workflow (DS3) › keeps the channel-branch conditional balanced in the decide step (VHS-REQ-676.4)
