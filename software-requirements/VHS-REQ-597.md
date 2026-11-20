# VHS-REQ-597: Lightweight Hosted CI

## Status

Active

## Parent

VHS-SYS-REQ-012

## Area

CI And Developer Environment

## Statement

Hosted CI shall run the lightweight public check set: install,
typecheck, traceability audit, documentation link check, unit tests, and
package sanity.

## Acceptance Criteria

- The workflow runs `npm ci`.
- The workflow runs `npm run check`.
- The workflow runs `npm run traceability:audit`.
- The workflow runs `npm run docs:links` through the `Docs Link Check /
  lychee` step.
- The documentation link check scans committed Markdown and bundled
  documentation surfaces while excluding generated validation, cache,
  coverage, package, release-evidence, and Vagrant evidence directories.
- The workflow runs `npm test`.
- The workflow retains `coverage/cobertura-coverage.xml` and
  `coverage/coverage-summary.json` as PR coverage evidence.
- The workflow enforces the baseline global coverage thresholds declared in
  `vitest.config.ts`: 80% statements, 70% branches, 84% functions, and
  80% lines after the coverage-led assurance wave.
- The workflow runs `npm run package`.
- The workflow runs `npm run dod:gate` through the `DoD Gate / dod` step
  after `npm run package`.
- The workflow runs on `main`, `develop`, `feature/**`, `release/**`, and
  `hotfix/**` branch pushes.
- Pull request branch governance is enforced inside the required
  `Build, Test, Package` job.
- A parallel `Windows Unit Tests` job runs `npm ci`, `npm run check`, and
  `npm test` on `windows-latest` so platform-specific unit regressions fail
  closed in CI without promoting the heavier Windows/LabVIEW integration path
  to a required gate.
- A parallel `Integration Host (Linux)` job runs the LabVIEW-free VS Code
  extension-host suite via `npm run test:integration:linux` on
  `ubuntu-24.04`, exercising activation, eligibility indexing, command
  registration, panel render, and the runtime-settings CLI so command-layer
  regressions fail closed; it requires no LabVIEW, Docker, or real compare and
  does not collect coverage (it runs in Electron, outside the vitest run).

## Agent Work Scope

- Change workflow commands and test plan together.

## Implementation References

- `.github/workflows/ci.yml`
- `docs/testing/test-plan.md`
- `scripts/checkDocsLinks.js`
- `vitest.config.ts`

## Verification References

- `tests/unit/branchGovernanceWorkflow.test.ts`
- `tests/unit/docsLinkCheckScript.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `manual:github-actions-build-test-package`

## Evidence Files

- `tests/unit/branchGovernanceWorkflow.test.ts`
- `tests/unit/docsLinkCheckScript.test.ts`

## Change Guidance

- Keep branch governance inside the required hosted CI job so the public
  merge gate stays simple and visible.

## TestID

[[TEST-597]]
