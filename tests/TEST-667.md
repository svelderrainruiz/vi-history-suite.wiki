# TEST-667: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/buildDevToolsReleaseScript.test.ts tests/unit/verifyDevToolsReleaseScript.test.ts tests/unit/devToolsReleaseWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-667.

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
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › deterministic tarball packing (DS2) › buildUstarHeader produces a 512-byte header with a valid checksum
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › deterministic tarball packing (DS2) › throws on a path too long for a ustar header
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › deterministic tarball packing (DS2) › packToolsetTarball is byte-identical for identical inputs (VHS-REQ-667.3)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › deterministic tarball packing (DS2) › changes the archive bytes when a packed file changes
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › passes an intact extracted toolset
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › fails closed on a tampered file (VHS-REQ-667.4)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › fails closed on a missing file
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › fails closed on an unexpected extra file (#1514)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › verifySelf honors the root argument and fails on digest drift (#1514)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › parseArgs requires a manifest even for --verify-self, and rejects unknown flags (#1514)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › loadManifest accepts both the $schema envelope and the legacy schema key (VHS-REQ-601)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › main returns 0 on an intact toolset and 1 on tamper
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › verifyToolsetAgainstManifest throws when the manifest has no files array (fail-closed)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › listFilesRecursive returns an empty list for a non-existent root (readdir failure path)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › parseArgs rejects a flag that is missing its value
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › main returns 1 when argument parsing fails
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › main returns 1 when the manifest cannot be loaded
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › main --verify-self returns 0 when the in-tree digest matches and 1 on drift
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › main reports missing, unexpected, and digest-mismatch details and returns 1
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease (DS2) › main returns 1 when verification throws on a manifest without a files array
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › verifyToolsetAgainstManifest fails closed when contentDigest is not a string
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › verifySelf fails closed when the manifest has no string contentDigest
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › main uses process.stdout/process.stderr when no stream deps are supplied
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › main resolves a relative --root and a relative --manifest against cwd
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › main --verify-self defaults root to cwd when --root is omitted
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › main defaults cwd to process.cwd() when absolute --manifest/--root are supplied
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › listFilesRecursive skips entries that are neither files nor directories (e.g. symlinks)
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › parseArgs silently ignores a positional (non-flag) argument
- `tests/unit/verifyDevToolsReleaseScript.test.ts` › verifyDevToolsRelease additional branch coverage (#2331) › main returns 1 for an extra-only toolset without printing a digest mismatch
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
