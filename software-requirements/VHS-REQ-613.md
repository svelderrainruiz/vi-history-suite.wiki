# VHS-REQ-613: Coverage Intelligence And Test-Risk Mapping

## Status

Active

## Parent

VHS-SYS-REQ-017

## Area

CI And Developer Environment

## Statement

The repository shall provide a coverage intelligence command that
maps Vitest coverage evidence to the traceability inventory and RTM
requirements so low-coverage product risk is visible before coverage floor
ratchets.

## Acceptance Criteria

- `npm run coverage:map` reads `coverage/coverage-summary.json`,
  `docs/requirements/traceability-inventory.csv`, and
  `docs/requirements/rtm.csv`.
- The report highlights requirement-mapped files below 90% coverage by
  requirement, classification, missing lines, missing branches, and missing
  functions.
- The report highlights zero-coverage supporting files tied to active
  requirements.
- `npm run coverage:map:enforce` fails closed when a requirement-mapped file
  is below the risk threshold or a supporting file tied to a requirement has
  zero coverage; the hosted CI coverage-risk gate runs it after `npm test`. A
  narrow, fail-closed branch-measurement exemption waives only the branch
  metric of a named file, and only while that file's lines, statements, and
  functions are all fully covered, to absorb a documented coverage-provider
  limitation that mis-counts otherwise-executed guard branches.
- Coverage measurement instruments the product `src` tree and the
  requirement-supporting `scripts/*.js` guard and tool scripts, excluding
  dev-only host and CI-infrastructure runner scripts that require a real host,
  integration host, or git remote to exercise.
- The initial coverage floor ratchet is statements 40%, branches 33%,
  functions 47%, and lines 40%.
- The command fails closed with an actionable message when coverage evidence
  is absent.
- Standards closeout invokes the coverage map after `npm test` and before
  package validation so coverage-risk findings are retained with other
  release-readiness evidence.
- A scheduled advisory workflow runs Stryker mutation testing on the pure
  detection core and retains the mutation report as run evidence.

## Agent Work Scope

- Change the coverage mapping command, coverage floor configuration,
  requirements mapping, and verification references together.

## Implementation References

- `scripts/mapCoverageToTraceability.js`
- `scripts/generateCloseoutEvidence.js`
- `package.json`
- `vitest.config.ts`
- `docs/testing/test-plan.md`
- `.github/workflows/mutation.yml`

## Verification References

- `tests/unit/coverageMapScript.test.ts`
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `tests/unit/traceabilityAuditScript.test.ts`
- `tests/unit/mutationWorkflow.test.ts`

## Evidence Files

- `tests/unit/coverageMapScript.test.ts`
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/traceabilityAuditScript.test.ts`
- `tests/unit/mutationWorkflow.test.ts`

## Change Guidance

- Keep this requirement focused on coverage intelligence and risk
  prioritization; do not use it to hide dev-only sources or reduce coverage
  include scope without an explicit requirements update.

## TestID

[[TEST-613]]
