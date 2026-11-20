# TEST-602: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/securityMaintenanceWorkflows.test.ts tests/unit/packageRuntimeSurfaceAudit.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-602.

- `tests/unit/securityMaintenanceWorkflows.test.ts` › security maintenance workflows › keeps Dependabot enabled for npm and GitHub Actions
- `tests/unit/securityMaintenanceWorkflows.test.ts` › security maintenance workflows › groups routine npm updates while leaving major updates independently reviewable
- `tests/unit/securityMaintenanceWorkflows.test.ts` › security maintenance workflows › runs CodeQL on main, pull requests, a weekly schedule, and manual dispatch
- `tests/unit/securityMaintenanceWorkflows.test.ts` › security maintenance workflows › grants CodeQL only the repository permissions it needs
- `tests/unit/securityMaintenanceWorkflows.test.ts` › security maintenance workflows › analyzes the TypeScript extension without adding release gates
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › normalizes vsce file lists and ignores blank lines
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › reports bounded stdout and stderr when the pinned vsce list command fails
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › fails when runtime dependencies are declared or forbidden packaged paths leak in
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › fails closed when an allowed runtime dependency is declared but not packaged
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › passes for the current runtime package surface
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › drops WARNING lines from the vsce output
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › reports an unknown exit code when the vsce status is not numeric
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › flags a path that ends exactly at a forbidden directory (suffix match)
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › accepts an allowed dependency payload referenced by its exact root path
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › packaged runtime surface audit › treats a manifest with no dependencies key as having no runtime dependencies
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › summarizeCommandOutput › reports <empty> for empty, whitespace, or nullish input
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › summarizeCommandOutput › returns short output unchanged and truncates output beyond the limit
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › auditPackagedRuntimeSurface orchestration › returns the packaged paths and reports success for a clean surface
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › auditPackagedRuntimeSurface orchestration › rethrows the spawn error when the pinned vsce process cannot start
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › auditPackagedRuntimeSurface orchestration › throws a bounded failure message when vsce ls exits non-zero
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › auditPackagedRuntimeSurface orchestration › writes violations to stderr and throws when the packaged surface is dirty
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › auditPackagedRuntimeSurface orchestration › falls back to reading the committed package.json when no manifest is injected
- `tests/unit/packageRuntimeSurfaceAudit.test.ts` › auditPackagedRuntimeSurface orchestration › uses the default process.stdout and repoRoot cwd when those deps are omitted
