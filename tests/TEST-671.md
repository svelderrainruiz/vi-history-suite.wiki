# TEST-671: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viPreviewWorkspaceScan.test.ts tests/unit/viPreviewCacheWarmerCli.test.ts tests/unit/codespacePreviewCacheTemplate.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-671.

- `tests/unit/viPreviewWorkspaceScan.test.ts` › isViPreviewTargetFile (VHS-REQ-671.1) › accepts LabVIEW preview-target extensions case-insensitively
- `tests/unit/viPreviewWorkspaceScan.test.ts` › isViPreviewTargetFile (VHS-REQ-671.1) › rejects non-VI files
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › recursively enumerates VI files, sorted, joined from the root
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › skips the default excluded directories at every level
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › honors a custom exclude set
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › bounds recursion by maxDepth
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › applies a positive count limit after sorting
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › never throws on an unreadable directory (it contributes nothing)
- `tests/unit/viPreviewWorkspaceScan.test.ts` › listWorkspaceViFiles (VHS-REQ-671.1) › returns [] when the root itself is unreadable
- `tests/unit/viPreviewWorkspaceScan.test.ts` › selectWorkspaceViShard (VHS-REQ-674.1) › splits the set into disjoint shards whose union is the whole input
- `tests/unit/viPreviewWorkspaceScan.test.ts` › selectWorkspaceViShard (VHS-REQ-674.1) › assigns round-robin by position
- `tests/unit/viPreviewWorkspaceScan.test.ts` › selectWorkspaceViShard (VHS-REQ-674.1) › returns the whole list for a single shard
- `tests/unit/viPreviewWorkspaceScan.test.ts` › selectWorkspaceViShard (VHS-REQ-674.1) › returns [] for an out-of-range shard index
- `tests/unit/viPreviewWorkspaceScan.test.ts` › selectWorkspaceViShard (VHS-REQ-674.1) › treats a non-positive count as a single shard
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › parses worker flags and ignores an explicit --provider docker
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › ignores non-positive numeric flags
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › parses a valid zero-based --shard index/count
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › rejects malformed or out-of-range --shard values
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › ignores a non-positive --connect-timeout
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › accepts and ignores a non-docker --provider without setting a field
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › collects repeatable --vi paths into viFilePaths and ignores empty values (VHS-REQ-703.6)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs (VHS-REQ-671.6) › leaves viFilePaths undefined when no --vi is given (VHS-REQ-703.6)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › warms every VI serially and records a per-entry manifest
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › warms only the explicit viFilePaths, resolved against the repo root, skipping enumeration (VHS-REQ-703.6)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › applies --limit to the explicit viFilePaths scope (VHS-REQ-703.6)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › rejects absolute and parent-escaping explicit viFilePaths (VHS-REQ-703.6)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › maps the content-addressed cache key from the render result into the manifest (VHS-REQ-671.4)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › treats a fresh render that was not persisted to the cache as a failed entry (VHS-REQ-671.3)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › records a render that throws as a failed entry without stopping the loop
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm (VHS-REQ-671.3) › includes provenance only when requested
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm blocked runtime (VHS-REQ-671.2) › returns a blocked packet with an empty manifest and zero totals
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm packet shape (VHS-REQ-671.5) › is self-describing with schema envelope and cache/runtime metadata
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › fails closed with a remedy when --cache-dir is absent
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › exits 0 when the runtime is ready and nothing failed
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › exits 1 when the runtime is blocked
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › exits 1 when a VI failed to render
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › retains the packet through a path-safe --output
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › rejects an absolute --output path through the default path-safe writer
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main (VHS-REQ-671.6) › rejects a parent-escaping --output path through the default path-safe writer
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm default Node enumerator/renderer factories (VHS-REQ-671.2) › enumerates the workspace and short-circuits rendering without a real runtime
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm branch coverage (VHS-REQ-671) › defaults provenance argv to an empty array when none is supplied
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm branch coverage (VHS-REQ-671) › carries provenance into a blocked packet when requested
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm branch coverage (VHS-REQ-671) › renders only a fleet shard slice of the enumerated workspace
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs trailing-value edges (VHS-REQ-671.6) › yields an empty value for a flag with no following argument
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs trailing-value edges (VHS-REQ-671.6) › ignores a non-integer --cache-max-entries
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › parseArgs trailing-value edges (VHS-REQ-671.6) › parses --operation-dir
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm default runtime resolution (VHS-REQ-671.2) › resolves a ready docker runtime through the default resolver (no injected resolveRuntime)
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › runViPreviewCacheWarm default runtime resolution (VHS-REQ-671.2) › resolves a blocked runtime through the default resolver when the selection is unusable
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main default run path (VHS-REQ-671.6) › runs the real warm through the default runtime resolver and exits 1 when blocked
- `tests/unit/viPreviewCacheWarmerCli.test.ts` › preview-cache-warm CLI main default run path (VHS-REQ-671.6) › renders a blocked packet with an n/a reason fallback in human-readable output
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › is valid jsonc that parses to a devcontainer object (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › directs users to pin the dev-tools version instead of installing a dev-tools VSIX (VHS-REQ-677.5)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › enables Docker-in-Docker because a live preview render is Docker-only (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › installs the VI History Suite extension by its Marketplace id (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › enables the Docker-only preview feature and aggressive background warming (VHS-REQ-671.7)
- `tests/unit/codespacePreviewCacheTemplate.test.ts` › Codespace preview-cache worker devcontainer template (VHS-REQ-671) › documents the headless worker invocation over gh codespace ssh (VHS-REQ-671.7)
