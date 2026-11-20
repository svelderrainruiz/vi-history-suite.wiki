# VHS-REQ-615: Definition-of-Done Operating Requirement

## Status

Active

## Parent

VHS-SYS-REQ-012

## Area

CI And Developer Environment

## Statement

The repository shall define Done as an end-to-end release-readiness
contract that joins issue quality, PR evidence, hosted CI, local validation,
standards provenance, closeout evidence, and traceability drift prevention
before work is treated as complete.

## Acceptance Criteria

- Target issues name the requirement ID, source evidence, files to inspect,
  acceptance criteria, validation commands, explicit out-of-scope
  boundaries, requirement/RTM update expectations, and an optional bounded
  Copilot prompt.
- PR evidence references the target issue without premature closure language
  unless the PR actually satisfies the issue closeout contract.
- PR evidence uses a lightweight contract that includes linked issue, target
  requirement, validation commands, traceability/RTM impact, out-of-scope
  statement, closeout readiness, required hosted CI checks, local gates,
  targeted tests, standards provenance status, and any environment blockers.
- Local validation includes traceability audit, documentation link check,
  typecheck, full unit tests, coverage-to-traceability mapping, package
  sanity, and targeted tests for the changed requirement or implementation
  surface.
- Standards closeout evidence reports host or Docker runner results,
  standards toolchain provenance, Definition-of-Done status, and disqualified
  evidence sources when a gate would otherwise pass from generated or fixture
  content.
- Standards closeout evidence runs the standards-review tools against a
  temporary tracked-worktree snapshot from `git ls-files` and records
  `standards.auditTarget.mode`, `trackedFileCount`, and
  `generatedRootsExcluded` in `closeout-summary.json`.
- Standards closeout evidence runs `npm run coverage:map` after `npm test`
  and before `npm run package` so low-coverage requirement-mapped files are
  visible as follow-up candidates.
- Traceability drift prevention updates SRS, RTM, ID index, test plan,
  inventory, and requirements tests together when requirement scope changes.
- The repo-native `npm run dod:gate` command verifies the DoD contract from
  committed repository evidence.
- Hosted CI includes `DoD Gate / dod` running `npm run dod:gate`, and this
  `.github/workflows/ci.yml` evidence is the only scanner-visible standards
  source that can promote DoD to `PASS`.
- Release-readiness evidence remains decision-complete by naming traceability
  audit, docs link check, tests, package validation, Marketplace listing
  evidence, and closeout expectation for release closeout review.
- Local assurance-state evidence retains supplied post-merge review findings
  as classified planning signals with URL, issue, PR, and merge provenance.
- A release-readiness verdict composes existing signals (risk ledger,
  requirements-manifest digest, and version/CHANGELOG coherence) into one
  advisory `READY`/`ATTENTION` status bound to the extension version and
  commit, with a display-only human-attested runtime line that never gates,
  so a maintainer can read one signal before the separate manual release.
- The release-readiness runtime line is derived by default from the committed
  runtime-validation ledger, naming the real-runtime tracks validated at the
  candidate build version and any stale tracks needing re-validation, and
  remains display-only.

## Agent Work Scope

- Change requirements docs, RTM, ID index, test plan, and requirements
  coherence tests together.

## Implementation References

- `.github/workflows/marketplace-release.yml`
- `.github/workflows/ci.yml`
- `package.json`
- `scripts/checkDefinitionOfDone.js`
- `scripts/auditCustomizationGovernance.js`
- `scripts/generateCloseoutEvidence.js`
- `scripts/generateAssuranceState.js`
- `scripts/runMultiStandardsAudit.js`
- `scripts/verifyMarketplaceListing.js`
- `scripts/checkReleaseReadiness.js`
- `.github/pull_request_template.md`
- `docs/maintainer-operations.md`
- `docs/cm/cm-plan.md`
- `docs/requirements/srs.md`
- `docs/requirements/rtm.csv`
- `docs/requirements/id-index.csv`
- `docs/requirements/README.md`
- `docs/testing/test-plan.md`
- `docs/requirements/traceability-inventory.csv`

## Verification References

- `tests/unit/definitionOfDoneGate.test.ts`
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/assuranceStateScript.test.ts`
- `tests/unit/multiStandardsAuditScript.test.ts`
- `tests/unit/marketplaceReleaseWorkflow.test.ts`
- `tests/unit/releaseReadinessScript.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `tests/unit/traceabilityAuditScript.test.ts`
- `tests/unit/customizationGovernanceAuditScript.test.ts`
- `manual:definition-of-done-release-readiness-review`

## Evidence Files

- `tests/unit/definitionOfDoneGate.test.ts`
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/assuranceStateScript.test.ts`
- `tests/unit/multiStandardsAuditScript.test.ts`
- `tests/unit/marketplaceReleaseWorkflow.test.ts`
- `tests/unit/releaseReadinessScript.test.ts`
- `tests/unit/traceabilityAuditScript.test.ts`
- `tests/unit/customizationGovernanceAuditScript.test.ts`

## Change Guidance

- Keep this requirement as the operating contract for Done and keep hosted
  `DoD Gate / dod` enforcement inside the required public CI workflow.

## TestID

[[TEST-615]]
