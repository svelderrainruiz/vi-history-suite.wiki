# TEST-664: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viChangeWarmScheduler.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-664.

- `tests/unit/viChangeWarmScheduler.test.ts` › createViChangeWarmScheduler (VHS-REQ-664.1) › dispatches each noted change immediately (no debounce)
- `tests/unit/viChangeWarmScheduler.test.ts` › createViChangeWarmScheduler (VHS-REQ-664.1) › dispatches distinct paths independently
- `tests/unit/viChangeWarmScheduler.test.ts` › createViChangeWarmScheduler (VHS-REQ-664.1) › dispose is a no-op that leaves prior dispatches intact
- `tests/unit/viChangeWarmScheduler.test.ts` › resolveViChangeWarmPlan (VHS-REQ-664.2) › warms both preview and comparison under Docker with all gates open
- `tests/unit/viChangeWarmScheduler.test.ts` › resolveViChangeWarmPlan (VHS-REQ-664.2) › warms nothing when the warmOnChange setting is off
- `tests/unit/viChangeWarmScheduler.test.ts` › resolveViChangeWarmPlan (VHS-REQ-664.2) › warms nothing when the runtime is not Docker
- `tests/unit/viChangeWarmScheduler.test.ts` › resolveViChangeWarmPlan (VHS-REQ-664.2) › skips the preview warm when the preview feature is disabled
- `tests/unit/viChangeWarmScheduler.test.ts` › resolveViChangeWarmPlan (VHS-REQ-664.2) › skips the comparison warm in an untrusted workspace
- `tests/unit/viChangeWarmScheduler.test.ts` › warmChangedVi (VHS-REQ-664.3) › warms both caches when the plan asks for both
- `tests/unit/viChangeWarmScheduler.test.ts` › warmChangedVi (VHS-REQ-664.3) › still warms the comparison when the preview warm fails, and never throws
- `tests/unit/viChangeWarmScheduler.test.ts` › warmChangedVi (VHS-REQ-664.3) › swallows a comparison warm failure best-effort
- `tests/unit/viChangeWarmScheduler.test.ts` › warmChangedVi (VHS-REQ-664.3) › only invokes the warms the plan permits
- `tests/unit/viChangeWarmScheduler.test.ts` › warmChangedVi (VHS-REQ-664.3) › warms only the comparison when the plan asks for comparison but not preview
- `tests/unit/viChangeWarmScheduler.test.ts` › isViChangeWarmPlanEmpty (VHS-REQ-664.2) › is empty only when neither warm is requested
