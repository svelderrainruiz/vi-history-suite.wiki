# VHS-REQ-703: VI Preview And Comparison Correlation

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Review Workflow

## Statement

The suite shall correlate a VI semantic comparison with the base and
head preview renders of the same VI into a versioned, dependency-free
correlation model, so a reviewer or agent can cross-reference which changed
surface each preview covers and what changed there. The correlation is a pure,
deterministic, surface-level projection over the comparison model
([[VHS-REQ-702]]) and injected preview references — it performs no rendering, no
runtime work, and no machine-learning inference, and it asserts a correlation
only where one can be established, reporting a changed surface with no available
preview as uncorrelated rather than fabricating a link.

## Acceptance Criteria

- VHS-REQ-703.1: `buildViPreviewComparisonCorrelation` groups the comparison
  model's classified changes by changed surface and, for each surface, records
  the distinct change kinds, the change count, bounded sample change texts, and
  whether the injected base and head preview references are available, marking a
  surface `correlated` only when both a base and a head preview are available;
  the result is a pure deterministic function of the model and preview
  references.
- VHS-REQ-703.2: The correlation is published as the versioned dependency-free
  `vi-history-suite/vi-preview-comparison-correlation@v1` model and its Draft-07
  JSON Schema, validated by the offline `validateViSemanticDocument` subset
  validator, and `renderCorrelationNarrative` produces a cross-referenced
  narrative that cites both the comparison classification and the preview
  availability, honestly naming any changed surface that could not be
  correlated to a base+head preview pair.
- VHS-REQ-703.3: The VI semantic PR-review flow resolves the base/head preview
  references for each completed comparison through an optional injected
  provider and, when a provider is wired, attaches the resulting correlation to
  the completed review entry and surfaces its narrative in the review Markdown
  per changed VI; the correlation is optional and additive, so a review built
  without a preview provider attaches no correlation and renders exactly as
  before.
- VHS-REQ-703.4: A cache-peek preview-pair provider resolves each compared VI's
  base/head preview references from the content-addressed preview cache without
  launching a runtime (a cache-only peek), reporting a preview available only on
  a genuine cache hit and unavailable (never fabricated) on a miss or peek
  error; the base and head sides are resolved independently so one side's miss
  or error never suppresses the other side's hit, and the PR-review CLI wires
  this provider only when preview correlation is explicitly requested.
- VHS-REQ-703.5: The VI semantic PR-review workflow (dispatch and reusable)
  exposes an opt-in `correlate_previews` input paired with a `preview_cache_dir`
  input and, when correlation is requested with a cache directory, checks out
  the PR head so the working-tree preview peek can match and passes
  `--correlate-previews --preview-cache-dir` to the review CLI; correlation is
  off by default and adds no LabVIEW render cost (a cache-only peek), so the
  default review is unchanged.
- VHS-REQ-703.6: The preview-cache warmer accepts an explicit repeatable
  scope (`--vi` / `viFilePaths`) that warms only the listed
  repository-relative VIs instead of enumerating the whole workspace, and the
  reusable review workflow uses it — behind an opt-in
  `auto_warm_changed_previews` input — to render the previews of only the VIs
  changed in the pull request into a temporary cache before the review, so the
  head-side correlation can hit without a pre-existing cache; the warm is
  bounded to the changed VIs, non-fatal on failure, and off by default.
- VHS-REQ-703.7: The review resolves the base-side preview from an
  already-materialized base-revision tree root (the CLI `--base-tree-dir`),
  and the reusable workflow materializes that tree as a detached `git`
  worktree of the base revision and warms the base-present changed VIs into
  the same cache, so BOTH preview sides can hit and a changed surface can be
  cross-referenced against the base and head previews; when no base tree is
  provided the base side stays honestly unavailable (head-only correlation),
  and the base warm is bounded, non-fatal, and off by default.
- VHS-REQ-703.8: A pure renderer produces a deterministic side-by-side surface
  table from the correlation — one row per changed surface with its change
  kinds, change count, and whether the base and head previews are available to
  view it (an unavailable side marked honestly, never fabricated) — and the
  review Markdown renders that table under the correlation narrative when a
  correlation is present; the table is empty when there are no changed
  surfaces and stays surface-level (no pixel-region overlays), so a review
  without correlation is unchanged.
- VHS-REQ-703.9: A pure acceptance predicate grades a rendered LabVIEW HTML
  document against the coordinate-frames export contract — composing the
  shipped island extraction and frames-model build, then requiring the
  `lvr-coordinate-frames` island to be present, parse into a non-empty frames
  model, carry at least one frame with positive width and height, and carry at
  least one frame image — and reports every failure mode with a stable issue
  id; this is the deterministic gate a harness uses to accept the
  still-to-be-authored coordinate-frames emitter that unblocks pixel-precise
  region overlays.
- VHS-REQ-703.10: A pure extractor parses each NI comparison-report detail item
  into a structured record — change type, object kind and quoted name, and the
  diagram coordinate(s) when the item carries them (e.g. `SubVI "X.vi" - added
  at (1570,358)`) — and the semantic comparison model surfaces these as an
  additive, index-aligned `itemGeometry` on each detail section; coordinates
  are recorded in VI diagram coordinate space (never fabricated preview pixels),
  the raw text is always retained, and unrecognized items yield a safe
  `other`-typed record, so a review or model built without the field is
  unchanged.
- VHS-REQ-703.11: The preview-comparison correlation surfaces each changed
  surface's coordinate-bearing per-object changes — change type, object
  kind/name, and diagram coordinate(s) — as an additive, optional,
  bounded `coordinateChanges` list built from the comparison model's detail
  geometry, and the deterministic surface table renders them as a labeled
  diagram-coordinate cell; coordinates are presented as VI diagram-space
  references (never fabricated preview pixels), a surface with no
  coordinate-bearing change renders an em dash in that cell, and a
  correlation built without the field stays valid against the published
  `@v1` schema.
- VHS-REQ-703.12: The VI semantic MCP surface exposes a pure, read-only tool
  that projects a comparison report onto the preview-comparison correlation
  model and returns it to an agent; the caller may supply the base/head
  preview references it already resolved, and omitting them yields a
  surfaces-only correlation with both preview sides marked unavailable; the
  tool renders JSON by default or a narrative-plus-surface-table Markdown on
  request, runs without a comparison runtime or filesystem access, and is
  registered so the tools/list and known-tool guards stay in agreement.
- VHS-REQ-703.13: A VI semantic PR review emits the per-VI preview-comparison
  correlations as a dedicated, first-class, versioned artifact (a
  `vi-history-suite/vi-preview-comparison-correlations@v1` bundle collecting
  each completed VI's correlation model) so a cloud agent can consume the
  correlations directly without parsing the whole review; the artifact is a
  pure, deterministic projection written alongside the review only when at
  least one reviewed VI carries a correlation (and any stale bundle from a
  prior run in a reused output directory is removed when this run has none),
  and its schema is published in the semantic-schema registry — with each
  embedded correlation locked to the correlation schema id — so the offline
  validator accepts a real bundle and rejects a non-correlation payload.
- VHS-REQ-703.14: A pure, dependency-free foundation places a changed object as
  a pixel region on the flat base/head preview rasters using ONLY the three
  existing artifacts (base preview HTML, head preview HTML, and the LabVIEW
  comparison report) with no VI authoring: a PNG-header reader recovers a
  rendered `difference-image`'s intrinsic pixel size without decoding it, and a
  region-correlation model pairs each change's diagram coordinate and pixel
  size with the pixel regions returned by an injected preview-raster locator;
  a change with no located region is retained as diagram-space-only and a
  non-positive-confidence or zero-area placement is dropped, so no pixel
  overlay is ever fabricated. A VI semantic PR review also emits the per-VI
  region correlations as a dedicated, schema-registered
  `vi-history-suite/vi-preview-region-correlations@v2` artifact, written only
  when at least one reviewed VI carries a coordinate-bearing region and removed
  from a reused output directory when this run has none.
- VHS-REQ-703.15: The VI semantic MCP surface exposes a pure, read-only tool
  that projects a comparison report onto the pixel-region correlation model and
  returns it to an agent (JSON by default or a Markdown table on request);
  without an injected preview-raster locator every change is returned
  diagram-space-only, the model's schema is published in the semantic-schema
  registry and advertised as an MCP resource, and the tool is registered so the
  tools/list and known-tool guards stay in agreement.
- VHS-REQ-703.16: A pure, dependency-free builder assembles a reproducible
  labeled corpus sample from the three existing artifacts (base preview HTML,
  head preview HTML, and the comparison report) — the deterministic
  region-correlation body plus provenance naming the VI path, base/head
  revision pair, and observed runtime facts — published as the versioned
  dependency-free vi-history-suite/vi-latent-corpus-sample@v1 model and
  Draft-07 schema (validateViSemanticDocument) and advertised as an MCP
  resource. It records preview availability honestly, ships no model, adds no
  inferred label, and never fabricates a pixel region (diagram-space-only
  without an injected locator), providing the closed-corpus data record the
  gated ML research track ([[ADR-0027]]) depends on. To keep same-named object
  instances uniquely joinable between a correlation entry and its image
  association, each diff-region source carries a stable occurrence key
  (`sourceIndex`, its ordinal in report order); adding that required key bumps
  the pixel-region correlation and correlations-bundle schemas to
  `@v2`.
- VHS-REQ-703.17: The VI semantic PR review emits, opt-in, a first-class
  per-VI corpus-samples artifact — the production surface for the
  corpus-sample builder — assembling a reproducible corpus sample for every
  completed VI (including a no-difference true-negative) into the versioned
  dependency-free vi-history-suite/vi-latent-corpus-samples@v1 bundle
  (Draft-07 schema in the registry, advertised as an MCP resource). Each
  sample records provenance (VI path, the review's base/head revision pair,
  and observed runtime facts) and honest preview availability taken from the
  wired preview-pair provider; the CLI writes it to the output directory only
  when requested and the review has a completed VI, removing a stale bundle
  otherwise. It threads no preview bytes, fabricates no geometry, adds no
  inferred label, and ships no model — the closed-corpus data record the gated
  ML research track ([[ADR-0027]]) depends on.
- VHS-REQ-703.18: The reusable and dispatch VI semantic PR-review workflows
  expose an opt-in input that passes `--emit-corpus-samples` to the review CLI
  so a CI run writes the vi-history-suite/vi-latent-corpus-samples@v1 bundle
  (the `vi-latent-corpus-samples.json` file) into the uploaded review artifact
  (it rides the existing `review-out/**` artifact upload; the output directory
  is already set). Off by default, and emission is deterministic
  post-processing of the review already built, so enabling it adds no LabVIEW
  render cost; the dispatch workflow forwards the input to the reusable one so
  both share a single source of truth.

## Agent Work Scope

- Keep the correlation builder pure, deterministic, and dependency-injected so
  it stays unit-testable without VS Code, a network, or a LabVIEW runtime; do
  not render or read previews in this surface (that is a later iteration).
  Derive pixel-region placement only from the three existing artifacts (base
  preview HTML, head preview HTML, and the comparison report) — do not author a
  coordinate-frames export — and keep the pixel locator an injected boundary.
  Never present a correlation as established when only one or neither preview
  side is available, and never fabricate a pixel region that was not located.

## Implementation References

- `src/semantic/viPreviewComparisonCorrelation.ts`
- `src/semantic/viSemanticSchemas.ts`
- `src/semantic/viSemanticPrReview.ts`
- `src/semantic/viSemanticReviewMarkdown.ts`
- `src/semantic/viPreviewPairProvider.ts`
- `.github/workflows/vi-semantic-pr-review.yml`
- `.github/workflows/vi-semantic-pr-review-callable.yml`
- `src/cli/runViPreviewCacheWarmer.ts`
- `src/reporting/viPreview/coordinateFramesAcceptance.ts`
- `src/dashboard/comparisonDetailItemGeometry.ts`
- `src/semantic/viSemanticComparisonMcp.ts`
- `src/cli/runViSemanticPrReview.ts`
- `src/semantic/viPreviewRegionCorrelation.ts`
- `src/semantic/viLatentCorpusSample.ts`

## Verification References

- `tests/unit/viPreviewComparisonCorrelation.test.ts`
- `tests/unit/viSemanticPrReview.test.ts`
- `tests/unit/viPreviewPairProvider.test.ts`
- `tests/unit/viSemanticPrReviewWorkflow.test.ts`
- `tests/unit/viPreviewCacheWarmerCli.test.ts`
- `tests/unit/coordinateFramesAcceptance.test.ts`
- `tests/unit/comparisonDetailItemGeometry.test.ts`
- `tests/unit/viPreviewRegionCorrelation.test.ts`
- `tests/unit/viLatentCorpusSample.test.ts`
- `tests/unit/viSemanticComparisonMcp.test.ts`
- `tests/unit/runViSemanticPrReview.test.ts`
- `tests/unit/viSemanticSchemas.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/viPreviewComparisonCorrelation.test.ts`
- `tests/unit/viSemanticPrReview.test.ts`
- `tests/unit/viPreviewPairProvider.test.ts`
- `tests/unit/viSemanticPrReviewWorkflow.test.ts`
- `tests/unit/viPreviewCacheWarmerCli.test.ts`
- `tests/unit/coordinateFramesAcceptance.test.ts`
- `tests/unit/comparisonDetailItemGeometry.test.ts`
- `tests/unit/viLatentCorpusSample.test.ts`
- `tests/unit/viSemanticSchemas.test.ts`
- 3 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep the correlation surface-level and deterministic until the
  coordinate-frames preview export (epic #2262 blocker iteration) unlocks
  pixel-precise regions. Keep the model additive and versioned like the
  comparison model, and keep any future ML correlation advisory and
  confidence-labeled, never the source of truth.

## TestID

[[TEST-703]]
