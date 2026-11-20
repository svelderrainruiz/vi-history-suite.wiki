# VHS-REQ-712: LabVIEW-Free lvkit Semantic Comparison Backend

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Review Workflow

## Statement

The toolset shall provide a LabVIEW-free semantic VI comparison
backend, built on the clean-room lvkit VI parser, that projects a lvkit change
map onto the shared VI semantic comparison model so the agent MCP surface can
produce a block-diagram semantic comparison without a LabVIEW runtime, while
the LabVIEW-backed preview and comparison report remain the visual artifacts.

## Acceptance Criteria

- A pure parser reads a `lvkit diff --format json` document into a typed
  record, normalizing lvkit's snake_case change fields to a camelCase model and
  preserving an unrecognized change kind or action verbatim, and fails closed
  on a non-object document, a missing changes array, or a change missing its
  kind or its action, so a malformed backend response is an explicit error
  rather than a silently empty comparison.
- Each lvkit change is formatted into the NI comparison-report detail-item
  grammar (object kind, quoted name, change verb, and diagram coordinate) so
  the shared geometry parser and change classifier read it unchanged, with
  subVI node changes classified as dependency, wire changes as behavioral, and
  other node changes as structural.
- A pure adapter projects the parsed lvkit document onto the shared
  `vi-history-suite/vi-semantic-comparison@v1` model, recording the runtime
  provider as lvkit, marking the block diagram included and the front-panel,
  connector-pane, and VI-attribute surfaces excluded as the honest structural
  scope of a LabVIEW-free diff, and deriving the shared classification, totals,
  and narrative, so every MCP semantic tool, cache, and validator consumes one
  model shape regardless of backend.
- A lvkit executable locator resolves how to invoke lvkit — an explicit
  `VIHS_LVKIT_BIN` override, then `lvkit` on PATH, then `uvx --from lvkit
  lvkit` — through an injectable PATH probe, failing available-false with a
  remediation reason when none resolve; and the MCP server selects the backend
  from the environment (`VIHS_SEMANTICS_PROVIDER=lvkit`) so the per-repo opt-in
  binds `compare_vi_revisions` to the lvkit provider without changing any other
  tool.
- A lvkit compare provider matching the `compareViRevisions` signature
  materializes the two revisions' VI bytes (a git blob, or the working-tree
  file for the working-tree sentinel), runs `lvkit diff --format json` through
  an injectable process boundary, and returns a typed result — blocked when
  lvkit is absent or a revision cannot be read, failed when lvkit errors or
  emits unparsable output, and completed with the shared semantic model on
  success — always removing its temporary files.
- The lvkit compare provider participates in the shared content-addressed
  comparison-model cache ([[VHS-REQ-662]].8) it is handed, resolving each side's
  commit signature to reuse a stored model on a hit (skipping the lvkit run)
  and to store a fresh model on success, under a provider-namespaced cache key
  that can never collide with a LabVIEW-produced model in the shared cache
  directory, and caching engages only when a cache is supplied and both
  signatures resolve so a working-tree comparison (no reproducible commit id)
  is never cached.

## Agent Work Scope

- Keep the parser and adapter pure and dependency-free so the semantic contract
  is unit tested without lvkit, LabVIEW, or Python; a maintainer `.cjs` driver
  runs the real `lvkit diff` and feeds its output through the shipped adapter
  for evidence. This backend reads VI bytes through lvkit and never authors
  `.vi` binaries; the LabVIEW-backed preview and comparison report remain the
  visual artifacts.

## Implementation References

- `docs/architecture/adr/ADR-0031-labview-free-lvkit-semantic-backend.md`
- `src/semantic/lvkit/lvkitDiffModel.ts`
- `src/semantic/lvkit/lvkitSemanticAdapter.ts`
- `src/semantic/lvkit/lvkitLocator.ts`
- `src/semantic/lvkit/lvkitCompareViRevisions.ts`

## Verification References

- `tests/unit/lvkitDiffModel.test.ts`
- `tests/unit/lvkitSemanticAdapter.test.ts`
- `tests/unit/lvkitLocator.test.ts`
- `tests/unit/lvkitCompareViRevisions.test.ts`
- `tests/unit/lvkitRealIntegration.test.ts`

## Evidence Files

- `tests/unit/lvkitDiffModel.test.ts`
- `tests/unit/lvkitSemanticAdapter.test.ts`
- `tests/unit/lvkitLocator.test.ts`
- `tests/unit/lvkitCompareViRevisions.test.ts`
- `tests/unit/lvkitRealIntegration.test.ts`

## Change Guidance

- Evolve the parser and adapter additively (lvkit document schema id
  `vi-history-suite/lvkit-diff@v1`); keep the projected model on the shared
  `vi-semantic-comparison@v1` schema and keep the block-diagram-only scope
  honest (never claim front-panel or attribute coverage lvkit does not have).
  The backend is bound into the MCP compare seam behind the
  `VIHS_SEMANTICS_PROVIDER` opt-in; keep the VI preview and comparison report
  on the LabVIEW/Docker runtime.

## TestID

[[TEST-712]]
