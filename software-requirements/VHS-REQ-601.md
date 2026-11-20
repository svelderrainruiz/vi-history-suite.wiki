# VHS-REQ-601: Requirements As Agent Work Contracts

## Status

Active

## Parent

VHS-SYS-REQ-014

## Area

Requirements

## Statement

The repository shall maintain active requirements, RTM, and ID
index files so humans can target requirement IDs for agent-assisted changes.

## Acceptance Criteria

- Active SRS requirements use the required structured block fields.
- Active SRS IDs and RTM IDs match exactly.
- Active and historical IDs remain discoverable through `id-index.csv`.
- GitHub issue templates support requirement-targeted agent work.
- The requirement-target issue template defines a decision-complete
  requirement-target issue payload (requirement ID, files to inspect,
  acceptance criteria, validation commands, out-of-scope boundaries, and
  requirement/RTM update expectations) before implementation starts.
- The requirement-target issue template includes an optional bounded
  Copilot prompt field that can be used without replacing the required issue
  contract fields.
- A committed requirement-wave guide defines requirement-first, RTM-first
  Copilot Web issue generation with fail-closed issue-quality gates.
- The requirement-wave guide defines a requirement-gap lane for bounded field
  evidence that reveals missing or incomplete active requirements.
- Requirement-gap waves name source evidence, current requirement gaps,
  proposed new IDs, RTM impacts, and fail-closed checks before implementation
  work starts.
- Requirement-wave validation separates repo-local commands required for
  remote agents from maintainer-local advisory checks that depend on local
  skills or read-only evidence checkouts.
- CI fails when active requirement references drift from existing repo paths.
- CI fails when any requirements CSV row (rtm.csv, id-index.csv, or
  traceability-inventory.csv) does not match its header column count, and the
  check prints the enforced contract and the validated requirement IDs to the
  run summary so they are front-facing on every pull request.
- CI fails when a requirements cross-reference is broken: an Active id-index
  anchor that does not resolve to its specification heading, an RTM ParentID
  that is not an Active system requirement, a traceability-inventory Path that
  does not exist on disk, an id-index ReplacementID that does not resolve, an
  SRS block whose Implementation or Verification References disagree with the
  RTM evidence map, an Active system requirement whose Verification References
  are absent or do not resolve on disk, or an Active requirement that declares
  no Verification Reference.
- A requirement verification-linkage report lists Active requirements whose
  verification-reference tests do not cite the requirement ID (advisory; the
  RTM remains the authoritative requirement-to-test linkage).
- CI fails when an Active requirement's verification-reference tests do not
  cite the requirement ID, enforced by running the verification-linkage guard
  in `--enforce` mode; the default report remains advisory.
- A requirement acceptance-criteria inventory assigns each Active
  requirement's criteria a positional `VHS-REQ-NNN.M` id and reports which are
  cited at the criterion level by a verification-reference test (advisory; the
  positional ids are derived from srs.md bullet order, not annotated in it).
- A unified requirement verification-health report aggregates structural
  integrity, requirement linkage, criterion citation, coverage risk, and
  mutation score into a single advisory per-requirement signal.
- The unified report supports a strict mode that exits non-zero when a
  requirement is unlinked, structural integrity fails, a criterion lacks its
  `VHS-REQ-NNN.M` citation, or a requirement-mapped file is below the coverage
  risk threshold.
- A committed traceability inventory defines classifications for mapped,
  supporting, dev-only, release-ci, asset-doc, and gap surfaces.
- A repeatable local audit command reports unmapped implementation candidates,
  unmapped test candidates, and missing RTM references.
- The current baseline is captured without immediately failing CI for
  historical unmapped files (gap entries are informational).
- The guard is designed so a later PR can fail closed on newly added
  unclassified implementation files.
- Documentation tells agents how to respond when touched code is unmapped.
- A closeout evidence command generates GitHub-ready umbrella issue summaries
  with mandatory standards evidence.
- Closeout evidence supports host Python and Docker assurance-workbench
  standards runners, defaults Docker mode to the published GitLab registry
  workbench image, and fails closed when neither can produce evidence.
- Closeout evidence verifies `repo-standards-review` toolchain provenance by
  checking the GitLab source, private GitHub mirror, expected release tag,
  local non-authoritative skill cache, and published Docker registry image.
- Closeout evidence reports Definition-of-Done status as explicit `PASS`,
  `N/A`, or `FAIL`, and a DoD `PASS` requires scanner-visible workflow
  evidence instead of generated evidence directories, generated build output,
  docs-only references, or unit-test fixture strings.
- Closeout summaries treat Definition-of-Done evidence as active closeout
  evidence and separate any unresolved findings into blocking follow-up
  issues.
- A versioned requirements manifest is generated under `out/requirements/` at
  build time, stamped with the extension version, commit, and a stable
  content digest, so the packaged VSIX ships the exact active requirements it
  was built from and a future consumer can detect requirements drift between
  shipped versions.
- A ranked risk-ledger aggregator combines coverage, requirement-health, and
  optional standards signals into one advisory ledger with a single
  selectable next target, parking platform-proof risk that cannot be executed
  on the host as a non-selectable awareness list.
- The risk ledger surfaces real-runtime validation freshness from a committed
  runtime-validation ledger that records each Linux-executable
  comparison-runtime track's last-validated build version, and any track not
  validated at the current build version is ranked as a selectable
  re-validation risk.
- A committed helper records a comparison-runtime track's validation for a
  build version into the runtime-validation ledger and fails closed on an
  unknown track or a malformed version.

## Agent Work Scope

- Change requirements docs, GitHub issue templates, and the coherence test
  together.
- Change traceability inventory and audit script together with RTM updates.
- Change closeout evidence automation, standards runner docs, and closeout
  tests together.

## Implementation References

- `docs/requirements/README.md`
- `docs/requirements/copilot-web-issue-generation-prompt.md`
- `docs/requirements/syrs.md`
- `docs/requirements/srs.md`
- `docs/requirements/rtm.csv`
- `docs/requirements/id-index.csv`
- `docs/requirements/traceability-inventory.csv`
- `scripts/auditTraceabilitySteward.js`
- `scripts/checkRequirementsCsvColumns.js`
- `scripts/checkRequirementsIntegrity.js`
- `scripts/generateCloseoutEvidence.js`
- `scripts/auditRequirementVerificationLinkage.js`
- `scripts/auditRequirementCriteriaInventory.js`
- `scripts/verifyRequirementsHealth.js`
- `scripts/exportRequirementsManifest.js`
- `scripts/buildRiskLedger.js`
- `docs/requirements/runtime-validation-ledger.json`
- `scripts/recordRuntimeValidation.js`
- `.github/ISSUE_TEMPLATE/requirement_target.yml`

## Verification References

- `tests/unit/requirementsDocs.test.ts`
- `tests/unit/traceabilityAuditScript.test.ts`
- `tests/unit/requirementsCsvColumns.test.ts`
- `tests/unit/requirementsIntegrity.test.ts`
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/requirementVerificationLinkage.test.ts`
- `tests/unit/requirementCriteriaInventory.test.ts`
- `tests/unit/verifyRequirementsHealth.test.ts`
- `tests/unit/requirementsManifestExport.test.ts`
- `tests/unit/riskLedgerScript.test.ts`
- `tests/unit/schemaEnvelopeLib.test.ts`
- `tests/unit/outputContractLib.test.ts`
- `tests/unit/recordRuntimeValidationScript.test.ts`
- `manual:requirements-quality-check-system-scope`

## Evidence Files

- `tests/unit/requirementsCsvColumns.test.ts`
- `tests/unit/requirementsIntegrity.test.ts`
- `tests/unit/requirementVerificationLinkage.test.ts`
- `tests/unit/requirementCriteriaInventory.test.ts`
- `tests/unit/requirementsManifestExport.test.ts`
- `tests/unit/schemaEnvelopeLib.test.ts`
- `tests/unit/outputContractLib.test.ts`
- `tests/unit/recordRuntimeValidationScript.test.ts`
- 4 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Do not silently remove requirement IDs; retire or supersede them through the
  index.
- For new implementation files, add inventory entries before committing.

## TestID

[[TEST-601]]
