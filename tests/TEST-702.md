# TEST-702: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viChangeClassification.test.ts tests/unit/viSemanticModel.test.ts tests/unit/viSemanticSchemas.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-702.

- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: real NI corpus items (VHS-REQ-702.1) › classifies a subVI add/delete as a dependency change
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: real NI corpus items (VHS-REQ-702.1) › classifies subVI linkage/missing as a dependency change
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: real NI corpus items (VHS-REQ-702.1) › classifies wiring changes as behavioral
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: real NI corpus items (VHS-REQ-702.1) › classifies a constant add as structural (not dependency/cosmetic)
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: taxonomy coverage (VHS-REQ-702.1) › recognizes interface (connector pane / control signature) changes
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: taxonomy coverage (VHS-REQ-702.1) › recognizes cosmetic-only changes
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: taxonomy coverage (VHS-REQ-702.1) › recognizes typedef/class dependency changes
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: taxonomy coverage (VHS-REQ-702.1) › classifies dataflow / structure changes as behavioral
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: taxonomy coverage (VHS-REQ-702.1) › never force-fits unrecognized text (falls back to unknown)
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: taxonomy coverage (VHS-REQ-702.1) › is case-insensitive
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: Phase 5 real-report corpus gaps (VHS-REQ-702.1, #2259/#2260) › classifies node-reconfiguration changes as behavioral
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: Phase 5 real-report corpus gaps (VHS-REQ-702.1, #2259/#2260) › classifies a data-type-name change as interface (matches NI "data type name : changed from" phrasing)
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: Phase 5 real-report corpus gaps (VHS-REQ-702.1, #2259/#2260) › classifies a control-style change as cosmetic
- `tests/unit/viChangeClassification.test.ts` › classifyDetailItem: Phase 5 real-report corpus gaps (VHS-REQ-702.1, #2259/#2260) › does not match "unchanged" as a datatype interface change (#2264)
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: risk aggregation (VHS-REQ-702.2) › is high risk when a high-severity kind (dependency/behavioral/interface) is present
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: risk aggregation (VHS-REQ-702.2) › is medium risk when only structural changes are present
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: risk aggregation (VHS-REQ-702.2) › is low risk for cosmetic-only changes
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: risk aggregation (VHS-REQ-702.2) › is low risk with an explicit rationale when there are no classified items
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: risk aggregation (VHS-REQ-702.2) › does not report unknown items as "cosmetic only" (honesty rationale)
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: confidence (VHS-REQ-702.3) › is high when every item is recognized and NI compared the functional dimension
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: confidence (VHS-REQ-702.3) › is low when any item is unrecognized
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: confidence (VHS-REQ-702.3) › is low when a block-diagram functional claim is not corroborated by NI attributes
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: confidence (VHS-REQ-702.3) › is low when there is nothing to classify
- `tests/unit/viChangeClassification.test.ts` › deriveChangeClassification: confidence (VHS-REQ-702.3) › preserves per-item surface + text alongside the kind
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
