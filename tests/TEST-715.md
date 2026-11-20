# TEST-715: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/perfmonSampleSeries.test.ts tests/unit/perfmonCapturePlan.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-715.

- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv (VHS-REQ-707.12) › parses the three system counters, blanks -> null, elapsed t + median interval + peaks
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv (VHS-REQ-707.12) › captures LabVIEW process counters when present and converts working-set bytes to MB
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv (VHS-REQ-707.12) › fails closed on empty text and on a non-PDH header
- `tests/unit/perfmonSampleSeries.test.ts` › renderPerfmonMermaidXychart (VHS-REQ-707.12) › emits GitHub-native xychart-beta blocks for CPU/disk and memory, mapping missing samples to 0
- `tests/unit/perfmonSampleSeries.test.ts` › renderPerfmonMermaidXychart (VHS-REQ-707.12) › is deterministic
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv + renderer edge cases (VHS-REQ-707.12) › throws on a PDH header with no counter columns
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv + renderer edge cases (VHS-REQ-707.12) › skips a no-quote line and a non-timestamp row, and treats a missing trailing cell as null
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv + renderer edge cases (VHS-REQ-707.12) › derives an odd-count median interval from two samples
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv + renderer edge cases (VHS-REQ-707.12) › takes the first column when a counter maps twice (two LabVIEW processes)
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv + renderer edge cases (VHS-REQ-707.12) › reports null peaks for an all-blank series and still renders
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv + renderer edge cases (VHS-REQ-707.12) › renders a zero-sample capture without throwing
- `tests/unit/perfmonSampleSeries.test.ts` › buildFirstRunPerfmonArtifact + renderFirstRunPerfmonPrComment (VHS-REQ-707.12) › assembles a schema-versioned artifact from either source with cycles and wall time
- `tests/unit/perfmonSampleSeries.test.ts` › buildFirstRunPerfmonArtifact + renderFirstRunPerfmonPrComment (VHS-REQ-707.12) › defaults wall to null and cycles to empty, and fails closed on bad input
- `tests/unit/perfmonSampleSeries.test.ts` › buildFirstRunPerfmonArtifact + renderFirstRunPerfmonPrComment (VHS-REQ-707.12) › renders a PR comment with actor header, peak/pressure table, cycles, and the Mermaid chart
- `tests/unit/perfmonSampleSeries.test.ts` › buildFirstRunPerfmonArtifact + renderFirstRunPerfmonPrComment (VHS-REQ-707.12) › includes LabVIEW process rows when the series carries them
- `tests/unit/perfmonSampleSeries.test.ts` › buildFirstRunPerfmonArtifact + renderFirstRunPerfmonPrComment (VHS-REQ-707.12) › appends the per-state chart when a frame-timing alignment is supplied (VHS-REQ-707.21, #2342/#2343)
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv generic channels (VHS-REQ-715.1) › emits every counter as a host-independent channel, aligned and a superset of the named series
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv generic channels (VHS-REQ-715.1) › maps the named working-set series to total Working Set, never the private variant (VHS-REQ-715.1)
- `tests/unit/perfmonSampleSeries.test.ts` › parsePdhCsv generic channels (VHS-REQ-715.1) › captures an unrecognized counter as a channel even though it maps to no named series
- `tests/unit/perfmonCapturePlan.test.ts` › formatLogmanInterval (VHS-REQ-707.14) › formats whole seconds as [[hh:]mm:]ss
- `tests/unit/perfmonCapturePlan.test.ts` › formatLogmanInterval (VHS-REQ-707.14) › fails closed on non-integer, zero, negative, and out-of-range intervals
- `tests/unit/perfmonCapturePlan.test.ts` › labviewProcessCounters (VHS-REQ-707.14) › resolves the two LabVIEW process counters for an exact name
- `tests/unit/perfmonCapturePlan.test.ts` › labviewProcessCounters (VHS-REQ-707.14) › fails closed on an empty process name
- `tests/unit/perfmonCapturePlan.test.ts` › buildWindowsPerfmonCapturePlan (VHS-REQ-707.14) › builds a system-only logman lifecycle plan
- `tests/unit/perfmonCapturePlan.test.ts` › buildWindowsPerfmonCapturePlan (VHS-REQ-707.14) › adds the LabVIEW process counters when a process name is given
- `tests/unit/perfmonCapturePlan.test.ts` › buildWindowsPerfmonCapturePlan (VHS-REQ-707.14) › fails closed on an empty or whitespaced collector name and an empty output path
- `tests/unit/perfmonCapturePlan.test.ts` › buildWindowsPerfmonCapturePlan (VHS-REQ-707.14) › emits counters that round-trip through parsePdhCsv into the expected series (capture -> parse integration)
- `tests/unit/perfmonCapturePlan.test.ts` › describePerfmonCapturePlan (VHS-REQ-707.14) › renders the counter set and the ordered commands deterministically
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › defaults to the minimal profile (the 3 system counters, unchanged)
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › captures the expanded system counter set under the full profile
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › adds the expanded LabVIEW process counters under the full profile
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › appends arbitrary extra counters, deduped with order preserved
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › fails closed on an empty extra counter
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › fails closed on an unrecognized profile
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › fails closed on a non-array extraCounters (a bare string must not iterate per-char)
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › fails closed on a non-string labviewProcessName (null from untyped input)
- `tests/unit/perfmonCapturePlan.test.ts` › perfmon full-profile capture + generic channels (VHS-REQ-715.1, VHS-REQ-715.2) › round-trips a full-profile capture into generic host-independent channels
