# TEST-706: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/vagrantEmptySwapSpike.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-706.

- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeMatrix (VHS-REQ-706.1) › defines the control + directional probe cases in order, all host-native headless
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeMatrix (VHS-REQ-706.1) › leaves base/selected empty when the corpus SHAs are unset
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeCaseGuestScript (VHS-REQ-706.2) › forces the host-native x86 2026 headless env contract and never a container/x64 provider
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeCaseGuestScript (VHS-REQ-706.2) › wires the per-case label and base/selected revisions
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeCaseGuestScript (VHS-REQ-706.2) › fails fast in-guest and runs the committed guest driver with node (npm run is blocked)
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeCaseGuestScript (VHS-REQ-706.2) › points the corpus repo and VI path at the git-swap corpus
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.buildSpikeCaseGuestScript (VHS-REQ-706.2) › refuses a case value containing a PowerShell metacharacter (no unescaped interpolation)
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.parseArgs (VHS-REQ-706.3) › parses --skip-up and --out
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.parseArgs (VHS-REQ-706.3) › fails fast on --out without a value and on unknown arguments
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.main (VHS-REQ-706.3) › compiles on the host first, then runs each case in-guest via the injected runner (--skip-up)
- `tests/unit/vagrantEmptySwapSpike.test.ts` › vagrantEmptySwapSpike.main (VHS-REQ-706.3) › fails closed (exitCode 1, controlHealthy false) when the control case does not succeed
