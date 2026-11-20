# TEST-610

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/dashboardEtaAccuracy.test.ts tests/unit/niComparisonReportParser.test.ts tests/unit/comparisonReportArchive.test.ts tests/unit/dashboardLatestRun.test.ts tests/unit/multiReportDashboard.test.ts tests/unit/multiReportDashboardAction.test.ts tests/unit/retainedDashboardEvidence.test.ts tests/unit/reviewDecisionRecord.test.ts tests/unit/reviewScenarioSupportPolicy.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-610.

- `tests/unit/dashboardEtaAccuracy.test.ts` › dashboardEtaAccuracy › derives pair-level estimates and remaining duration only from completed pairs (VHS-REQ-610.4)
- `tests/unit/dashboardEtaAccuracy.test.ts` › dashboardEtaAccuracy › retains pair-level ETA samples and summary metrics (VHS-REQ-610.4)
- `tests/unit/dashboardEtaAccuracy.test.ts` › dashboardEtaAccuracy › retains a not-yet-measurable record when pairs were prepared but none had an estimate yet
- `tests/unit/dashboardEtaAccuracy.test.ts` › dashboardEtaAccuracy › retains excluded prepared pairs outside the eta-eligible sample set
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportHtml › extracts overview images, included attributes, and detailed sections from an NI report (VHS-REQ-610.3)
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportHtml › decodes named, numeric, and non-breaking-space entities without double-decoding (VHS-REQ-610.3)
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportFile (VHS-REQ-610.3) › parses a report read through the injected readFile boundary
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportFile (VHS-REQ-610.3) › reads a real on-disk report with the default fs.readFile
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportHtml edge cases (VHS-REQ-610.3) › yields no detail sections when the report omits the Detailed Information header
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportHtml edge cases (VHS-REQ-610.3) › keeps a detail section that has items but an empty heading
- `tests/unit/niComparisonReportParser.test.ts` › parseNiComparisonReportHtml edge cases (VHS-REQ-610.3) › leaves out-of-range numeric and unknown named entities un-decoded
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › builds deterministic archive plans from pair selection
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › content-addresses the pair-ID for working-tree snapshots (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › archives available source artifacts and writes source-record metadata (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › appends to the working-tree snapshot index and garbage-collects evicted archives (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › does not write a snapshot index for a committed comparison (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › archives single-file reports without creating a sibling assets directory (VHS-REQ-640)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › maps report filenames to their assets directory name (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › builds a record-based archive plan content-addressed by the worktree snapshot id (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › throws when a record carries no storage root (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › locates the worktree snapshot index for POSIX and Windows-style storage roots (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › reads an archived source record, returning undefined when none is retained (VHS-REQ-610.5)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › self-evicts and garbage-collects the just-written snapshot when retention is disabled (VHS-REQ-641.7)
- `tests/unit/comparisonReportArchive.test.ts` › comparisonReportArchive › recovers from a corrupt worktree snapshot index by starting fresh (VHS-REQ-641.7)
- `tests/unit/dashboardLatestRun.test.ts` › dashboardLatestRun › builds latest-run artifact path and attaches eta context (VHS-REQ-610.5)
- `tests/unit/dashboardLatestRun.test.ts` › dashboardLatestRun › records dashboard latest-run summary and artifact paths (VHS-REQ-610.5)
- `tests/unit/dashboardLatestRun.test.ts` › dashboardLatestRun › builds a windows-style latest-run path and a bare relative path (VHS-REQ-610.5)
- `tests/unit/dashboardLatestRun.test.ts` › dashboardLatestRun › omits the eta accuracy path and optional records when no eta/preparation/experiment is supplied (VHS-REQ-610.5)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › decodes single-file report data-URI overview images into dashboard PNG assets (VHS-REQ-640)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › discovers retained working-tree snapshots from the per-VI index and flags them non-reproducible (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › ignores a missing working-tree snapshot index without error (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › parses the report and lists multiple retained working-tree snapshots (VHS-REQ-641.7)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › surfaces overview images that cannot be materialized for single-file reports (VHS-REQ-640)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › concentrates generated, blocked, and missing retained evidence into the dashboard record and HTML (VHS-REQ-610.1, VHS-REQ-610.2, VHS-REQ-610.3, VHS-REQ-610.5)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › degrades a single malformed retained source-record without aborting the whole dashboard (#2111)
- `tests/unit/multiReportDashboard.test.ts` › multi-report dashboard evidence concentration (VHS-REQ-610) › renders preparation and ETA evidence without mutating the retained dashboard record (VHS-REQ-610.4)
- `tests/unit/multiReportDashboard.test.ts` › renderMultiReportDashboardHtml missing commit-window hashes (VHS-REQ-610.4) › renders 'none' for an absent newest/oldest retained hash
- `tests/unit/multiReportDashboardAction.test.ts`
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › imports compatible retained proof evidence while ignoring malformed and incompatible manifests (VHS-REQ-610.6)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › does not overwrite existing retained archive records in the current storage root
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › reports zero candidates when no dashboard manifests are discovered (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › walks retained search trees skipping noise directories and unreadable roots (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › prefers the higher-priority candidate when retained evidence quality ties (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › imports host-workspace evidence when the candidate repository URL matches (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › rejects host-workspace candidates that fail url, root, or repository checks (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › rejects incompatible commit windows across all guard branches (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › excludes self storage, relative-path mismatches, and unmatched repositories (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › skips malformed and hash-mismatched retained source records (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › copies the full retained artifact set including runtime logs and report assets (VHS-REQ-610.6)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › classifies not-available and plain retained pairs as blocked imports (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › discovers a manifest when a workspace-storage directory is passed directly (VHS-REQ-610)
- `tests/unit/retainedDashboardEvidence.test.ts` › retained dashboard evidence seeding (VHS-REQ-610) › builds default search roots from home directories when none are provided (VHS-REQ-610)
- `tests/unit/reviewDecisionRecord.test.ts` › review decision records (VHS-REQ-610 supporting evidence) › persists JSON and Markdown decision records with pairwise and missing evidence facts
- `tests/unit/reviewDecisionRecord.test.ts` › review decision records (VHS-REQ-610 supporting evidence) › creates a decision record action result after validating dashboard scenario evidence
- `tests/unit/reviewDecisionRecord.test.ts` › review decision records (VHS-REQ-610 supporting evidence) › reports scenario contract mismatches instead of writing a decision record
- `tests/unit/reviewDecisionRecord.test.ts` › buildReviewDecisionRecordArtifactPlan › nests the decision directory under the dashboard artifact plan ids and derives file paths
- `tests/unit/reviewDecisionRecord.test.ts` › buildReviewDecisionRecordArtifactPlan › is deterministic for identical inputs and differs when the reviewer changes
- `tests/unit/reviewDecisionRecord.test.ts` › buildReviewDecisionRecordArtifactPlan › folds empty commit-window hashes into the decision id without throwing
- `tests/unit/reviewDecisionRecord.test.ts` › renderReviewDecisionRecordMarkdown and persist default branches › renders "- none" for empty pairwise reports, missing facts, and issues, and "none" harness
- `tests/unit/reviewDecisionRecord.test.ts` › renderReviewDecisionRecordMarkdown and persist default branches › renders the "no" follow-up branch when no additional work is required
- `tests/unit/reviewDecisionRecord.test.ts` › renderReviewDecisionRecordMarkdown and persist default branches › renders the populated list and "yes" follow-up branches
- `tests/unit/reviewDecisionRecord.test.ts` › renderReviewDecisionRecordMarkdown and persist default branches › persistReviewDecisionRecord applies the follow-up defaults when optional fields are omitted
- `tests/unit/reviewScenarioSupportPolicy.test.ts` › review scenario registry and repository support policy (VHS-REQ-610 supporting evidence) › classifies upstream, fork, local fixture, generic, and repo-agnostic support tiers
- `tests/unit/reviewScenarioSupportPolicy.test.ts` › review scenario registry and repository support policy (VHS-REQ-610 supporting evidence) › normalizes and classifies www.github.com remotes as canonical GitHub (VHS-REQ-610 supporting evidence)
- `tests/unit/reviewScenarioSupportPolicy.test.ts` › review scenario registry and repository support policy (VHS-REQ-610 supporting evidence) › selects review scenarios and reports evidence contract mismatches
