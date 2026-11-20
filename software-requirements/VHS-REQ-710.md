# VHS-REQ-710: NI LabVIEW Linux Container Setup Diagnostics

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

The toolset shall provide a diagnostics capability that reports, as a
single agent-facing verdict, whether the NI LabVIEW Linux container is set up
and ready to run a real VI comparison, and when it is not, the exact next
remediation.

## Acceptance Criteria

- A pure, deterministic engine maps gathered container probe readings to an
  ordered set of staged checks (docker CLI, docker daemon, image presence,
  in-container LabVIEWCLI, LabVIEW engine, the advisory LVCompare source-control
  diff tool, and licensing) where each check carries a stable check id and a
  pass, warn, fail, or skip status, and a dependent check whose prerequisite is
  unmet is recorded as skip rather than a misleading pass; the engine fails
  closed on malformed probes.
- The engine emits an overall worst-of status and a ready-to-compare boolean
  that is true only when every critical check passes and no optional smoke probe
  that was actually attempted has failed, so that advisory warnings such as an
  unknown licensing state or a missing LVCompare source-control diff tool (which
  is distinct from, and not required by, the LabVIEWCLI CreateComparisonReport
  operation) do not block readiness while a LabVIEWCLI-launch or comparison-smoke
  probe that ran and failed does, and it names the first actionable remediation
  as the next action.
- A command-line entry point gathers the real probes through an injected docker
  boundary and renders the verdict as text, JSON, JSON Schema, or Markdown,
  exiting zero only when ready to compare and non-zero when a critical check
  fails or the compiled engine cannot be loaded.
- A pure synchronization-pattern analyzer decodes the fiducial-and-stopwatch
  sequence, namely the corner fiducial markers and the forty-bit machine strip
  of an eight-bit preamble, a twenty-four-bit centiseconds payload, and an
  exclusive-or checksum, and classifies the dominant failure signature of a
  captured sequence in root-cause order (missing fiducials, out-of-bounds strip,
  preamble mismatch, checksum mismatch, non-monotonic, stalled, or gapped
  centiseconds) so a synchronization fault is localized mechanically rather than
  by frame inspection.
- The same engine supports multiple hardware/runtime variants, including a
  host-native variant on Linux and on Windows: for a host-native variant the
  docker and image checks are recorded not-applicable (skip) and readiness rests
  on the host LabVIEW tooling checks, whereas the container variant additionally
  requires docker and the image; the command-line entry point selects the
  variant, gathers operating-system-appropriate host probes, and emits
  operating-system-appropriate remediation.
- A pure calibration-surface evaluator grounds the spatial prerequisite in the
  authoritative mprr `review-capture-calibration-surface-v1` contract: a
  captured full-screen surface is calibrated only when its solid black border
  is visible and all eight edge fiducial markers are detected, each within its
  fixed screen-relative rectangle and within a maximum Euclidean RGB distance
  of sixty of its distinct expected color. It classifies the dominant fault in
  root-cause order (a missing border is the wrong surface entirely, before a
  missing marker, before a misplaced marker, before a color drift) and fails
  closed on a non-array marker list or a non-positive tolerance, so a temporal
  stopwatch reading is trusted only after the capture is proven geometrically
  aligned.
- A pure cross-platform renderer reproduces the mprr calibration surface on a
  non-Windows host as a self-contained HTML document — a white field with a
  solid black border and the eight edge fiducials at their exact screen-relative
  rectangles and expected colors, with marker geometry mirroring mprr's
  round/twelve-pixel-minimum/clamp rule — and builds the matching
  `review-capture-calibration-surface-v1` metadata, so a headless capture on
  Linux is validated against the same calibration contract mprr uses on Windows.
  It fails closed on dimensions below sixty-four pixels. Pure and deterministic.
- A pure deterministic agent-feedback cross-check mirrors mprr ADR-0041 for the
  calibration surface: the primary feedback surface is packet-derived and a
  screenshot is only the fallback cross-check witness, so a calibration segment
  is authoritative only when the screenshot witness agrees with the
  packet-derived contract and the sealed-feedback latency is within the
  ten-second budget, fails closed above the budget, and is otherwise advisory
  agent assistance that never overrides the authority floor. It keys on the
  packet timestamp under a shared segment identity and fails closed on a
  non-finite timestamp, an empty segment id, or a negative latency. Pure and
  deterministic.
- A pure image-processing decoder recovers the printed stopwatch time from a
  captured frame: it segments a sampled strip luminance row into forty cells,
  samples each cell's middle third, thresholds to a bit at the min/max midpoint
  (or a fixed override), and decodes the eight-bit preamble, twenty-four-bit
  centiseconds payload, and exclusive-or checksum, reporting whether the strip
  is well-formed without throwing. It fails closed on a row shorter than the
  cell count, a non-positive cell count, or a non-finite luminance sample or
  threshold. Pure and deterministic.
- A pure analyzer measures how accurately the decoded stopwatch tracks real
  time at a nominal capture cadence: from a sequence of captured frames (capture
  timestamp plus decoded centiseconds) it computes the effective frame rate,
  inter-frame interval jitter, dropped and duplicate frame estimates, and the
  recovered-versus-capture time error, and classifies the run authoritative when
  the error is within one frame interval, advisory when it exceeds it, and
  insufficient when there are too few readable frames or too short a run. It
  fails closed on an empty frame set or a non-positive frame rate. Pure and
  deterministic.
- A pure cross-platform stopwatch-surface renderer draws the mprr stopwatch on
  a non-Windows host as HTML: the forty-bit machine strip as black/white cells
  at mprr's strip region (top seven percent, height nine percent, full width)
  with the printed HH:MM:SS.cc time and a black border. The strip payload
  clamps to the twenty-four-bit ceiling while the printed time reflects the full
  elapsed value, so a headless capture decodes back to the same centiseconds. A
  negative reading — a signed difference such as a cross-time-zone or
  cross-source capture skew — floors to zero on the unsigned strip and printed
  time, while the diagnostic HTML title preserves the true signed centiseconds
  so the difference is not lost. It fails closed on non-finite centiseconds or
  dimensions below sixty-four pixels.
  Pure and deterministic.

## Agent Work Scope

- Keep the engine pure and dependency-free so the readiness contract is unit
  tested without a container; the CLI performs the docker probing through an
  injected boundary. This diagnostics capability never authors `.vi` binaries.

## Implementation References

- `docs/architecture/adr/ADR-0029-agent-facing-runtime-and-container-diagnostics.md`
- `docs/architecture/adr/ADR-0032-deterministic-packet-derived-agent-feedback-with-screenshot-cross-check.md`
- `src/reporting/containerDiagnostics/labviewContainerDiagnostics.ts`
- `src/reporting/syncDiagnostics/syncPatternFailureSignature.ts`
- `src/reporting/syncDiagnostics/mprrCalibrationSurface.ts`
- `src/reporting/syncDiagnostics/mprrCalibrationSurfaceRenderer.ts`
- `src/reporting/syncDiagnostics/mprrAgentFeedbackCrossCheck.ts`
- `src/reporting/syncDiagnostics/mprrStripImageDecoder.ts`
- `src/reporting/syncDiagnostics/stopwatchCaptureAccuracy.ts`
- `src/reporting/syncDiagnostics/mprrStopwatchSurfaceRenderer.ts`
- `scripts/diagnoseLabviewContainer.js`

## Verification References

- `tests/unit/labviewContainerDiagnostics.test.ts`
- `tests/unit/diagnoseLabviewContainerScript.test.ts`
- `tests/unit/syncPatternFailureSignature.test.ts`
- `tests/unit/mprrCalibrationSurface.test.ts`
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts`
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts`
- `tests/unit/mprrStripImageDecoder.test.ts`
- `tests/unit/stopwatchCaptureAccuracy.test.ts`
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts`
- `tests/unit/mprrSharedContract.test.ts`

## Evidence Files

- `tests/unit/labviewContainerDiagnostics.test.ts`
- `tests/unit/diagnoseLabviewContainerScript.test.ts`
- `tests/unit/syncPatternFailureSignature.test.ts`
- `tests/unit/mprrCalibrationSurface.test.ts`
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts`
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts`
- `tests/unit/mprrStripImageDecoder.test.ts`
- `tests/unit/stopwatchCaptureAccuracy.test.ts`
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts`
- `tests/unit/mprrSharedContract.test.ts`

## Change Guidance

- Evolve the diagnostics contract additively (schema id
  `vi-history-suite/labview-container-diagnostics@v1`); add new staged checks at
  the end of the order and keep the skip-on-unmet-prerequisite staging so the
  verdict never overstates readiness.

## TestID

[[TEST-710]]
