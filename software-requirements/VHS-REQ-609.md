# VHS-REQ-609: Governed Branch Promotion And Marketplace Release Automation

## Status

Active

## Parent

VHS-SYS-REQ-016

## Area

CI And Developer Environment

## Statement

Hosted automation shall enforce governed branch promotion and
publish Marketplace releases only from exact release tags on `main` via a
manual dispatch that an authorized agent is responsible for performing, with
no automatic trigger.

## Acceptance Criteria

- Hosted CI admits pull requests to `main` only from `release/vX.Y.Z` or
  `hotfix/vX.Y.Z` branches.
- Hosted CI admits pull requests to `develop` from `feature/*`,
  `release/vX.Y.Z`, `hotfix/vX.Y.Z`, or `main` back-sync
  branches.
- The Marketplace release workflow uses the protected
  `marketplace-release` environment.
- The Marketplace release workflow fails closed unless the ref is an exact
  `vX.Y.Z` tag, the package version matches the tag, and the tag commit is
  reachable from `origin/main`.
- The Marketplace release workflow runs install, typecheck, unit tests, and
  package commands before publication.
- Marketplace publication uses the pinned VSCE wrapper and verifies the live
  Marketplace listing after publication.
- Marketplace publication is idempotent: a pre-publish check inspects the
  live Marketplace listing for the target version and skips
  `Publish To Marketplace` when the version is already published, so a
  rerun of a previously failed verifier step never re-attempts publish and
  never aborts on `Version already exists`.
- Marketplace listing verification retries bounded propagation lag (at
  least 20 attempts at 30s = 10 minutes) and retains
  the final `vsce show` evidence plus bounded retry-attempt evidence.
- Release evidence is uploaded even when listing verification times out,
  so propagation lag never erases the release-evidence artifact (the
  upload step runs with `if: always()`).
- Retained release evidence names required validation and retained artifacts
  for release closeout, including traceability audit, docs link check, tests,
  package validation, Marketplace listing evidence, and closeout expectation.
- The CM plan records release baselines, branch-governed change control,
  status-accounting evidence, user-information review triggers, and the
  documentation-workbench support status without replacing the maintainer
  operations runbook.
- Release evidence is retained as a workflow artifact.
- The Marketplace release workflow has no automatic trigger: it runs only
  from a manual `workflow_dispatch` on an exact `vX.Y.Z` tag ref
  (dispatch on the tag preserves the exact-tag, package-version, and
  `origin/main` reachability guards), and an authorized agent is responsible
  for dispatching and approving it (a maintainer may also do so).
- Hosted CI admits pull requests to a `feature/*` branch only from a `fix/*`
  branch or a stacked `feature/<issue#>-*` branch, and rejects a `fix/*`
  branch that targets `develop` or `main` directly, so the branch flow is
  `fix/* -> feature/<issue#>-* -> develop -> main`.

## Agent Work Scope

- Change branch-governance workflow logic, Marketplace release workflow YAML,
  maintainer operations docs, requirements, and static tests together.

## Implementation References

- `.github/workflows/ci.yml`
- `.github/workflows/marketplace-release.yml`
- `.github/dependabot.yml`
- `docs/maintainer-operations.md`
- `docs/cm/cm-plan.md`
- `docs/testing/test-plan.md`
- `scripts/verifyMarketplaceListing.js`

## Verification References

- `tests/unit/branchGovernanceWorkflow.test.ts`
- `tests/unit/marketplaceReleaseWorkflow.test.ts`
- `tests/unit/marketplaceListingVerification.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `manual:marketplace-release-environment-setup`
- `manual:marketplace-release-tag-dispatch`

## Evidence Files

- `tests/unit/branchGovernanceWorkflow.test.ts`
- `tests/unit/marketplaceReleaseWorkflow.test.ts`
- `tests/unit/marketplaceListingVerification.test.ts`

## Change Guidance

- Do not publish from branch refs; tag the merged `main` commit and publish
  from that exact tag only.

## TestID

[[TEST-609]]
