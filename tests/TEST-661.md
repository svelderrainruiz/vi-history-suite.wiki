# TEST-661: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viSemanticPrReviewWorkflow.test.ts tests/unit/viSemanticReviewOnPrTemplate.test.ts tests/unit/viSemanticNoChangeDetection.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-661.

- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › is manual-only and cannot run on pull requests or pushes (VHS-REQ-661.1)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › exposes the review inputs with read-only permissions (VHS-REQ-661.2)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › delegates to the reusable review workflow with the trusted-ref guard enforced (VHS-REQ-661)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › forwards the publish_images input to the reusable workflow (VHS-REQ-661.11)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › forwards the create_commit_status input to the reusable workflow (VHS-REQ-661.12)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › forwards the preview-correlation inputs to the reusable workflow (VHS-REQ-703.5)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › forwards the auto-warm-changed-previews input to the reusable workflow (VHS-REQ-703.6)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › forwards the base_tree_dir input to the reusable workflow (VHS-REQ-703.7)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › forwards the emit_corpus_samples input to the reusable workflow (VHS-REQ-703.18)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review dispatch workflow (VHS-REQ-661) › never references vagrant (VHS-REQ-661.6)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › is callable-only and cannot run on pull requests or pushes (VHS-REQ-661.1)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › declares the review inputs, the required token secret, and read-only permissions (VHS-REQ-661.2)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › fails closed to trusted refs (gated by enforce_trusted_ref) before using the cross-repo token (VHS-REQ-661.2)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › runs on a GitHub-hosted runner and pulls the LabVIEW image as a fail-fast gate (VHS-REQ-661.3)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › resolves the merge-base range and runs the docker-backed review CLI (VHS-REQ-661.4)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › fetches the PR head via refs/pull/<n>/head and cross-checks it against the API head (VHS-REQ-661.4)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › announces a review-in-progress comment before the comparison (VHS-REQ-661.9)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › supports opt-in inline diff-image publishing gated on a workflow input (VHS-REQ-661.11)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › supports opt-in commit-status creation gated on a workflow input (VHS-REQ-661.12)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › supports opt-in preview correlation gated on a cache directory (VHS-REQ-703.5)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › auto-warms the changed VIs into a temp cache when correlation has no explicit cache dir (VHS-REQ-703.6)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › materializes the base revision and warms its previews for base-side correlation (VHS-REQ-703.7)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › emits the corpus-samples artifact when the opt-in input is set (VHS-REQ-703.18)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › pins the tool checkout to the reusable workflow own SHA via the job context (VHS-REQ-661.7)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › passes the canonical <version>-linux tag to the CLI so a non-default image is not silently defaulted (VHS-REQ-661.4)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › stages the docker comparison under the runner temp so snap Docker can bind-mount it (VHS-REQ-661.4)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › posts with the cross-repo secret token as GH_TOKEN and upserts a sticky comment (VHS-REQ-661.5)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › uploads the review artifact and never references vagrant (VHS-REQ-661.6)
- `tests/unit/viSemanticPrReviewWorkflow.test.ts` › VI semantic PR review reusable workflow (VHS-REQ-661) › orders the steps guard -> checkout -> node -> prereq -> install -> compile -> clone -> review -> upload
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts` › VI semantic review consumer auto-trigger template (VHS-REQ-661) › triggers on pull_request_target so it can dispatch for fork PRs (VHS-REQ-661.8)
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts` › VI semantic review consumer auto-trigger template (VHS-REQ-661) › never checks out or runs the untrusted PR code (dispatch only) (VHS-REQ-661.8)
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts` › VI semantic review consumer auto-trigger template (VHS-REQ-661) › gates on the real repo permission, not the unreliable author_association (VHS-REQ-661.8)
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts` › VI semantic review consumer auto-trigger template (VHS-REQ-661) › authenticates the permission gate with the consumer repo GITHUB_TOKEN, not the dispatch token (VHS-REQ-661.8)
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts` › VI semantic review consumer auto-trigger template (VHS-REQ-661) › reads read-only permissions and uses the least-privilege dispatch secret (VHS-REQ-661.8)
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts` › VI semantic review consumer auto-trigger template (VHS-REQ-661) › gates the dispatch step on the trust output and never references vagrant (VHS-REQ-661.8)
- `tests/unit/viSemanticNoChangeDetection.test.ts` › viHasNoItemizedChanges › flags an overview-only difference with zero itemized detail items
- `tests/unit/viSemanticNoChangeDetection.test.ts` › viHasNoItemizedChanges › does not flag a model with itemized detail changes
- `tests/unit/viSemanticNoChangeDetection.test.ts` › viHasNoItemizedChanges › does not flag a genuine no-difference model
- `tests/unit/viSemanticNoChangeDetection.test.ts` › viHasNoItemizedChanges › does not flag an attribute-only change (renders as detail items)
- `tests/unit/viSemanticNoChangeDetection.test.ts` › detectNoItemizedChangeVis › returns only the completed, no-itemized-change VIs in review order
- `tests/unit/viSemanticNoChangeDetection.test.ts` › detectNoItemizedChangeVis › returns an empty array when every changed VI has real differences
- `tests/unit/viSemanticNoChangeDetection.test.ts` › detectNoItemizedChangeVis › ignores blocked or failed entries (an unknown is not a no-change signal)
