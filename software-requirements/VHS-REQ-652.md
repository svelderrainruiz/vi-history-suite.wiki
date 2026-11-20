# VHS-REQ-652: Trusted Linux/LabVIEW Maintainer Workflow

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

The Linux/LabVIEW maintainer workflow shall be manual-only,
read-only, trusted-ref-only, and run on a runner labeled
`vihs-linux-labview-maintainer`.

## Acceptance Criteria

- The workflow triggers only through `workflow_dispatch`.
- The workflow grants read-only repository contents permission.
- The workflow fails closed unless the ref is `main`, `release/vX.Y.Z`, or an
  exact `vX.Y.Z` tag.
- The environment evidence summary includes ref, SHA, runner context, Node/npm
  versions, VSIX evidence path, and whether the Linux LabVIEW CLI was detected.
- The trusted-ref decision is visible in workflow output or artifact text.
- The workflow runs the Linux integration host and uploads a VSIX and
  environment evidence summary artifact.
- The workflow runs a prerequisite doctor
  (`scripts/checkMaintainerRunnerPrerequisites.js`) as a fail-fast gate after
  checkout and before install, which reports every missing host prerequisite
  (VS Code, LabVIEW, LabVIEW CLI, Node, npm, Git) at once with remediation and
  exits non-zero when any required prerequisite is absent. The doctor also runs
  an advisory system-clock-skew preflight that warns (without failing unless
  `--fail-on-clock-skew` is passed) when the host clock differs from an
  authoritative network time source beyond a tolerance, and degrades to an
  advisory `unknown` when that source is unreachable. The same script is
  runnable directly on the runner for self-service readiness validation
  without dispatching the trusted-ref-gated workflow.

## Agent Work Scope

- Change workflow YAML, maintainer operations docs, and static workflow tests
  together. Keep the Linux workflow a faithful twin of the Windows maintainer
  workflow ([[VHS-REQ-598]]) on a separate self-hosted runner label.

## Implementation References

- `.github/workflows/linux-labview-maintainer.yml`
- `scripts/checkMaintainerRunnerPrerequisites.js`
- `docs/maintainer-operations.md`

## Verification References

- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts`
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `manual:trusted-linux-labview-runner-dispatch`

## Evidence Files

- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts`
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts`

## Change Guidance

- Do not run self-hosted validation on arbitrary pull request code.

## TestID

[[TEST-652]]
