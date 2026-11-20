# VHS-REQ-607: Field Intake Separation For Eligibility Reports

## Status

Active

## Parent

VHS-SYS-REQ-014

## Area

Requirements

## Statement

Public issue intake shall collect selected-file eligibility and Git
history evidence separately from runtime validation output so maintainers can
route history-opening reports without confusing them with comparison-runtime
setup failures.

## Acceptance Criteria

- Bug and onboarding feedback templates collect affected surface, selected
  file path, tracking status when known, commit count or ineligibility
  message when available, and concise Git/history output separately from
  runtime validation output.
- Runtime validation output fields request `vihs --validate` or comparison
  runtime output without implying those facts are selected-file eligibility
  causes.
- Intake copy includes no-secrets guidance for logs, diagnostics, paths, and
  runtime output.
- Eligibility or Git history reports can be submitted without requiring
  LabVIEWCLI validation output.
- Runtime-only reports can be submitted without requiring indexing cache
  evidence or repository-wide VI counts.

## Agent Work Scope

- Change public issue templates, intake wording, and requirements coherence
  tests together.

## Implementation References

- `.github/ISSUE_TEMPLATE/bug_report.yml`
- `.github/ISSUE_TEMPLATE/first_time_onboarding_feedback.yml`

## Verification References

- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- None: reason code generic-evidence-only, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep field intake narrowly focused on routing evidence; do not add release
  governance, admin setup, or secret collection.

## TestID

[[TEST-607]]
