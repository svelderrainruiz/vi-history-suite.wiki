# TEST-660: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viSemanticNarrativeCache.test.ts tests/unit/viSemanticDecorationProvider.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-660.

- `tests/unit/viSemanticNarrativeCache.test.ts` › computeViSemanticNarrativeCacheKey (VHS-REQ-660.1) › is deterministic and yields a 64-character hex key
- `tests/unit/viSemanticNarrativeCache.test.ts` › computeViSemanticNarrativeCacheKey (VHS-REQ-660.1) › normalizes path separators so win32 and posix relatives map to one key
- `tests/unit/viSemanticNarrativeCache.test.ts` › computeViSemanticNarrativeCacheKey (VHS-REQ-660.1) › changes when the path or either signature changes
- `tests/unit/viSemanticNarrativeCache.test.ts` › createFileViSemanticNarrativeCache (VHS-REQ-660.1) › round-trips a stored narrative and ensures the cache directory
- `tests/unit/viSemanticNarrativeCache.test.ts` › createFileViSemanticNarrativeCache (VHS-REQ-660.1) › returns undefined for a miss and for an invalid key
- `tests/unit/viSemanticNarrativeCache.test.ts` › createFileViSemanticNarrativeCache (VHS-REQ-660.1) › returns undefined when the stored JSON is not a valid narrative shape
- `tests/unit/viSemanticNarrativeCache.test.ts` › createFileViSemanticNarrativeCache (VHS-REQ-660.1) › skips the write for an invalid key without touching the filesystem
- `tests/unit/viSemanticNarrativeCache.test.ts` › createFileViSemanticNarrativeCache (VHS-REQ-660.1) › treats a read failure as a miss and never throws on a write failure
- `tests/unit/viSemanticNarrativeCache.test.ts` › recordViSemanticNarrativeFromReport (VHS-REQ-660.2) › caches the narrative from a report with differences under the compared signatures
- `tests/unit/viSemanticNarrativeCache.test.ts` › recordViSemanticNarrativeFromReport (VHS-REQ-660.2) › caches nothing when the report shows no differences
- `tests/unit/viSemanticDecorationProvider.test.ts` › resolveViSemanticFileDecoration (VHS-REQ-660.3, VHS-REQ-660.6) › returns the narrative badge and tooltip when a narrative is stored
- `tests/unit/viSemanticDecorationProvider.test.ts` › resolveViSemanticFileDecoration (VHS-REQ-660.3, VHS-REQ-660.6) › returns the pending badge for a changed VI with no cached narrative (VHS-REQ-660.6)
- `tests/unit/viSemanticDecorationProvider.test.ts` › resolveViSemanticFileDecoration (VHS-REQ-660.3, VHS-REQ-660.6) › prefers the pending badge over a blank stored narrative when the VI is changed
- `tests/unit/viSemanticDecorationProvider.test.ts` › resolveViSemanticFileDecoration (VHS-REQ-660.3, VHS-REQ-660.6) › returns undefined for an unchanged VI with no narrative
- `tests/unit/viSemanticDecorationProvider.test.ts` › isViSourceFile › recognizes VI source extensions and rejects others
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.provideFileDecoration (VHS-REQ-660.3, VHS-REQ-660.4) › decorates a VI whose current HEAD and worktree signatures match a cached narrative
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.provideFileDecoration (VHS-REQ-660.3, VHS-REQ-660.4) › shows the pending badge for a modified VI with no cached narrative (VHS-REQ-660.6)
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.provideFileDecoration (VHS-REQ-660.3, VHS-REQ-660.4) › returns no decoration for an unchanged VI (HEAD equals worktree)
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.provideFileDecoration (VHS-REQ-660.3, VHS-REQ-660.4) › returns no decoration in an untrusted workspace (VHS-REQ-660.4, VHS-REQ-012)
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.provideFileDecoration (VHS-REQ-660.3, VHS-REQ-660.4) › returns no decoration for non-VI files
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.provideFileDecoration (VHS-REQ-660.3, VHS-REQ-660.4) › returns no decoration when the VI is absent at HEAD or in the worktree
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider.refresh (VHS-REQ-660.5) › fires onDidChangeFileDecorations for the refreshed target
- `tests/unit/viSemanticDecorationProvider.test.ts` › registerViSemanticDecorationProvider (VHS-REQ-660.5) › registers the provider with the window and tracks disposables
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider lifecycle and repository gating (VHS-REQ-660.4, VHS-REQ-660.5) › disposes its change emitter without throwing
- `tests/unit/viSemanticDecorationProvider.test.ts` › ViSemanticFileDecorationProvider lifecycle and repository gating (VHS-REQ-660.4, VHS-REQ-660.5) › returns no decoration when the file is outside any git repository
