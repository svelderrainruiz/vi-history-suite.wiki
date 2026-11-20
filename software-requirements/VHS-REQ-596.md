# VHS-REQ-596: Devcontainer Source Evaluation

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

The repository shall support devcontainer or Codespaces source
evaluation as the primary human-friendly local test path.

## Acceptance Criteria

- A devcontainer configuration exists.
- The public devcontainer surface is tested.
- The test plan describes the devcontainer human check.
- First-time source-evaluation feedback asks for the path used, first failed
  command or launch step, and Extension Development Host result.

## Agent Work Scope

- Change devcontainer config, source-evaluation docs, onboarding feedback
  template, and public surface tests together.

## Implementation References

- `.devcontainer/devcontainer.json`
- `README.md`
- `INSTALL.md`
- `FIRST-RUN.md`
- `docs/development.md`
- `docs/testing/test-plan.md`
- `.github/ISSUE_TEMPLATE/first_time_onboarding_feedback.yml`

## Verification References

- `tests/unit/publicDevcontainerSurface.test.ts`
- `tests/unit/publicDocSourceLinks.test.ts`
- `manual:devcontainer-extension-host`

## Evidence Files

- `tests/unit/publicDevcontainerSurface.test.ts`

## Change Guidance

- Keep the devcontainer path focused on source evaluation, not release
  authority.

## TestID

[[TEST-596]]
