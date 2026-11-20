# TEST-708: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/mirrorMlRow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-708.

- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows (VHS-REQ-708.1, VHS-REQ-708.2) › projects flat rows with capability-normalized latency and separated families
- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows (VHS-REQ-708.1, VHS-REQ-708.2) › nulls capability-normalized latency when cpuLogical is 0 (explicit missingness)
- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows (VHS-REQ-708.1, VHS-REQ-708.2) › fails closed on a run referencing an unknown actor
- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows (VHS-REQ-708.1, VHS-REQ-708.2) › fails closed on a malformed ledger
- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows (VHS-REQ-708.1, VHS-REQ-708.2) › fails closed on an unexpected run mode (not cold|warm)
- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows (VHS-REQ-708.1, VHS-REQ-708.2) › fails closed on a mismatched ledger envelope, accepts a matching one
- `tests/unit/mirrorMlRow.test.ts` › computePerfParityVerdicts (VHS-REQ-708.3) › reports correctness parity + the Windows-vs-Linux capability-normalized delta
- `tests/unit/mirrorMlRow.test.ts` › computePerfParityVerdicts (VHS-REQ-708.3) › flags a correctness break when digests diverge
- `tests/unit/mirrorMlRow.test.ts` › computePerfParityVerdicts (VHS-REQ-708.3) › uses explicit null (not 0) for the delta when an OS side is absent
- `tests/unit/mirrorMlRow.test.ts` › computePerfParityVerdicts (VHS-REQ-708.3) › keeps perfDeltaPct null when an OS side has only null per-core timings (cpuLogical 0)
- `tests/unit/mirrorMlRow.test.ts` › computePerfParityVerdicts (VHS-REQ-708.3) › does not report correctness parity when there are no successful (ok) runs
- `tests/unit/mirrorMlRow.test.ts` › computePerfParityVerdicts (VHS-REQ-708.3) › excludes non-ok runs from the perf delta (ok-only semantics)
- `tests/unit/mirrorMlRow.test.ts` › projectMirrorMlRows PII guard (VHS-REQ-708.2) › rejects an absolute / home-anchored sampleViPath (no PII in the corpus)
- `tests/unit/mirrorMlRow.test.ts` › classifyOsAxis + schema id (VHS-REQ-708.1) › classifies the primary OS axis
- `tests/unit/mirrorMlRow.test.ts` › classifyOsAxis + schema id (VHS-REQ-708.1) › publishes the ml-row schema id
