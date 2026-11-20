# TEST-712: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/lvkitDiffModel.test.ts tests/unit/lvkitSemanticAdapter.test.ts tests/unit/lvkitLocator.test.ts tests/unit/lvkitCompareViRevisions.test.ts tests/unit/lvkitRealIntegration.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-712.

- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › parses a real change map and normalizes snake_case to camelCase
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › drops null optional fields rather than carrying them
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › rejects non-finite polyline/path coordinates (fail-closed geometry)
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › treats an empty change map as no differences with zero common nodes
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › defaults common_nodes to 0 when absent or invalid
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › falls back to full_id then index for a change with no uid
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › fails closed on a non-object document
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › fails closed when changes is not an array
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffDocument (VHS-REQ-712.1) › fails closed when a change is missing kind or change
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffJson (VHS-REQ-712.1) › parses a JSON string
- `tests/unit/lvkitDiffModel.test.ts` › parseLvkitDiffJson (VHS-REQ-712.1) › fails closed on invalid JSON
- `tests/unit/lvkitSemanticAdapter.test.ts` › formatLvkitChangeAsDetailItem (VHS-REQ-712.2) › renders a subVI add in NI grammar with a coordinate
- `tests/unit/lvkitSemanticAdapter.test.ts` › formatLvkitChangeAsDetailItem (VHS-REQ-712.2) › renders a non-subVI node removal as a Node deletion
- `tests/unit/lvkitSemanticAdapter.test.ts` › formatLvkitChangeAsDetailItem (VHS-REQ-712.2) › renders a wire change and appends lvkit detail
- `tests/unit/lvkitSemanticAdapter.test.ts` › formatLvkitChangeAsDetailItem (VHS-REQ-712.2) › renders a move with from/to when both boxes are present
- `tests/unit/lvkitSemanticAdapter.test.ts` › formatLvkitChangeAsDetailItem (VHS-REQ-712.2) › uses the uid as the name when no label is present
- `tests/unit/lvkitSemanticAdapter.test.ts` › buildViSemanticModelFromLvkitDiff empty diff (VHS-REQ-712.3) › reports no differences with an honest block-diagram scope
- `tests/unit/lvkitSemanticAdapter.test.ts` › buildViSemanticModelFromLvkitDiff rich diff (VHS-REQ-712.3) › projects every change onto the block-diagram surface
- `tests/unit/lvkitSemanticAdapter.test.ts` › buildViSemanticModelFromLvkitDiff rich diff (VHS-REQ-712.3) › parses per-item diagram geometry from the coordinates
- `tests/unit/lvkitSemanticAdapter.test.ts` › buildViSemanticModelFromLvkitDiff rich diff (VHS-REQ-712.3) › classifies subVI changes as dependency and wire changes as behavioral (shared classifier)
- `tests/unit/lvkitSemanticAdapter.test.ts` › buildViSemanticModelFromLvkitDiff rich diff (VHS-REQ-712.3) › records provenance, totals, and an lvkit runtime
- `tests/unit/lvkitSemanticAdapter.test.ts` › buildViSemanticModelFromLvkitDiff modified/moved changes (VHS-REQ-712.3) › tallies modified/moved nodes and omits absent vi paths from the context
- `tests/unit/lvkitSemanticAdapter.test.ts` › formatLvkitChangeAsDetailItem unrecognized kind and verb (VHS-REQ-712.2) › title-cases an unrecognized object kind and preserves an unknown change verb
- `tests/unit/lvkitLocator.test.ts` › locateLvkit resolution order (VHS-REQ-712.4) › honors a VIHS_LVKIT_BIN override that resolves
- `tests/unit/lvkitLocator.test.ts` › locateLvkit resolution order (VHS-REQ-712.4) › fails closed when VIHS_LVKIT_BIN does not resolve
- `tests/unit/lvkitLocator.test.ts` › locateLvkit resolution order (VHS-REQ-712.4) › resolves lvkit on PATH
- `tests/unit/lvkitLocator.test.ts` › locateLvkit resolution order (VHS-REQ-712.4) › falls back to uvx --from lvkit lvkit when only uvx is present
- `tests/unit/lvkitLocator.test.ts` › locateLvkit resolution order (VHS-REQ-712.4) › prefers lvkit on PATH over uvx
- `tests/unit/lvkitLocator.test.ts` › locateLvkit resolution order (VHS-REQ-712.4) › fails closed with a remediation reason when nothing resolves
- `tests/unit/lvkitLocator.test.ts` › defaultResolveExecutable PATH scan (VHS-REQ-712.4) › finds an executable on a scanned PATH directory
- `tests/unit/lvkitLocator.test.ts` › defaultResolveExecutable PATH scan (VHS-REQ-712.4) › resolves an absolute path only when it is an existing regular file
- `tests/unit/lvkitLocator.test.ts` › defaultResolveExecutable PATH scan (VHS-REQ-712.4) › honors the Windows-cased `Path` variable when `PATH` is absent
- `tests/unit/lvkitLocator.test.ts` › defaultResolveExecutable PATH scan (VHS-REQ-712.4) › returns undefined for a relative command when neither PATH nor Path is set
- `tests/unit/lvkitLocator.test.ts` › defaultResolveExecutable PATH scan (VHS-REQ-712.4) › honors Windows executable extensions when running on win32
- `tests/unit/lvkitLocator.test.ts` › locateLvkit default PATH resolver (VHS-REQ-712.4) › uses the built-in resolver when none is injected and fails closed on an empty PATH
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › returns blocked-runtime when lvkit is not available
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › returns blocked-preflight when a revision blob cannot be read
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › returns failed when lvkit exits non-zero, and cleans up the temp dir
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › returns failed when lvkit emits unparsable output
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › returns completed with the shared lvkit-backed model on success
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › detects no changes between two revisions when lvkit emits an empty diff (VHS-REQ-712)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › serializes the lvkit attempt on the shared host-native runtime slot and releases it (VHS-REQ-669)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › derives the shared lock key from the injected local VI Server port (VHS-REQ-669)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › cycle-meters the lvkit attempt and surfaces the measurement in the result runtime (VHS-REQ-669)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › accumulates successive cycles on one provider instance with an inter-cycle gap (VHS-REQ-669)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › runs lvkit diff with json format and the repo search path
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › blocks a repository-escaping relativePath before any read (path traversal)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions provider (VHS-REQ-712.5) › materializes to fixed temp filenames so ref names containing "/" still write
- `tests/unit/lvkitCompareViRevisions.test.ts` › resolveSemanticCompareProvider + env wiring (VHS-REQ-712.4) › selects lvkit only for VIHS_SEMANTICS_PROVIDER=lvkit (case-insensitive)
- `tests/unit/lvkitCompareViRevisions.test.ts` › resolveSemanticCompareProvider + env wiring (VHS-REQ-712.4) › binds compare_vi_revisions to the lvkit provider when selected
- `tests/unit/lvkitCompareViRevisions.test.ts` › resolveSemanticCompareProvider + env wiring (VHS-REQ-712.4) › keeps a labview-backed compare_vi_revisions by default
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions default blob readers (VHS-REQ-712.5) › reads real git blobs via the default reader and completes
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions default blob readers (VHS-REQ-712.5) › reads the working-tree file for the WORKTREE sentinel
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions default blob readers (VHS-REQ-712.5) › truncates a very long lvkit stderr in the failure reason
- `tests/unit/lvkitCompareViRevisions.test.ts` › lvkit compare cache participation (VHS-REQ-712.6) › runs lvkit on a miss and stores the fresh model under a provider-namespaced key
- `tests/unit/lvkitCompareViRevisions.test.ts` › lvkit compare cache participation (VHS-REQ-712.6) › returns the cached model on a hit and never launches lvkit again
- `tests/unit/lvkitCompareViRevisions.test.ts` › lvkit compare cache participation (VHS-REQ-712.6) › keys lvkit models distinctly from the LabVIEW report type so they never collide
- `tests/unit/lvkitCompareViRevisions.test.ts` › lvkit compare cache participation (VHS-REQ-712.6) › skips caching (no get/set) when a content signature cannot be resolved
- `tests/unit/lvkitCompareViRevisions.test.ts` › lvkit compare cache participation (VHS-REQ-712.6) › does not consult a cache when none is supplied (default behavior unchanged)
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions cleanup + error normalization (VHS-REQ-712.5) › removes the temp dir via the default remover when none is injected
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions cleanup + error normalization (VHS-REQ-712.5) › swallows a rejecting temp-dir remover without failing the completed compare
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions cleanup + error normalization (VHS-REQ-712.5) › normalizes a non-Error thrown while reading a revision blob
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions cleanup + error normalization (VHS-REQ-712.5) › maps an Error thrown after the read (temp-dir creation) to lvkit-compare-failed
- `tests/unit/lvkitCompareViRevisions.test.ts` › createLvkitCompareViRevisions cleanup + error normalization (VHS-REQ-712.5) › normalizes a non-Error thrown after the read via String(error)
- `tests/unit/lvkitRealIntegration.test.ts` › real lvkit compare provider integration (VHS-REQ-712) › detects a specific known change (one added "Merge Errors" node) with its exact outcome
- `tests/unit/lvkitRealIntegration.test.ts` › real lvkit compare provider integration (VHS-REQ-712) › reports NO changes when the VI bytes differ but the semantics do not (negative assertion)
- `tests/unit/lvkitRealIntegration.test.ts` › real lvkit compare provider integration (VHS-REQ-712) › reports NO changes for identical revisions (base == selected)
- `tests/unit/lvkitRealIntegration.test.ts` › real lvkit backend served to an agent over MCP compare_vi_revisions (VHS-REQ-712) › returns the real lvkit-backed change to an agent MCP call (provider=lvkit, no LabVIEW)
- `tests/unit/lvkitRealIntegration.test.ts` › real lvkit backend served to an agent over MCP compare_vi_revisions (VHS-REQ-712) › reports no change to an agent MCP call when the edit is semantically empty
