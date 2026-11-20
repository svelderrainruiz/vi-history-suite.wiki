# TEST-713: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runWindowsRuntimeMatrixScript.test.ts tests/unit/windowsPerfmonMprrPipeline.test.ts tests/unit/timingStopwatchSurface.test.ts tests/unit/timingCorrelationModel.test.ts tests/unit/timingCorrelationSignature.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-713.

- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`
- `tests/unit/windowsPerfmonMprrPipeline.test.ts` › Windows perfmon -> TDMS -> mprr replay pipeline (VHS-REQ-713.5) › projects a captured PDH-CSV into the first-run-perfmon@v1 artifact and perfmon-tdms-model@v1 channel model
- `tests/unit/windowsPerfmonMprrPipeline.test.ts` › Windows perfmon -> TDMS -> mprr replay pipeline (VHS-REQ-713.5) › synchronizes samples to the mprr stopwatch/frame timebase, authoritative only when calibrated (VHS-REQ-713.5)
- `tests/unit/windowsPerfmonMprrPipeline.test.ts` › Windows perfmon -> TDMS -> mprr replay pipeline (VHS-REQ-713.5) › replays the TDMS/artifact byte stream through the bounded-RAM ring: fail-closed admission + byte-identical round-trip (VHS-REQ-713.5)
- `tests/unit/windowsPerfmonMprrPipeline.test.ts` › Windows perfmon -> TDMS -> mprr replay pipeline (VHS-REQ-713.5) › reports a cross-session pattern over two captures for agent troubleshooting (VHS-REQ-713.5)
- `tests/unit/timingStopwatchSurface.test.ts` › renderLiveTimingStopwatchHtml (VHS-REQ-713.6) › is a deterministic full-viewport HTML document
- `tests/unit/timingStopwatchSurface.test.ts` › renderLiveTimingStopwatchHtml (VHS-REQ-713.6) › positions the 40-cell strip at the mprr strip region (7vh..16vh, full width) (VHS-REQ-713.6)
- `tests/unit/timingStopwatchSurface.test.ts` › renderLiveTimingStopwatchHtml (VHS-REQ-713.6) › ports the shipped strip encoding verbatim: 10100101 preamble + 24-bit cs + 8-bit XOR checksum (VHS-REQ-713.6)
- `tests/unit/timingStopwatchSurface.test.ts` › renderLiveTimingStopwatchHtml (VHS-REQ-713.6) › uses the decoder bit convention (bit 1 = black, 0 = white) and animates at frame rate (VHS-REQ-713.6)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › binds a 60s 12fps capture to 60 perfmon seconds with 12 frames and a 100cs stopwatch delta each second
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › is deterministic: identical input yields identical output (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › scales the per-sample frame window by sampleIntervalSec (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › does not borrow a later second reading across a decode gap in a second (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › carries the paired resource sample into each correlation second (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › fails closed on invalid inputs (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › passes through null effective fps and classification when the analyzer values are omitted (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › folds null perfmon channels and unreadable frames to null aggregates (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › treats a well-formed frame carrying a null decoded reading as unread (VHS-REQ-713.7)
- `tests/unit/timingCorrelationModel.test.ts` › buildTimingCorrelationModel (VHS-REQ-713.7) › rejects a non-finite decoded reading (NaN/Infinity) as unread (VHS-REQ-713.7)
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › folds three authoritative runs into a deterministic signature vector + PASS verdict
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › fails the determinism verdict when a run is not authoritative (VHS-REQ-713.7)
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › fails closed when a run is missing a timing metric rather than silently dropping it (VHS-REQ-713.7)
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › fails when the stopwatch delta drifts outside the 98..102cs band (VHS-REQ-713.7)
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › fails when effective fps spreads too far across runs (VHS-REQ-713.7)
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › honors custom tolerance bands (VHS-REQ-713.7)
- `tests/unit/timingCorrelationSignature.test.ts` › buildTimingCorrelationSignature (VHS-REQ-713.7) › fails closed on fewer than two runs (VHS-REQ-713.7)
