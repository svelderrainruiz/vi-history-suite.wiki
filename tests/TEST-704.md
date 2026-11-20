# TEST-704: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/addToProjectWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-704.

- `tests/unit/addToProjectWorkflow.test.ts` › Add To Project Board workflow (VHS-REQ-704) › triggers on opened issues and PRs plus manual backfill dispatch (VHS-REQ-704.1)
- `tests/unit/addToProjectWorkflow.test.ts` › Add To Project Board workflow (VHS-REQ-704) › keeps least-privilege permissions and never grants project write to the ambient token (VHS-REQ-704.2)
- `tests/unit/addToProjectWorkflow.test.ts` › Add To Project Board workflow (VHS-REQ-704) › gates the add on the provisioned Projects secret so it is a no-op without it (VHS-REQ-704.2)
- `tests/unit/addToProjectWorkflow.test.ts` › Add To Project Board workflow (VHS-REQ-704) › adds the event or backfill content URL to Project #4 idempotently (VHS-REQ-704.3)
- `tests/unit/addToProjectWorkflow.test.ts` › Add To Project Board workflow (VHS-REQ-704) › never references vagrant (packaging contract)
