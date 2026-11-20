# TEST-716: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/lvkitViScanStore.test.ts tests/unit/viSemanticComparisonMcp.test.ts tests/unit/viSemanticMcpServerDeps.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-716.

- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › computeLvkitViScanStoreKey (VHS-REQ-716.1) › is a deterministic 64-character lowercase hex digest
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › computeLvkitViScanStoreKey (VHS-REQ-716.1) › normalizes Windows separators so a path is addressed identically
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › computeLvkitViScanStoreKey (VHS-REQ-716.1) › separates the address by both VI path and content signature
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore round-trip (VHS-REQ-716.2) › persists an envelope under its content address and returns it verbatim
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore round-trip (VHS-REQ-716.2) › addresses a lookup by a Windows-style path identically to POSIX
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore round-trip (VHS-REQ-716.2) › normalizes a Windows-separator viPath on write so a later get can read it
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › does not let a later placeholder generate clobber a cleaner one for the same content address
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › lets a clean generate upgrade an existing placeholder for the same content address
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › does not let a later INLINE placeholder (errorModuleCount 0) clobber a clean generate (#2376)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › lets a clean generate upgrade an existing INLINE placeholder (#2376)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › does not let a later .error.py hard stub clobber an existing inline placeholder on a total tie (#2376 P2)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › lets an inline placeholder upgrade an existing .error.py hard stub on a total tie (#2376 P2)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore upgrade-only precedence (#2373 unified cross-leg cache) › keeps the scan with MORE resolved modules even if it carries a hard stub, over a tiny inline placeholder (#2376 P2 coverage)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › returns undefined for an absent scan
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › returns undefined for malformed JSON
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › returns undefined for a schema-drifted envelope
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope missing the schema version
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope with an unknown lvkit source
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope missing required runtime metadata
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose runtime metadata is whitespace-only
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose generatedAt is not an ISO-8601 timestamp
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope missing its generatedAt timestamp
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope with an empty modules array
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose module is missing its generated Python
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose module relative path is empty
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose module relative path is whitespace-only
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose module count disagrees with the modules array
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose resolved count breaks the total/error invariant
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › reads an envelope that omits the optional resolutionCounts (back-compat, #2376)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose resolutionCounts do not sum to the module count (#2376)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose resolutionCounts bucket is negative or non-integer (#2376)
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope with a malformed primary module
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects a stored value that is not an object
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects an envelope whose module entry is not an object
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects a file whose stored VI path does not match the requested address
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › rejects a file whose stored content signature does not match the requested address
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › returns true (without throwing) when the store write succeeds
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › returns false (without throwing) when the store write fails
- `tests/unit/lvkitViScanStore.test.ts` › lvkitViScanStore (VHS-REQ-716) › createFileLvkitViScanStore fail-closed reads / best-effort writes (VHS-REQ-716.3) › returns false (without throwing) when ensuring the store directory fails
- `tests/unit/lvkitViScanStore.test.ts` › createDefaultLvkitViScanStore (VHS-REQ-716.2) › returns a store exposing get and put operations
- `tests/unit/lvkitViScanStore.test.ts` › createDefaultLvkitViScanStore (VHS-REQ-716.2) › round-trips an envelope through the OS temp-dir file store (exercises the fs deps)
- `tests/unit/viSemanticComparisonMcp.test.ts`
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › wires all four VI semantic MCP tools
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › wires the read-only preview-cache inspector
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › wires the read-only diagnostics resolvers
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › projects a resolved runtime selection into the runtime-health snapshot
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › defaults an absent platform to the host platform, passing darwin through (#2103)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › defaults win32/linux hosts through and unknown hosts to linux (#2103)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › marks the runtime-health snapshot blocked when the locator reports no provider
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › resolves the runtime through the injected deps orchestrator (exercises the wiring)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › projects a changed-path diff into the changed-VIs listing (VI-filtered, sorted)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › lists changed VIs through the injected deps orchestrator (exercises the wiring)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › projects a store hit into a found generated-code result (VHS-REQ-716.4)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › projects a store miss into a not-found result echoing the address (VHS-REQ-716.4)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › retrieves generated code through the injected deps orchestrator (exercises the wiring)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps › binds compare_vi_revisions to the shared comparison-model cache
- `tests/unit/viSemanticMcpServerDeps.test.ts` › createDefaultComparisonModelCache › returns a cache exposing get and set operations
- `tests/unit/viSemanticMcpServerDeps.test.ts` › createDefaultComparisonModelCache › round-trips a model through the OS temp-dir file store (exercises the fs deps)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › createDefaultPreviewCacheInspectionFsDeps › wires real fs operations for the preview-cache inspector (VHS-REQ-662.8)
- `tests/unit/viSemanticMcpServerDeps.test.ts` › buildViSemanticMcpServerDeps preview-cache inspector arrows › runs the list/summarize/search/get inspector arrows against a real cache dir (VHS-REQ-662.8)
