# TEST-662: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viSemanticModel.test.ts tests/unit/viSemanticSchemas.test.ts tests/unit/viComparisonModelCache.test.ts tests/unit/viSemanticHistory.test.ts tests/unit/viRepositoryIndex.test.ts tests/unit/viSemanticMcpServerProvider.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-662.

- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › deriveViChangeSurface › maps Block Diagram Overview to the block-diagram surface
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › deriveViChangeSurface › maps Front Panel Overview to the front-panel surface
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › deriveViChangeSurface › maps Connector pane changed to the connector-pane surface
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › deriveViChangeSurface › maps VI Attribute - Miscellaneous to the vi-attributes surface
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › deriveViChangeSurface › maps Icon and other content to the other surface
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › projects a parsed report onto the versioned semantic model
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › strips NI ordinal prefixes and dedupes repeated section headings in the narrative (VHS-REQ-662.1)
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › reports no differences for an empty comparison report
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › renders a single-surface narrative with singular grammar
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › populates additive change-classification fields (VHS-REQ-702.4)
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › populates additive per-item detail geometry from the comparison text (VHS-REQ-703.10)
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › omits classification detail but stays low-risk when there are no differences (VHS-REQ-702.4)
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › derives changed surfaces from detail headings across multiple surfaces
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › falls back to overview captions when there are no detail sections
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › parses real NI 2026 Q1 container output into an accurate narrative
- `tests/unit/viSemanticModel.test.ts` › viSemanticModel › keeps renderViSemanticNarrative pure and consistent with the built model
- `tests/unit/viSemanticSchemas.test.ts` › viSemanticSchemas registry › publishes schema ids that match the canonical model constants
- `tests/unit/viSemanticSchemas.test.ts` › viSemanticSchemas registry › still validates a legacy @v1 region-correlation document without sourceIndex (VHS-REQ-703.16)
- `tests/unit/viSemanticSchemas.test.ts` › viSemanticSchemas registry › validates a vi-latent-corpus-samples@v1 bundle against its published schema (VHS-REQ-703.17)
- `tests/unit/viSemanticSchemas.test.ts` › viSemanticSchemas registry › validates a preview-comparison correlations bundle against its published schema (VHS-REQ-703.13)
- `tests/unit/viSemanticSchemas.test.ts` › viSemanticSchemas registry › rejects a correlations bundle whose entry is not a correlation document (VHS-REQ-703.13)
- `tests/unit/viSemanticSchemas.test.ts` › validateAgainstJsonSchema › accepts a conforming object
- `tests/unit/viSemanticSchemas.test.ts` › validateAgainstJsonSchema › reports precise, path-qualified errors
- `tests/unit/viSemanticSchemas.test.ts` › validateAgainstJsonSchema › allows undeclared properties for forward compatibility
- `tests/unit/viSemanticSchemas.test.ts` › validateAgainstJsonSchema › treats an explicit undefined optional value as absent
- `tests/unit/viSemanticSchemas.test.ts` › validateAgainstJsonSchema › enforces const
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › validates a real comparison model against its published schema
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › keeps VHS-REQ-702 classification fields additive/optional on @v1
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › documents the additive per-item detail geometry field on the schema (VHS-REQ-703.10)
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › validates a history document
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › validates a repository index document
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › rejects a document whose required field has the wrong type
- `tests/unit/viSemanticSchemas.test.ts` › validateViSemanticDocument › rejects an unknown or missing schema identifier
- `tests/unit/viComparisonModelCache.test.ts` › computeViComparisonModelCacheKey › is a deterministic 64-character hex digest
- `tests/unit/viComparisonModelCache.test.ts` › computeViComparisonModelCacheKey › normalizes backslash paths so a VI has one key across platforms
- `tests/unit/viComparisonModelCache.test.ts` › computeViComparisonModelCacheKey › changes when the path, either signature, or the report type changes
- `tests/unit/viComparisonModelCache.test.ts` › createFileViComparisonModelCache › round-trips a stored model through set then get
- `tests/unit/viComparisonModelCache.test.ts` › createFileViComparisonModelCache › treats a non-64-hex key as a miss and never touches the store
- `tests/unit/viComparisonModelCache.test.ts` › createFileViComparisonModelCache › treats a missing file as a miss
- `tests/unit/viComparisonModelCache.test.ts` › createFileViComparisonModelCache › treats a schema-drifted or malformed stored value as a miss
- `tests/unit/viComparisonModelCache.test.ts` › createFileViComparisonModelCache › is best-effort on write: a failing writeFile never throws into the caller
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › builds a newest-first timeline across adjacent revisions
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › records a blocked step without aborting the timeline
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › reports no comparable history for a single revision
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › caps and floors the revision walk depth
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › rejects a missing repository root or a traversing path
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › rejects a blank relative path
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › counts connector-pane and vi-attributes surface changes and names them in the narrative
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › falls back to the default revision depth when maxRevisions is not finite
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › assigns the default comparison orchestrator when only the history lister is injected
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › falls back to the older git hash when a completed model omits its revisions
- `tests/unit/viSemanticHistory.test.ts` › buildViSemanticHistory › pluralizes the blocked-comparison count when more than one step fails
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › surveys tracked VIs ranked by revision activity
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › selects the most recently changed VI chronologically across timezone offsets
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › caps the number of detailed VIs but reports the true total
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › ranks by revision activity across ALL VIs before capping to maxVis
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › floors maxVis at 1
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › reports no VIs for a repository without any
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › handles a VI with no commit history
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › requires a repository root
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › clamps a non-finite maxVis to the default cap
- `tests/unit/viRepositoryIndex.test.ts` › buildViRepositoryIndex › falls back to the default git history boundaries when deps omit them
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
