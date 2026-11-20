# Test Plan (part 1 of 7)

## Required Lightweight CI

Run these on pull requests and pushes to governed public branches:

```bash
npm ci
npm run check
npm run customization:audit
npm run traceability:audit
npm run docs:links
npm test
npm run package
npm run dod:gate
```

This hosted CI job remains the required public merge gate for `develop` and
`main`. The same required job also enforces branch governance: normal feature
work and Dependabot maintenance target `develop`, while only
`release/vX.Y.Z` and `hotfix/vX.Y.Z` branches target `main`.
A parallel `Windows Unit Tests` job runs `npm ci`, `npm run check`, and
`npm test` on `windows-latest` so platform-specific unit regressions (for
example path-separator assumptions in staging tests) fail closed in CI. It
intentionally omits packaging, governance gates, and coverage upload, which
remain in the required Ubuntu `Build, Test, Package` job, and it does not
exercise the heavier Windows/LabVIEW integration path, which stays
maintainer-dispatch.
A parallel `Integration Host (Linux)` job runs the LabVIEW-free VS Code
extension-host suite through `npm run test:integration:linux` on
`ubuntu-24.04` (the entrypoint auto-wraps in `xvfb-run`). It exercises
activation, eligibility indexing, command registration, panel render, and the
runtime-settings CLI against a real downloaded VS Code, putting a behavioral
floor under the command/activation layer (notably
`src/commands/openViHistoryCommand.ts`). The suite uses synthetic VI fixtures
and self-skips LabVIEW-path assertions, so it needs no LabVIEW, Docker, or real
compare; the heavier real-runtime compare path stays maintainer-dispatch. This
leg is behavioral coverage and does not contribute to the vitest coverage
number, which is collected only in the required `Build, Test, Package` job.
The traceability audit is part of the required hosted gate so newly added
implementation, test, workflow, and documentation surfaces remain classified
before merge, and the customization audit runs before traceability so AGENTS and
workspace customization drift fails closed.
The required job also emits `customization-audit-report.json` and uploads it
through `Customization Audit Report / custom-audit` so CI triage can classify
runtime issues, AGENTS sync drift, frontmatter drift, applyTo drift, markdown
link drift, and command-reference drift.
The `Traceability Audit` and `DoD Gate / dod` steps also retain
`traceability-audit-report.txt` and `dod-gate-report.txt`, uploaded through
`Governance Gate Reports / governance-gates`, so CI triage can inspect gate
evidence even when a required gate fails.
The `Docs Link Check / lychee` step runs `npm run docs:links`
inside the same required job so committed Markdown and bundled documentation
local links are checked before tests and packaging. Generated validation,
cache, coverage, package, release-evidence, and Vagrant evidence directories
are excluded from this documentation scan so retained run artifacts cannot
redden or green the committed documentation gate.


## Coverage Evidence And Threshold Policy

`npm test` runs Vitest with coverage enabled. The required hosted CI job retains
the machine-readable coverage outputs from that run through the
`PR Coverage Gate / coverage` step:

- `coverage/cobertura-coverage.xml`
- `coverage/coverage-summary.json`

The enforced coverage thresholds in `vitest.config.ts` are evidence-backed
baseline regression floors: 80% statements, 70% branches, 84% functions, and
80% lines. These floors were ratcheted toward the measured `develop` actuals at
v1.33.2, which measured 82.16% statements, 72.32% branches, 86.48% functions,
and 82.21% lines locally (the lower-running Ubuntu CI leg historically
trails by ~1 point); they are not a claim that the repository has complete
coverage. The two highest-risk
comparison-runtime files
(`src/reporting/comparisonRuntimeLocator.ts` and
`src/reporting/comparisonReportRuntimeExecution.ts`) additionally carry per-file
floors pinned just under their current actuals to prevent silent branch-coverage
drift on provider-selection and fail-closed paths. Raise the thresholds only in
a PR that shows new coverage evidence and updates this test plan with the new
baseline.

### Coverage Floor Policy

The global floors intentionally sit roughly two points below the measured
`develop` actuals. That gap is a cross-runner margin, not slack to be spent: the
Ubuntu CI leg measures coverage about one point below the local/Windows figure,
so a floor held ~1 point under the Ubuntu actual keeps ordinary cross-runner
variance from reddening the gate on unrelated pull requests.

Ratchet a floor only when it is durable, not merely reachable:

- Raise a floor in a PR that first adds real coverage lifting the actual, so the
  new floor still keeps ~2 points local (~1 point Ubuntu) margin. The Ubuntu
  `Build, Test, Package` leg validates the floor before merge — if a floor is
  set too high the PR reddens; lower it and repush.
- Move the floor in lockstep across its five pinned locations: `vitest.config.ts`,
  this test plan (floors plus the measured actuals), `docs/requirements/srs.md`
  ([[VHS-REQ-597]]), `docs/requirements/syrs.md`, and
  `tests/unit/requirementsDocs.test.ts`.
- Spend the coverage that unlocks a ratchet on requirement-mapped product logic.
  Do not chase coverage on excluded VS Code host bindings, network or socket
  boundary callbacks, or fixture-heavy integration paths purely to move a floor —
  that is low-value churn, and much of it is already excluded in
  `vitest.config.ts`.

The floors are a regression net, not a coverage-completeness claim. Once they sit
within ~2 points of actuals, further ratcheting buys marginal protection for
disproportionate effort; prefer targeted assurance (mutation testing, the
coverage traceability map) over percentage chasing.


## Mutation Testing (Advisory)

Run `npm run test:mutation` (Stryker, `stryker.config.mjs`) to mutation-test the
pure `src/domain` detection core. Coverage proves lines execute; mutation proves
the tests catch regressions, so surviving mutants pinpoint weak or missing
assertions behind requirement-mapped behavior. It is advisory
(`thresholds.break` is null) and never fails the build; use the surviving-mutant
report in `reports/mutation/mutation.json` to close assertion gaps. Widening the
mutate scope beyond `src/domain` and adding a scheduled run are separate
maintainer decisions.


## Coverage Traceability Map

Run `npm run coverage:map` after `npm test` to join
`coverage/coverage-summary.json`, `docs/requirements/traceability-inventory.csv`,
and `docs/requirements/rtm.csv`. The report highlights requirement-mapped files
below 50% coverage and zero-coverage supporting files tied to active
requirements so coverage-led assurance work starts with product-risk evidence
instead of percentage chasing. Use the report to seed follow-up coverage issues
and to justify future coverage threshold ratchets. Standards closeout runs this
map after `npm test` and before package validation so release-readiness evidence
captures coverage-risk backlog candidates without changing the Vitest threshold
gate semantics.


## Criterion Closure Docket

`npm run requirements:criteria` remains advisory (exit 0). It is useful for finding
acceptance criteria that lack a literal `VHS-REQ-N.M` citation in a verification
reference test, but the remaining Phase-3b backlog should not be closed by
adding citation text alone. `npm run requirements:criteria:enforce` (or the
`--enforce` flag) makes the same guard fail closed (exit 1) when any Active
criterion is not yet cited at the criterion level. Hosted CI runs this enforce
guard in the `Requirements CSV Integrity` job (the `Enforce requirement
criterion citation` step, after requirement-linkage enforcement), so criterion
citation is now gated on every pull request. As of 2026-07-13, after the LabVIEW CLI open-gate,
Definition-of-Done governance, VI Server gate, registry-fallback, container
image mismatch remediation, Linux container headless-recovery evidence,
staged-tree working-tree evidence, VI Preview lifecycle, PR evidence contract,
pull download-phase regression, pre-panel/compare-time gate separation, Docker
daemon fallback, comparison commit-body export, and test-harness boundary
branches, the baseline is 513/513 criterion-level citations with 0 uncited
criteria.

Classify each remaining uncited criterion before adding citations or proposing
enforcement:

| Bucket | Meaning | Closure action |
| --- | --- | --- |
| `exact-testable` | An existing verification-ref test, or a small focused unit test, directly proves the criterion. | Add the citation to the proving test or add the focused assertion and cite it. |
| `needs-new-behavior-test` | The criterion names a plausible regression risk, but no current test proves it. | Open a follow-up issue and add a real behavior test; do not cite until the assertion exists. |
| `manual/process` | The evidence is owned by a manual dispatch, release process, closeout packet, or external validation surface. | Name the manual or process evidence in this test plan or the RTM instead of forcing a unit-test citation. |
| `broad-regression` | The criterion says broad behavior is unchanged or no unrelated surface regressed. | Keep advisory unless it can be decomposed into concrete assertions. |
| `defer/product-decision` | The criterion depends on a UX, runtime, governance, or tooling decision. | Track the decision explicitly; do not create assertion theater. |

Current closure docket:

| Bucket | Criteria | Next action |
| --- | --- | --- |
| `exact-testable` | None currently assigned after the 513/513 refresh. | Keep available for newly classified criteria backed by concrete assertions. |
| `needs-new-behavior-test` | None currently assigned after the 513/513 refresh. | Decompose concrete assertions before citation; leave uncited if the proof would only restate policy or broad non-regression. |
| `manual/process` | None currently assigned after the 488/513 refresh. | Keep available for future closeout or release-review evidence that cannot be unit-tested. |
| `broad-regression` | None currently assigned after the 513/513 refresh. | Keep advisory unless each is decomposed into a concrete regression assertion that would fail on a real behavior change. |
| `defer/product-decision` | None currently assigned after aligning [[VHS-REQ-644]].2 with the [[VHS-REQ-626]] generated-report export contract. | Track future product decisions explicitly; do not create assertion theater. |

Final closure disposition for issue #1005: no uncited criteria remain. The last
test-harness boundary criteria are covered by the [[VHS-REQ-614]] requirements-docs
guard, which pins the requirement to test-harness-only implementation refs and
keeps runtime, package, command, persisted-format, and Marketplace surfaces owned
by their dedicated requirements.

Recommended implementation order:

1. Criterion-linkage enforcement is now fail-closed in hosted CI (the
   `Enforce requirement criterion citation` step in the `Requirements CSV
   Integrity` job). The `npm run requirements:criteria:enforce` guard also fails
   closed locally; the default `npm run requirements:criteria` stays advisory.
2. Classify future uncited criteria before enforcement changes; do not add a
   citation unless a verification test demonstrates the criterion.

Do not add a `VHS-REQ-N.M` citation unless the cited verification test actually
demonstrates that criterion. When a true proof lives in a different verification
file, update SRS and RTM references together and run `npm run requirements:integrity`.
Use `node scripts/auditRequirementCriteriaInventory.js --json` to build or refresh
the docket. Criterion-linkage enforcement should wait until every remaining
criterion is either exactly proved or explicitly assigned to one of the other
buckets above.


## Critical-Path Verification Evidence

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

