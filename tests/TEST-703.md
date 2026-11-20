# TEST-703: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viPreviewComparisonCorrelation.test.ts tests/unit/viSemanticPrReview.test.ts tests/unit/viPreviewPairProvider.test.ts tests/unit/viSemanticPrReviewWorkflow.test.ts tests/unit/viPreviewCacheWarmerCli.test.ts tests/unit/coordinateFramesAcceptance.test.ts tests/unit/comparisonDetailItemGeometry.test.ts tests/unit/viLatentCorpusSample.test.ts tests/unit/viSemanticSchemas.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-703.

- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › correlates each changed surface with an available base+head preview pair
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › honestly reports an uncorrelated surface when no preview is available
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › narrative cites both comparison and preview evidence and names uncorrelated surfaces (VHS-REQ-703.2)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › reports a partial correlation when only one preview side is available
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › handles a comparison with no differences
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › is deterministic (same inputs => identical correlation)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › produces a document that validates against the published @v1 schema (VHS-REQ-703.2)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation (VHS-REQ-703.1) › falls back to detail sections for counts/samples when classification is absent (VHS-REQ-703.2)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › renders a per-surface table with change kinds, counts, and both preview sides
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › honestly marks an unavailable preview side with an em dash
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › shows an em dash for a surface with no classified change kinds
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › returns an empty string when there are no differences
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › escapes pipe and backslash characters that could break the table
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › surfaces per-object diagram coordinates honestly, bounded and labeled (VHS-REQ-703.11)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › omits coordinateChanges when no detail item carries a coordinate (VHS-REQ-703.11)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › renders both endpoints of a moved object as from→to (VHS-REQ-703.11)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › summarizes more than three coordinate changes with a bounded "+N more" suffix (VHS-REQ-703.11)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable (VHS-REQ-703.8) › labels a coordinate change by its change type when object name and kind are absent (VHS-REQ-703.11)
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation defensive and multi-surface branches (VHS-REQ-703) › tolerates a model whose classification and detailSections are not arrays
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › buildViPreviewComparisonCorrelation defensive and multi-surface branches (VHS-REQ-703) › skips detail sections of other surfaces and tolerates a matching section with no itemGeometry
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationNarrative unclassified risk (VHS-REQ-703.2) › labels a difference with no risk level as 'unclassified'
- `tests/unit/viPreviewComparisonCorrelation.test.ts` › renderCorrelationSurfaceTable move-source-only coordinate (VHS-REQ-703.11) › renders the source point when a move records only its origin
- `tests/unit/viSemanticPrReview.test.ts`
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › maps a genuine cache hit to an available reference with revision/key/image count
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › reports a cache miss as honestly unavailable (never fabricated)
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › resolves base and head independently — one side missing never suppresses the other
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › treats a peek that throws as unavailable for that side only
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › omits cacheKey/inlineImageCount when the peek does not supply them
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › drops a non-integer or negative inlineImageCount (schema requires integer)
- `tests/unit/viPreviewPairProvider.test.ts` › createCachePeekPreviewPairProvider (VHS-REQ-703.4) › passes the repository root, relative path, and per-side revision to the peek
- `tests/unit/viSemanticPrReviewWorkflow.test.ts`
- `tests/unit/viPreviewCacheWarmerCli.test.ts`
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › rejects HTML with no island (the current shipped export)
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › rejects an island whose JSON does not parse
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › rejects an island that parses but has an empty frames array
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › rejects frames with no real geometry (all-zero rectangles)
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › rejects frames with geometry but no images
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › rejects frames whose only image is an empty base64 payload (prefix-only data URI)
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › reports an empty-body island tag as present-but-unparseable, not absent
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › accepts a valid island with geometry and images
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › accepts the bare frames-array top-level shape too
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland (VHS-REQ-703.9) › describes an accepted and a rejected assessment for harness output
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland non-string and bare-base64 branches (VHS-REQ-703.9) › treats non-string HTML as an absent island without throwing
- `tests/unit/coordinateFramesAcceptance.test.ts` › assessCoordinateFramesIsland non-string and bare-base64 branches (VHS-REQ-703.9) › counts a bare (non-data-URI) base64 frame image as a real image
- `tests/unit/coordinateFramesAcceptance.test.ts` › describeCoordinateFramesAssessment island-present rejection (VHS-REQ-703.9) › describes a present-but-unacceptable island (geometry, no image)
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › extracts kind, name, change type, and coordinate from a real "added at" item
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › extracts a real "deleted at" SubVI item
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › handles a kind-only item with no name or coordinate
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › handles a bare descriptor with no kind, name, action, or coordinate
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › parses a move with from/to coordinates
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › tolerates whitespace inside the coordinate token
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › returns a safe record for empty or non-string input
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › never loses the raw text
- `tests/unit/comparisonDetailItemGeometry.test.ts` › parseComparisonDetailItemGeometry (VHS-REQ-703.10) › maps an array and reports coordinate presence
- `tests/unit/comparisonDetailItemGeometry.test.ts` › toPoint numeric guard (VHS-REQ-703.10) › returns undefined when a captured coordinate group is not a finite number
- `tests/unit/comparisonDetailItemGeometry.test.ts` › toPoint numeric guard (VHS-REQ-703.10) › returns the point for a valid numeric match and undefined for no match
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › round-trips provenance and marks the comparison report always available
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › reports preview availability honestly from the supplied preview images
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › validates against the published vi-latent-corpus-sample@v1 schema
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › yields an empty-but-valid sample for a no-difference model
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › keeps changes diagram-space-only when no locator is injected (no fabricated pixels)
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › keeps same-name object occurrences uniquely joinable via sourceIndex
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › carries the association occurrence key matching its correlation entry
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › takes preview availability from provider metadata when supplied (VHS-REQ-703.17)
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › keeps preview image counts consistent with availability (VHS-REQ-703.17)
- `tests/unit/viLatentCorpusSample.test.ts` › buildViLatentCorpusSample (VHS-REQ-703.16) › omits unobserved runtime facts rather than serializing undefined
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
