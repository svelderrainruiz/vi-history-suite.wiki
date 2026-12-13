# TEST-608: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/packageTestVsixWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-608.

- `tests/unit/packageTestVsixWorkflow.test.ts` › Package Test VSIX workflow › is manual-only and cannot run on pull requests or pushes
- `tests/unit/packageTestVsixWorkflow.test.ts` › Package Test VSIX workflow › uses hosted Ubuntu packaging with scoped release permissions
- `tests/unit/packageTestVsixWorkflow.test.ts` › Package Test VSIX workflow › fails closed to trusted refs and avoids Marketplace publication secrets
- `tests/unit/packageTestVsixWorkflow.test.ts` › Package Test VSIX workflow › runs package checks and uploads a short-lived VSIX artifact
- `tests/unit/packageTestVsixWorkflow.test.ts` › Package Test VSIX workflow › can optionally create a unique immutable diagnostic prerelease without marking it latest
