# VHS-REQ-661: On-Demand VI Semantic PR Review Workflow

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

VI semantic PR review automation shall run against any target
repository and pull request on a GitHub-hosted Linux runner (docker provided),
pull the NI LabVIEW image, post the result as a sticky comment on the target
pull request using a cross-repository token supplied through a secret, and
expose the review logic through a reusable `workflow_call` unit so any LabVIEW
repository can consume the same source of truth as the maintainer dispatch.

## Acceptance Criteria

- VHS-REQ-661.1: The workflow triggers only through `workflow_dispatch` and
  never through `pull_request` or `push`, so running untrusted target-repo VIs
  in a LabVIEW container is always a deliberate maintainer action.
- VHS-REQ-661.2: The workflow exposes `repository`, `pr_number`, and
  `container_image_version` dispatch inputs, grants read-only repository
  contents permission, and fails closed to trusted `vi-history-suite` refs
  before the privileged cross-repository token can be used.
- VHS-REQ-661.3: The workflow runs on a GitHub-hosted `ubuntu-latest` runner
  and, as a fail-fast gate, verifies docker is available and pulls the
  `nationalinstruments/labview:<version>-linux` image.
- VHS-REQ-661.4: The workflow clones the target repository, resolves the
  review range as the merge-base of the PR base branch and the PR head commit,
  and invokes `runViSemanticPrReview` over that range with the docker runtime
  provider, passing the canonical `<version>-linux` container tag (the runtime
  locator falls back to the default image for a bare version, so a non-default
  `container_image_version` would otherwise run the wrong image). The PR head
  is fetched via the canonical `refs/pull/<n>/head` ref (which the base repo
  serves even for fork PRs whose head is not directly fetchable by SHA) and
  cross-checked against the API head, failing closed on a mismatch. The docker
  comparison stages under the runner workspace temp (`$RUNNER_TEMP`) rather
  than the default `/tmp`, so a snap-packaged Docker daemon (which uses a
  private `/tmp` mount namespace) can bind-mount the staging tree into the
  LabVIEW container.
- VHS-REQ-661.5: Posting to the target pull request uses a cross-repository
  token supplied through a secret (`VI_REVIEW_TARGET_TOKEN`) passed as
  `GH_TOKEN`, and the sticky comment is upserted by the hidden marker so
  re-runs update the existing comment in place rather than adding new ones.
- VHS-REQ-661.6: The workflow uploads the produced review artifact
  (`review-out/**`) and contains no `vagrant` reference ([[VHS-REQ-599]]
  alignment).
- VHS-REQ-661.7: The review steps live in a reusable `workflow_call` workflow
  (`vi-semantic-pr-review-callable.yml`) that declares the review inputs and
  the required `VI_REVIEW_TARGET_TOKEN` secret and gates the trusted-ref guard
  on an `enforce_trusted_ref` input; the maintainer `workflow_dispatch`
  workflow delegates to it with the guard enforced, and an external LabVIEW
  repository can call it directly with its own runner and token.
- VHS-REQ-661.8: A consumer auto-trigger template
  (`docs/consumer-workflows/vi-semantic-review-on-pr.yml`) lets any LabVIEW
  repository run the review automatically on every pull request (including
  fork PRs) with no comment or label: it triggers on `pull_request_target`,
  never checks out or runs the untrusted PR code (it only dispatches the
  review in vi-history-suite), gates the dispatch on the PR author's real
  repository permission resolved via the API (not the event payload's
  `author_association`, which reports `CONTRIBUTOR` for fork PRs even for org
  members), grants read-only permissions, and uses a least-privilege
  `VI_REVIEW_DISPATCH_TOKEN` (never the target-write token).
- VHS-REQ-661.9: The reusable workflow announces a "review in progress" sticky
  comment (via the CLI `--announce-start` flag) before the container-backed
  comparison, so a reviewer sees the review was triggered during the
  multi-minute run; the final review upserts over it by the shared marker
  (one comment), and a run that never completes leaves the pending state as an
  actionable signal.
- VHS-REQ-661.10: When writing artifacts to an output directory, the CLI
  copies each completed VI's self-contained comparison report (which embeds
  the rendered block-diagram/front-panel difference images) into a `reports/`
  subdirectory, so the uploaded review artifact carries the full visual diff
  and not only the narrative summary. A `--from-file` post skips this, since
  its saved report paths are stale temp locations from the original run.
- VHS-REQ-661.11: With the CLI `--publish-images` flag (post mode only), the
  review uploads each changed VI's overview difference images (the block-
  diagram/front-panel comparison shots embedded as `data:` URIs in the
  self-contained report) to an assets branch in the target repository via the
  GitHub contents API and embeds the hosted image URLs as a collapsed
  visual-diff gallery in the sticky comment, since GitHub strips `data:` image
  URIs from rendered comments. Image hosting requires a token with
  `contents: write`; a hosting failure is best-effort and never blocks the
  textual review from posting. For a private target repository the hosted raw
  image URLs do not render inline in the rendered comment; the uploaded
  review artifact still carries the full visual diff as the fallback.
- VHS-REQ-661.12: With the CLI `--commit-status` flag (exposed as the optional
  `create_commit_status` workflow input), the review posts a "VI Semantic
  Review" GitHub commit status on the PR head commit so the result is a
  branch-protection-gateable status on the pull request: `success` when the
  review completed (differences are informational, and a partial review is
  still success) and `failure` only when `--fail-on-incomplete` is set and a
  changed VI was not compared. A commit status (unlike a check run, which only
  a GitHub App can create) works with a plain token that has `statuses: write`,
  matching the PAT-based token model; a status failure is best-effort and
  never blocks the textual review.
- VHS-REQ-661.13: The rendered review surfaces the [[VHS-REQ-702]] change
  classification for each compared VI: the per-VI result table includes a Risk
  column showing the risk level and change kinds (with an explicit
  low-confidence marker when the classification confidence is low), the per-VI
  detail block lists the change kinds and the risk level with its rationale,
  and the aggregate narrative appends a risk roll-up counting the changed VIs
  by risk level. The classification fields are optional (additive on `@v1`), so
  a review whose models carry no classification renders exactly as before.
- VHS-REQ-661.14: The review detects and calls out the VIs that appear changed
  in Git but whose completed comparison itemized no differences — typically a
  file re-saved/recompiled with different bytes but an identical front panel
  and block diagram. The signal is a completed comparison whose semantic model
  reports an overview-level difference yet zero itemized detail items
  (`detailItemCount === 0`); such VIs are labeled "No itemized changes" in the
  summary table and named in a callout so a reviewer can discount Git
  false-positives at a glance. Because the model deliberately treats the
  always-present overview snapshots as a difference (a detail-less difference
  can still be a genuine overview-only visual change), the callout is a hint,
  not a claim of semantic equality: the per-VI evidence (narrative and visual
  diff gallery) is preserved, never suppressed, so a real overview-only change
  stays reviewable. Attribute-only changes render as detail items and are
  therefore not flagged.

## Agent Work Scope

- Change the workflow YAML and its static contract test together. Keep the
  workflow thin CI plumbing around the already-shipped
  `runViSemanticPrReview` CLI; do not add a review engine to the workflow.
  Keep the runner docker-based (not host LabVIEW) as the counterpart to the
  host-LabVIEW maintainer workflow ([[VHS-REQ-652]]).

## Implementation References

- `.github/workflows/vi-semantic-pr-review.yml`
- `.github/workflows/vi-semantic-pr-review-callable.yml`
- `docs/consumer-workflows/vi-semantic-review-on-pr.yml`
- `src/cli/runViSemanticPrReview.ts`
- `src/semantic/viSemanticPrReview.ts`
- `src/semantic/stickyPrComment.ts`
- `src/semantic/viSemanticReviewMarkdown.ts`
- `src/semantic/viSemanticNoChangeDetection.ts`
- `src/semantic/viComparisonReportImages.ts`
- `src/semantic/viReviewCommitStatus.ts`

## Verification References

- `tests/unit/viSemanticPrReviewWorkflow.test.ts`
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts`
- `tests/unit/viSemanticReviewMarkdown.test.ts`
- `tests/unit/viSemanticNoChangeDetection.test.ts`
- `tests/unit/viComparisonReportImages.test.ts`
- `tests/unit/viReviewCommitStatus.test.ts`
- `tests/unit/viSemanticPrReview.test.ts`
- `tests/unit/stickyPrComment.test.ts`
- `tests/unit/runViSemanticPrReview.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `manual:vi-semantic-pr-review-workflow-dispatch`

## Evidence Files

- `tests/unit/viSemanticPrReviewWorkflow.test.ts`
- `tests/unit/viSemanticReviewOnPrTemplate.test.ts`
- `tests/unit/viSemanticNoChangeDetection.test.ts`
- 1 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Never add a `pull_request` or `push` trigger; the LabVIEW container runs
  untrusted target-repo VIs and must stay a deliberate maintainer dispatch.
  Keep the cross-repo token in a secret, never in the workflow's own
  `GITHUB_TOKEN`, and never reference `vagrant`.

## TestID

[[TEST-661]]
