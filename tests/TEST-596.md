# TEST-596: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/publicDevcontainerSurface.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-596.

- `tests/unit/publicDevcontainerSurface.test.ts` › public devcontainer surface › retains a Docker-capable devcontainer and VS Code launch surface for the public GitHub repo (VHS-REQ-596.1, VHS-REQ-596.2)
- `tests/unit/publicDevcontainerSurface.test.ts` › public devcontainer surface › documents the expected devcontainer first-run path with the named launch configuration (VHS-REQ-596.3)
- `tests/unit/publicDevcontainerSurface.test.ts` › public devcontainer surface › documents structured source-evaluation onboarding feedback (VHS-REQ-596.4)
- `tests/unit/publicDevcontainerSurface.test.ts` › public devcontainer surface › documents postStartCommand expectations consistently across docs
