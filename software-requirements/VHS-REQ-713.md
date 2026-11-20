# VHS-REQ-713: Real Windows Full-Matrix Runtime Validation Host

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

A real Windows hardening host shall validate the comparison runtime
across the full LabVIEW version x bitness grid (2020/2025/2026 x86/x64) and
both Docker container modes (Linux and Windows containers), covering the
host-native Windows grid and the Windows-container path — never exercised on
real hardware before — in addition to the single Vagrant x86/2026 track. The
runtime-conflict matrix driver is defined by a scenario manifest that covers
every cell in at least one conflict and one admit direction; each validated
host-native cell and each validated Windows-container image is recorded as its
own track in the committed runtime-validation ledger; and the host provisioning
procedure is captured as a reproducible checklist with a content digest. This
host uses Docker and therefore does not run the Vagrant release-attestation box
([[VHS-REQ-666]]), which stays a separate machine and is not replaced by this host.

## Acceptance Criteria

- The runtime-conflict matrix is a scenario manifest of thirty canonical rows
  across four families — six `bitness` (same year, opposite bitness ->
  `windows-host-bitness-conflict`), twelve `version` (same bitness, different
  year, both directions -> `windows-host-version-conflict`), six `match` (host
  equals selected on the default port -> `none`), and six `port` (host equals
  selected on a non-default VI Server port derived from the selected install's
  own LabVIEW.ini -> `none`) — with the caveat that any row whose SELECTED year
  is below the minimum comparison year is reclassified (across all families) to
  expect `labview-version-unsupported-for-comparison-report`, and `--scenario
  all` runs exactly the canonical rows without double-running any alias.
- A `--scenario light` tier selects a representative subset that still covers
  every SUPPORTED version-and-bitness cell in at least one conflict and one
  admit direction, plus selected-below-minimum coverage of the
  unsupported-for-comparison gate, so a lighter CI dispatch is available when
  the full thirty-row grid is too heavy.
- The legacy scenario ids `steady-A`, `steady-B`, `version-A`, `version-B`, and
  `port-A` remain accepted `--scenario` aliases that resolve to their canonical
  manifest row's parameters, so the existing prompt and dispatch keep working.
- Real-hardware validation (#2338/#2340) confirmed that a SELECTED year below
  the minimum comparison year is blocked as
  `labview-version-unsupported-for-comparison-report` (the unsupported-target
  gate fires before any bitness/version conflict or admit/port check), for
  EVERY family; so every selected-below-minimum row asserts that reason (and is
  not a conflict or admit/port validation), while supported-selected rows
  assert their family reason.
  The per-scenario summary additionally
  asserts the observed host and selected years equal the manifest row for
  version-family scenarios, so a version conflict is proven to arise from the
  intended year mismatch rather than an incidental one.
- The host validates the mprr-grounded performance pipeline end to end: a real
  Windows-native perfmon PDH-CSV captured around a real host-native comparison
  is projected into the `first-run-perfmon@v1` artifact and the
  `perfmon-tdms-model@v1` channel model (LabVIEW process channels present when
  the resident engine is sampled), `buildPerfmonMprrSync` maps each sample to
  the mprr stopwatch/frame timebase with a bit-exact 40-bit machine strip and
  is authoritative only when the mprr calibration verdict is calibrated, and
  the TDMS/artifact byte stream round-trips through the
  `DeterministicRollingBlockRing` byte-identical with fail-closed three-block
  admission control.
- A dev-only live mprr timing-stopwatch surface (rendered full-screen, its
  40-bit machine strip a verbatim client-side port of the shipped strip
  encoding) provides a ground-truth per-frame capture clock: captured at or
  above the target frame rate, each frame's strip decodes to an exact
  centisecond timestamp so screen-capture cadence is validated and screen
  frames anchor to a real-time base. The command that launches it is
  contributed in `package.json` but is only registered/activated in the
  Extension Development Host on Windows (guarded by the extension development
  mode); in a packaged VSIX it is never registered and is not invokable, so it
  is not a shipped user-facing command.
- The 12fps screen capture and the 1Hz perfmon log are folded into a
  deterministic timing-correlation model (`vi-history-suite/timing-correlation@v1`)
  that binds each captured screen frame to its perfmon second (frame index /
  fps), recording per second the frame count, the observed on-screen stopwatch
  reading, and its delta from the prior second; a cross-run post-processor
  (`vi-history-suite/timing-correlation-signature@v1`) folds the per-run
  summaries into a repeatable signature vector and returns a fail-closed
  determinism verdict that passes only when every run is stopwatch-authoritative
  and the effective fps, frames-per-second, and stopwatch-delta-per-second stay
  within tolerance across runs.

## Agent Work Scope

- Generalize `scripts/runWindowsRuntimeMatrix.js` from the fixed five-scenario
  enum into the scenario manifest with legacy-id aliases, keeping the manifest
  and its selection/summary logic pure and unit tested without a runtime; the
  PowerShell helper stays scenario-agnostic (it launches the host install,
  selects the configured runtime, and asserts the expected blocked reason).
  Record a ledger track only from a genuine passing real-runtime run — never
  fabricate ledger evidence — and capture the host provisioning checklist with
  a content digest under `docs/`. Do not remove or weaken the Vagrant
  release-attestation track ([[VHS-REQ-666]]), and never name or invoke Vagrant or
  a hypervisor from `.github/workflows` ([[VHS-REQ-599]]).
- Keep the Part E real-hardware driver (`scripts/windows-perfmon-mprr-driver.cjs`)
  an inventory-exempt `.cjs` that drives the shipped `out/reporting/mirror` and
  `out/reporting/syncDiagnostics` modules verbatim; the portable pipeline
  contract is guarded by `tests/unit/windowsPerfmonMprrPipeline.test.ts`, and
  the real Windows-native run is recorded in the ledger (never fabricated). The
  driver captures with `logman` (an elevated PDH-CSV collector) starting while
  LabVIEW is closed so the trace spans the LabVIEW closed-to-open transition
  (logman binds the `\Process(LabVIEW)` instance dynamically when it appears);
  it derives a single-`-c` logman argv from the shipped plan's counter set for
  logman builds that reject repeated `-c`, retaining the shipped plan and
  capture script as evidence. Keep the dev-only live timing-stopwatch surface
  (`src/dev/timingStopwatchSurface.ts`) pure/testable and its host binding
  (`src/dev/timingStopwatchHost.ts`) registered only in the Extension
  Development Host on Windows (its browser resolution and paired perfmon/logman
  capture are Windows-specific).

## Implementation References

- `scripts/runWindowsRuntimeMatrix.js`
- `scripts/windows-perfmon-mprr-driver.cjs`
- `src/dev/timingStopwatchSurface.ts`
- `src/dev/timingStopwatchHost.ts`
- `src/reporting/mirror/timingCorrelationModel.ts`
- `src/reporting/mirror/timingCorrelationSignature.ts`
- `docs/requirements/runtime-validation-ledger.json`
- `docs/windows-hardening-host.md`

## Verification References

- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`
- `tests/unit/windowsPerfmonMprrPipeline.test.ts`
- `tests/unit/timingStopwatchSurface.test.ts`
- `tests/unit/timingCorrelationModel.test.ts`
- `tests/unit/timingCorrelationSignature.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `manual:windows-hardening-host-matrix`
- `manual:windows-perfmon-mprr-pipeline`

## Evidence Files

- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`
- `tests/unit/windowsPerfmonMprrPipeline.test.ts`
- `tests/unit/timingStopwatchSurface.test.ts`
- `tests/unit/timingCorrelationModel.test.ts`
- `tests/unit/timingCorrelationSignature.test.ts`

## Change Guidance

- Evolve the scenario manifest additively and keep every legacy alias resolving
  to its canonical row so existing dispatch keeps working; when a new LabVIEW
  year or bitness enters the grid, extend `MATRIX_YEARS`/`MATRIX_BITNESSES` and
  the ledger tracks together, and keep ledger recording gated on genuine
  real-runtime evidence.

## TestID

[[TEST-713]]
