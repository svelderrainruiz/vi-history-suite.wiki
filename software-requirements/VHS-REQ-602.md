# VHS-REQ-602: Dependency Maintenance Automation

## Status

Active

## Parent

VHS-SYS-REQ-012

## Area

CI And Developer Environment

## Statement

Dependency maintenance automation shall keep routine dependency
updates and security-analysis coverage reviewable by preserving package-audit
diagnostics for failed VSIX runtime-surface checks and running CodeQL security
analysis on main, develop, pull requests, weekly schedule, and manual dispatch.

## Acceptance Criteria

- Dependabot groups npm development minor and patch updates separately from
  npm runtime minor and patch updates.
- Major dependency updates are not grouped with routine minor and patch
  updates.
- Node and VS Code type-package updates stay aligned with the supported CI
  runtime and VS Code engine policy.
- Package audit failures report bounded stdout and stderr from the pinned VSCE
  listing command.
- CodeQL analysis runs on push to main and develop, pull requests targeting
  those branches, weekly schedule, and manual dispatch.
- CodeQL grants only actions read, contents read, and security-events write
  permissions.

## Agent Work Scope

- Change Dependabot config, package audit diagnostics, CodeQL workflow, and
  security maintenance tests together.

## Implementation References

- `.github/dependabot.yml`
- `.github/workflows/codeql.yml`
- `package.json`
- `scripts/auditPackagedRuntimeSurface.js`

## Verification References

- `tests/unit/securityMaintenanceWorkflows.test.ts`
- `tests/unit/packageRuntimeSurfaceAudit.test.ts`
- `manual:dependabot-pr-checks`

## Evidence Files

- `tests/unit/securityMaintenanceWorkflows.test.ts`
- `tests/unit/packageRuntimeSurfaceAudit.test.ts`

## Change Guidance

- Keep major dependency updates independently reviewable unless a future
  requirement intentionally changes the dependency-maintenance policy.

## TestID

[[TEST-602]]
