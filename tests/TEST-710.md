# TEST-710: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/labviewContainerDiagnostics.test.ts tests/unit/diagnoseLabviewContainerScript.test.ts tests/unit/syncPatternFailureSignature.test.ts tests/unit/mprrCalibrationSurface.test.ts tests/unit/mprrCalibrationSurfaceRenderer.test.ts tests/unit/mprrAgentFeedbackCrossCheck.test.ts tests/unit/mprrStripImageDecoder.test.ts tests/unit/stopwatchCaptureAccuracy.test.ts tests/unit/mprrStopwatchSurfaceRenderer.test.ts tests/unit/mprrSharedContract.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-710.

- `tests/unit/labviewContainerDiagnostics.test.ts`
- `tests/unit/diagnoseLabviewContainerScript.test.ts`
- `tests/unit/syncPatternFailureSignature.test.ts` › decodeMachineStrip (VHS-REQ-710.4) › decodes a well-formed strip with matching checksum
- `tests/unit/syncPatternFailureSignature.test.ts` › decodeMachineStrip (VHS-REQ-710.4) › marks a wrong-length strip not well-formed
- `tests/unit/syncPatternFailureSignature.test.ts` › decodeMachineStrip (VHS-REQ-710.4) › detects a flipped checksum bit
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › reports healthy for a clean monotonic sequence
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › classifies a preamble mismatch (mislocated strip)
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › classifies a checksum mismatch (bit corruption)
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › classifies non-monotonic centiseconds (reordered/reset frames)
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › classifies a stalled clock when an expected step is given
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › classifies a dropped-frame gap when an expected step is given
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › reports fiducial-missing as the root cause over downstream symptoms
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › classifies strip-out-of-bounds when fiducials are present
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern (VHS-REQ-710.4) › throws on a non-array input
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern branch coverage (VHS-REQ-710.4) › reports a malformed (wrong-length) strip as preamble-mismatch when fiducials are present and in bounds
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern branch coverage (VHS-REQ-710.4) › stays healthy for a normal in-tolerance step when an expected step is given
- `tests/unit/syncPatternFailureSignature.test.ts` › analyzeSyncPattern branch coverage (VHS-REQ-710.4) › keeps the earliest frame as the offender when multiple frames share the dominant signature
- `tests/unit/mprrCalibrationSurface.test.ts` › mprr calibration contract constants (VHS-REQ-710.6) › mirrors the mprr eight-edge-fiducial surface
- `tests/unit/mprrCalibrationSurface.test.ts` › colorDistanceRgb (VHS-REQ-710.6) › computes the Euclidean RGB distance
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › reports CALIBRATED when the border is visible and all eight fiducials match
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › classifies border-missing over any marker fault (wrong surface entirely)
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › classifies fiducial-missing when an expected marker is not observed
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › classifies fiducial-misplaced when a present marker is out of bounds
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › classifies fiducial-color-drift when a present, in-bounds marker exceeds the tolerance
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › honors a stricter maximumColorDistance override
- `tests/unit/mprrCalibrationSurface.test.ts` › evaluateMprrCalibration (VHS-REQ-710.6) › fails closed on a non-array marker list and a non-positive tolerance
- `tests/unit/mprrCalibrationSurface.test.ts` › renderMprrCalibrationSummary (VHS-REQ-710.6) › summarizes a calibrated verdict and a faulted verdict deterministically
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts` › resolveMarkerRect (VHS-REQ-710.7) › mirrors mprr geometry: round, 12px minimum, clamp inside the surface
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts` › resolveMarkerRect (VHS-REQ-710.7) › applies the 12px minimum on a tiny surface
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts` › buildMprrCalibrationSurfaceMetadata (VHS-REQ-710.7) › emits the review-capture-calibration-surface-v1 contract
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts` › buildMprrCalibrationSurfaceMetadata (VHS-REQ-710.7) › fails closed on invalid dimensions
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts` › renderMprrCalibrationSurfaceHtml (VHS-REQ-710.7) › renders a bordered white surface with all eight colored markers
- `tests/unit/mprrCalibrationSurfaceRenderer.test.ts` › renderMprrCalibrationSurfaceHtml (VHS-REQ-710.7) › fails closed on invalid dimensions
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts` › crossCheckMprrAgentFeedback (VHS-REQ-710.8) › is authoritative when the screenshot cross-check agrees within the feedback budget
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts` › crossCheckMprrAgentFeedback (VHS-REQ-710.8) › is advisory when the screenshot cross-check disagrees but is within budget
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts` › crossCheckMprrAgentFeedback (VHS-REQ-710.8) › fails closed above the sealed-feedback budget regardless of cross-check
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts` › crossCheckMprrAgentFeedback (VHS-REQ-710.8) › honors an explicit feedback budget override
- `tests/unit/mprrAgentFeedbackCrossCheck.test.ts` › crossCheckMprrAgentFeedback (VHS-REQ-710.8) › fails closed on a bad packet timestamp, empty segment id, negative latency, and a non-positive budget
- `tests/unit/mprrStripImageDecoder.test.ts` › luminance (VHS-REQ-710.9) › computes Rec. 601 luma
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › decodes a clean strip to the printed centiseconds
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › decodes a non-trivial checksum value and is robust to noisy (non-0/255) luminance
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › honors a fixed threshold override
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › marks a bad preamble as not well-formed without throwing
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › detects a corrupted checksum (bit flip in payload) as not well-formed
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › fails closed on a short row and a non-positive bit count
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › fails closed on a non-finite luminance sample instead of silently zeroing the strip
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › fails closed on a non-finite threshold override
- `tests/unit/mprrStripImageDecoder.test.ts` › decodeMprrStripImage (VHS-REQ-710.9) › yields null centiseconds/checksum when the strip is too short to carry the payload
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › classifies a clean 12 fps run authoritative with ~12 effective fps and tiny error
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › estimates dropped capture frames from large capture gaps
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › estimates duplicate frames when the stopwatch does not advance
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › is advisory when recovered time drifts beyond one frame interval
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › is insufficient with too few readable frames or too short a run
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › computes over readable frames only when some strips are unreadable
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › fails closed on an empty frame set and a non-positive fps
- `tests/unit/stopwatchCaptureAccuracy.test.ts` › analyzeStopwatchCaptureAccuracy (VHS-REQ-710.10) › handles a single frame with null interval stats and an explicit tolerance
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › buildMprrStopwatchStripRegion (VHS-REQ-710.11) › places the strip at mprr geometry (top 7%, height 9%, full width)
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › buildMprrStopwatchStripRegion (VHS-REQ-710.11) › fails closed on tiny dimensions
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › renderMprrStopwatchSurfaceHtml (VHS-REQ-710.11) › renders exactly 40 strip cells that reconstruct the encoded machine strip
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › renderMprrStopwatchSurfaceHtml (VHS-REQ-710.11) › renders zero centiseconds as the preamble + zero payload + zero checksum
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › renderMprrStopwatchSurfaceHtml (VHS-REQ-710.11) › clamps the strip payload at the 24-bit ceiling while the printed time reflects the full elapsed value
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › renderMprrStopwatchSurfaceHtml (VHS-REQ-710.11) › floors a negative centiseconds on the unsigned strip + time but preserves the signed value in the diagnostic title
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › renderMprrStopwatchSurfaceHtml (VHS-REQ-710.11) › renders the black border and the strip band at the strip region
- `tests/unit/mprrStopwatchSurfaceRenderer.test.ts` › renderMprrStopwatchSurfaceHtml (VHS-REQ-710.11) › fails closed on non-finite centiseconds and tiny dimensions
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › vendors the contract from a tagged mprr release, byte-exact
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › keeps the rolling-block ring constants equal to the contract
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › keeps the vendored tools/tdms C# constants equal to the contract
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › records which upstream snapshot the tools/tdms copies came from
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › rejects a tampered contract and a literal extended past its declaration
