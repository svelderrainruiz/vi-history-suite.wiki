# TEST-674: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/previewCacheFleetWorkflow.test.ts tests/unit/viPreviewWorkspaceScan.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-674.

- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet dispatch workflow (VHS-REQ-674) › is manual-only and cannot run on pull requests or pushes (VHS-REQ-674.4)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet dispatch workflow (VHS-REQ-674) › delegates to the reusable fleet workflow with the trusted-ref guard enforced (VHS-REQ-674.4)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet dispatch workflow (VHS-REQ-674) › exposes read-only permissions and the fleet inputs (VHS-REQ-674.4)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › is callable-only (no dispatch/pull_request/push trigger) (VHS-REQ-674.1)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › plans shards, renders them in a matrix, then merges (job ordering) (VHS-REQ-674.1)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › renders each shard with a disjoint --shard slice then bundles it (VHS-REQ-674.2)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › merges the shard bundles and publishes only when publish is true (VHS-REQ-674.3)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › pins the tool checkout to the reusable-workflow SHA, failing closed when unavailable (VHS-REQ-674.1)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › guards the fleet behind a trusted ref (VHS-REQ-674.4)
- `tests/unit/previewCacheFleetWorkflow.test.ts` › preview-cache fleet reusable workflow (VHS-REQ-674) › never references vagrant (VHS-REQ-599)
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
