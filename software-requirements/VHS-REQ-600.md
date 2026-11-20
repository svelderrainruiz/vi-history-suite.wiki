# VHS-REQ-600: Marketplace Identity And Public Source Metadata

## Status

Active

## Parent

VHS-SYS-REQ-011

## Area

Package Identity

## Statement

The package shall preserve Marketplace identity
`svelderrainruiz.vi-history-suite` while pointing repository, homepage, and
issue metadata at the organization repository.

## Acceptance Criteria

- `publisher` remains `svelderrainruiz`.
- `name` remains `vi-history-suite`.
- Repository, homepage, and bugs URLs point to the organization repository.
- License remains `0BSD` and package publication remains disabled.
- Public docs (README, INSTALL, SUPPORT, SECURITY) do not present the old
  personal repo as the active source or issue tracker.
- First-time Marketplace feedback captures stale Marketplace/source/support
  links without changing Marketplace identity.

## Agent Work Scope

- Change package metadata, public docs, onboarding feedback template, and
  package/public-link tests together.

## Implementation References

- `package.json`
- `README.md`
- `INSTALL.md`
- `FIRST-RUN.md`
- `SUPPORT.md`
- `SECURITY.md`
- `docs/maintainer-operations.md`
- `.github/ISSUE_TEMPLATE/first_time_onboarding_feedback.yml`

## Verification References

- `tests/unit/packageManifest.test.ts`
- `tests/unit/publicDocSourceLinks.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `external:vscode-marketplace-svelderrainruiz.vi-history-suite`

## Evidence Files

- `tests/unit/publicDocSourceLinks.test.ts`

## Change Guidance

- Do not change Marketplace identity as part of normal source migration work.

## TestID

[[TEST-600]]
