# TEST-707: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/mirrorModeGovernance.test.ts tests/unit/mirrorCapabilityFingerprint.test.ts tests/unit/mirrorLeftProducer.test.ts tests/unit/renderFirstRunPerfmonScript.test.ts tests/unit/perfmonTdmsModel.test.ts tests/unit/firstRunPerfmonPipeline.test.ts tests/unit/perfmonCaptureScript.test.ts tests/unit/perfmonMprrSync.test.ts tests/unit/perStateRunAnalytics.test.ts tests/unit/crossRuntimePerfDiff.test.ts tests/unit/mprrSharedContract.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-707.

- `tests/unit/mirrorModeGovernance.test.ts` › Mirror-Mode dual real-runtime validation governance (VHS-REQ-707) › records the Mirror-Mode decision in an indexed ADR that cites the requirement and amends ADR-0012 (VHS-REQ-707.1)
- `tests/unit/mirrorModeGovernance.test.ts` › Mirror-Mode dual real-runtime validation governance (VHS-REQ-707) › documents human-only, Vagrant-only VI authorship with automation as consumers only (VHS-REQ-707.2)
- `tests/unit/mirrorModeGovernance.test.ts` › Mirror-Mode dual real-runtime validation governance (VHS-REQ-707) › documents the Docker Windows LabVIEW channel as run-only (no in-container development) (VHS-REQ-707.3)
- `tests/unit/mirrorModeGovernance.test.ts` › Mirror-Mode dual real-runtime validation governance (VHS-REQ-707) › documents the Vagrant-precondition then merge_group Docker then reconciler sequencing (VHS-REQ-707.4)
- `tests/unit/mirrorModeGovernance.test.ts` › Mirror-Mode dual real-runtime validation governance (VHS-REQ-707) › documents a deterministic, queue-safe required gate that is never a live image pull (VHS-REQ-707.5)
- `tests/unit/mirrorModeGovernance.test.ts` › Mirror-Mode dual real-runtime validation governance (VHS-REQ-707) › binds freshness to a source revision and makes right-channel parity advisory on absent fresh evidence (VHS-REQ-707.6)
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › converts bytes to MB/GB units with the from-within (allotted) values
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › rounds so trivial disk/ram jitter does not fork the derived actor id
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › changes the id on a real capacity change (different allotment)
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › accepts diskFreeBytes=0 (full disk) — no stricter than the ledger schema
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › fails closed on bad role/capturedFrom/bitness and non-positive numbers
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › fails closed on a negative or non-numeric free-disk reading
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › buildCapabilityFingerprint (VHS-REQ-707.9) › fails closed when inputs are not an object
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › captureLocalCapabilityInputs (VHS-REQ-707.9) › reads cpu/ram from injected os deps (host-native actor)
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › captureLocalCapabilityInputs (VHS-REQ-707.9) › falls back to Node os built-ins when no osDeps are injected
- `tests/unit/mirrorCapabilityFingerprint.test.ts` › captureLocalCapabilityInputs (VHS-REQ-707.9) › fails closed when no cpus are reported (consistent with buildCapabilityFingerprint)
- `tests/unit/mirrorLeftProducer.test.ts` › Vagrant left-channel producer composition (VHS-REQ-707.10) › captures a from-within fingerprint and records a matching idempotent ledger row
- `tests/unit/mirrorLeftProducer.test.ts` › Vagrant left-channel producer composition (VHS-REQ-707.10) › records a distinct warm-cycle row alongside the cold one
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon parseArgs (VHS-REQ-707.12) › parses required + optional flags
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon parseArgs (VHS-REQ-707.12) › fails closed on missing --pdh-csv, bad --source, mutual exclusivity, missing value, unknown flag
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon parseArgs (VHS-REQ-707.12) › allows --help without required flags
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › prints usage under --help
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › renders the PR comment by default (source used as actor when none given)
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › emits the raw artifact JSON under --json with actor + wall + cycles from window/fingerprint
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › --actor overrides the fingerprint actor and a window without startMs falls back to the clock
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › exits 2 on a usage error and on a read error
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › exits 2 when the compiled engine module cannot be loaded
- `tests/unit/renderFirstRunPerfmonScript.test.ts` › renderFirstRunPerfmon main (VHS-REQ-707.12) › runs with no injected dependencies, exercising the default streams, fs, clock, cwd, and compiled engine
- `tests/unit/perfmonTdmsModel.test.ts` › buildPerfmonTdmsModel (VHS-REQ-707.13) › maps every series to a channel and cadence/peaks/actor to properties
- `tests/unit/perfmonTdmsModel.test.ts` › buildPerfmonTdmsModel (VHS-REQ-707.13) › adds a run-cycles group with index + duration channels and per-cycle outcome properties
- `tests/unit/perfmonTdmsModel.test.ts` › buildPerfmonTdmsModel (VHS-REQ-707.13) › omits LabVIEW channels, the cycles group, and wall_ms for a minimal system-only artifact
- `tests/unit/perfmonTdmsModel.test.ts` › buildPerfmonTdmsModel (VHS-REQ-707.13) › carries a null peak as an omitted channel property (no numeric samples)
- `tests/unit/perfmonTdmsModel.test.ts` › buildPerfmonTdmsModel (VHS-REQ-707.13) › fails closed on a non-artifact and on an artifact without a parsed series
- `tests/unit/perfmonTdmsModel.test.ts` › renderPerfmonTdmsLayoutSummary (VHS-REQ-707.13) › lists groups, channels, units, and sample depth deterministically
- `tests/unit/firstRunPerfmonPipeline.test.ts` › runFirstRunPerfmonPipeline (VHS-REQ-707.15) › composes plan -> capture -> parse -> artifact -> {PR comment, TDMS model}
- `tests/unit/firstRunPerfmonPipeline.test.ts` › runFirstRunPerfmonPipeline (VHS-REQ-707.15) › uses cycles returned by the capture when the input omits them
- `tests/unit/firstRunPerfmonPipeline.test.ts` › runFirstRunPerfmonPipeline (VHS-REQ-707.15) › input cycles override capture cycles
- `tests/unit/firstRunPerfmonPipeline.test.ts` › runFirstRunPerfmonPipeline (VHS-REQ-707.15) › falls back to the default clock and a null wall when the capture returns no window
- `tests/unit/firstRunPerfmonPipeline.test.ts` › runFirstRunPerfmonPipeline (VHS-REQ-707.15) › treats a reversed window (endMs < startMs) as no window instead of a negative wall
- `tests/unit/firstRunPerfmonPipeline.test.ts` › runFirstRunPerfmonPipeline (VHS-REQ-707.15) › fails closed on a missing capture function and a non-CSV capture result
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › emits the logman lifecycle from the plan and the comparison invocation
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › hardens every native call: Continue + try/catch/finally + explicit exit-code readback
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › always stops + deletes the collector and always writes the window from finally
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › records the capture window shape the pipeline consumes
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › uses only native tooling — no node, pwsh, or bash
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › inserts a warm-up sleep only when settleSeconds is positive
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › quotes literals safely so a single quote in an argument cannot break out
- `tests/unit/perfmonCaptureScript.test.ts` › renderWindowsPerfmonCaptureScript (VHS-REQ-707.16) › fails closed on a bad plan, empty executable, empty window path, and a bad settle
- `tests/unit/perfmonMprrSync.test.ts` › encodeMprrMachineStrip (VHS-REQ-707.17) › reproduces the 40-bit strip bit-for-bit
- `tests/unit/perfmonMprrSync.test.ts` › encodeMprrMachineStrip (VHS-REQ-707.17) › clamps out-of-range centiseconds into the 24-bit payload
- `tests/unit/perfmonMprrSync.test.ts` › formatMprrStopwatchText (VHS-REQ-707.17) › renders HH:MM:SS.cc
- `tests/unit/perfmonMprrSync.test.ts` › buildPerfmonMprrSync (VHS-REQ-707.17) › correlates samples to frames, stopwatch, and the bit-exact strip when calibrated
- `tests/unit/perfmonMprrSync.test.ts` › buildPerfmonMprrSync (VHS-REQ-707.17) › maps frame indices exactly at a clean frame rate
- `tests/unit/perfmonMprrSync.test.ts` › buildPerfmonMprrSync (VHS-REQ-707.17) › marks out-of-window samples unmapped (null) and stays advisory when uncalibrated
- `tests/unit/perfmonMprrSync.test.ts` › buildPerfmonMprrSync (VHS-REQ-707.17) › marks pre-fiducial samples unmapped (null) with negative authority ticks
- `tests/unit/perfmonMprrSync.test.ts` › buildPerfmonMprrSync (VHS-REQ-707.17) › correlates the LabVIEW process peaks when present
- `tests/unit/perfmonMprrSync.test.ts` › buildPerfmonMprrSync (VHS-REQ-707.17) › fails closed on a bad artifact, missing calibration, bad epoch, bad frame rate, and unparsable capture time
- `tests/unit/perfmonMprrSync.test.ts` › renderPerfmonMprrSyncSummary (VHS-REQ-707.17) › summarizes the correlation with per-peak frame + stopwatch
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › rolls perfmon samples up per state window and records durations
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › yields null rollups (never fabricated) for a state with no samples in its window
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › surfaces per-state recorded frame counts when a frame-timing alignment is supplied
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › reports null (not a fabricated 0) for a state the alignment does not cover (#2344 review)
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › fails closed on an inconsistent or malformed alignment (#2344 review)
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › treats a null perfmon cell as missing, not zero
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › is deterministic: identical input yields identical output
- `tests/unit/perStateRunAnalytics.test.ts` › buildPerStateRunAnalytics (VHS-REQ-707.22, #2344) › fails closed at the input boundary
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › reports candidate-vs-reference per-state duration and perfmon deltas (cross-runtime)
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › auto-classifies same-runtime, recording-toggled runs as recording-overhead
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › honors an explicit kind override
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › surfaces a state present on only one side rather than dropping it
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › returns a null delta (not zero) when a metric is missing on a side
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › is deterministic and fails closed on non-analytics input
- `tests/unit/crossRuntimePerfDiff.test.ts` › diffPerStateAnalytics (VHS-REQ-707.23, #2344) › fails closed on a malformed states row (missing durationMs / NaN metric) (#2344 review)
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › vendors the contract from a tagged mprr release, byte-exact
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › keeps the rolling-block ring constants equal to the contract
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › keeps the vendored tools/tdms C# constants equal to the contract
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › records which upstream snapshot the tools/tdms copies came from
- `tests/unit/mprrSharedContract.test.ts` › mprr shared contract pin (VHS-REQ-707.18, VHS-REQ-710) › rejects a tampered contract and a literal extended past its declaration
