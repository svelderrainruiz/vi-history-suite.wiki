# VHS-REQ-707 Acceptance Criteria (part 1 of 2)

<!-- page-kind: note -->

- [[ADR-0028]] records the Mirror-Mode decision, is listed in the ADR index, cites
  this requirement, and states that it amends [[ADR-0012]]'s lightweight hosted-CI
  posture.
- VI authorship is human-only and Vagrant-only: the sole author edits VIs only
  on the Vagrant box, and the Docker channel plus all automation are consumers
  of authored VIs that never create or modify `.vi` binaries.
- The Docker Windows LabVIEW channel is run-only: it executes the shipped
  compiled runtime and is never used as an in-container development
  environment.
- The channels are sequenced: the Vagrant left channel is the precondition for
  entering the merge queue, and the merge queue's `merge_group` event triggers
  the hosted Docker right channel, after which the reconciler unifies both
  channel outputs.
- Queue safety is preserved: the required merge gate is a deterministic
  ledger-read / parity check that ingests both channels' committed or published
  outputs, never a live multi-GB image pull, so a registry outage cannot block
  the merge queue; the heavy pull/run is a best-effort evidence producer.
- Freshness is bound to a source revision: every channel record carries the
  source revision (and run id) it validated. The Vagrant left channel is the
  hard merge precondition. Right-channel parity is enforced only when a fresh
  right-channel record bound to the queued revision exists; when fresh
  right-channel evidence for the queued revision is absent (for example a
  registry outage produced no output), right-channel parity is advisory so the
  outage cannot block the queue. This keeps both parity (when fresh evidence
  exists) and outage immunity, and prevents an older published record from
  silently passing a different revision.
- A shared, pure comparison-report digest foundation computes the cross-actor
  identity values deterministically and independent of host noise: a
  `parityKey` over (version, fixtureSha, viPath, recipe) that groups
  runs of the same sample across actors (bitness is deliberately excluded so
  the x86 and x64 mirrors of one sample share a key; bitness is captured as
  actor fingerprint metadata instead), a canonical `reportSha256` over the
  normalized report artifact that all mirrors must agree on, and a stable actor
  fingerprint id for the interned actor registry.
- A mirror-benchmark ledger records mirror runs idempotently: the schema
  (`vi-history-suite/mirror-benchmark@v1`) is a normalized model of an interned
  `actors` registry keyed by fingerprint id plus an append-only `runs` fact
  table bound to a source revision, and the writer upserts a run row by
  (parityKey, actorRef, mode, sourceRevision) so re-recording the same run is a
  no-op and never a live image pull.
- A per-actor capability fingerprint is captured from within the actor's own
  runtime context: a virtual-machine guest self-reports its allotted vCPU, RAM,
  and disk (not the virtualization host's totals), so benchmark timings
  normalize against the resources the actor actually sees. The capture is a pure
  transform from raw readings into the interned fingerprint, rounded so trivial
  reading jitter does not change the derived actor id.
- The Vagrant left channel provides a benchmark producer that runs a real
  comparison on an already-authored VI through the shipped runtime, computes the
  parity digests, and records an idempotent ledger row with its from-within
  fingerprint; it never authors `.vi` binaries and performs no live image pull.
- A deterministic parity reconciler reads the committed ledger and, per
  `parityKey`, decides whether the mirrors agree: all present actors that
  completed successfully must produce the same `reportSha256`. The reconciler is
  a data-at-rest read (never a live image pull); the Vagrant left channel bound
  to the queued revision is the hard precondition, and right-channel parity is
  enforced only when a fresh right-channel record for that revision exists,
  otherwise it is advisory so an outage cannot block the queue.
- A pure perfmon sample-series contract normalizes a first-run performance
  trace captured on any mirror actor into one plot-ready columnar model
  (schema `vi-history-suite/perfmon-sample-series@v1`): a parser maps recognized
  Windows PDH-CSV counters to stable parallel series (total processor percent,
  available memory, disk-active percent, and, when a LabVIEW process was
  sampled, its processor percent and working set) with elapsed sample times, a
  derived interval, and per-series peaks, treats blank warm-up cells as missing,
  and fails closed on a non-PDH document; and a deterministic renderer projects
  the series into GitHub-native Mermaid xychart blocks so a pull request prints
  the first-run performance trace at runtime whether the run came from a Docker
  container or a self-hosted runner. A companion builder assembles the series
  with the actor, its source (Docker container or self-hosted runner), and
  per-cycle timing into the first-run performance-monitor artifact (schema
  `vi-history-suite/first-run-perfmon@v1`) that a renderer prints as the
  pull-request comment; the columnar series are the channel-per-series
  foundation for the eventual TDMS embedding. A renderer CLI ties the contract
  together end to end: it reads a captured PDH-CSV plus an optional capture
  window and actor fingerprint and emits either the artifact JSON or its
  pull-request comment for either mirror source, with the filesystem, clock, and
  engine injected so the command stays deterministic without a real capture.
- A pure TDMS channel model projects the first-run performance-monitor artifact
  into its eventual embedding target (schema
  `vi-history-suite/perfmon-tdms-model@v1`): each sample series becomes a named
  numeric channel in a `resource-samples` group with its unit, waveform
  increment, sample count, and peak carried as channel properties; the actor,
  source, cadence, and capture time become file and group properties; and the
  run's per-cycle timing becomes a second `run-cycles` group whose channels
  carry the cycle index and duration with each cycle outcome as a group
  property. Missing samples stay a no-value so a real TDMS writer serializes the
  model without re-deriving anything, and a companion renderer prints a
  deterministic layout summary. Pure and deterministic, with no I/O and no
  writer dependency.
- A pure capture plan builds the Windows `logman` command lifecycle a
  self-hosted runner executes to record the first-run trace as the PDH-CSV the
  parser consumes (schema `vi-history-suite/perfmon-capture-plan@v1`): the
  system processor, available-memory, and disk counters are always captured and
  the LabVIEW process counters are opt-in for an exact running process name,
  because `logman` resolves a process-counter instance at collector start so a
  cold first-run launch captures the system counters only. It fails closed on an
  empty collector name or output path and an out-of-range interval, exposes the
  ordered create/start/stop/delete commands as data, and a companion renderer
  describes the plan; executing it (spawning `logman`) lives in the actor
  harness so the builder stays pure and deterministic.
- A pure pipeline composes the whole contract for one mirror actor: it builds
  the capture plan, runs the capture around the first-run comparison through a
  single injected boundary, parses the resulting PDH-CSV, assembles the
  artifact, and returns both the rendered pull-request comment and the TDMS
  channel model. A Vagrant self-hosted runner and a Docker container actor each
  supply only their own capture function, so both sources print the same
  comment and feed the same embedding; it fails closed when the capture does
  not return a PDH-CSV string, and is deterministic given a deterministic
  capture and clock.
- A pure renderer emits the hardened native-PowerShell script that executes a
  capture plan on an actor whose only expected shell is Windows PowerShell 5.1
  (no Node, PowerShell Core, or bash): it runs the plan's logman lifecycle and
  the comparison, wrapping every native invocation under `Continue` in
  try/catch/finally so a nonzero exit, stderr text, or a missing executable
  never aborts the run and the exit code is read back explicitly; it always
  stops and deletes the collector and always writes the capture window from a
  `finally` block; it writes the window record as UTF-8 without a byte-order
  mark and resolves the real logman CSV filename; and it fails closed on a bad
  plan, an empty executable or window path, or a negative settle. Deterministic
  script text in, deterministic script text out; spawning it lives in the actor
  harness.
- A pure synchronizer correlates a captured perfmon trace with an mprr
  fiducial/stopwatch reference so a resource event is locatable in the
  deterministic-frame-rate replay: for each sample it derives the mprr frame
  index at the default twelve-frames-per-second rate, the printed stopwatch
  reading, the hundred-nanosecond timing-authority tick offset from frame zero,
  and the bit-exact forty-bit machine strip (an eight-bit preamble, a
  twenty-four-bit centiseconds payload, and an exclusive-or checksum) that mprr
  renders on that frame, and it correlates each series peak to its frame and
  stopwatch. Spatial calibration is the prerequisite for trust, so the
  synchronization is authoritative only when the supplied mprr calibration
  verdict is calibrated; it fails closed on a bad artifact, a missing
  calibration verdict, an unparsable capture time, or a non-positive frame rate.
  Pure and deterministic.
- A deterministic rolling-block ring buffer mirrors mprr's Windows zero-copy
  rolling-block memory IP so the MCP consumes an mprr replay with bounded RAM
  that cannot overflow: a single preallocated continuous byte ring with no
  per-write allocation (a contiguous read returns a zero-copy view and a
  wrap-spanning read a single copy), single-producer/single-consumer offsets,
  admission control that sizes required capacity to the maximum bytes over any
  three consecutive forty-five-second logical blocks plus ten percent and fails
  closed when the budget cannot hold that horizon, logical block ids over a
  hundred-nanosecond monotonic tick base with current-plus-reserved-next
  pinning, block-boundary variation classified non-authoritative above five
  percent, and a degradation policy that preserves short-packet continuity
  before long-packet completeness (short packets block or fail closed rather
  than overwrite pinned bytes; long packets defer). Pure and deterministic.
- A pure cross-session pattern analyzer serves the agent as the consumer: over
  multiple interactive sessions it correlates the per-session peak CPU, minimum
  available memory, peak disk, and LabVIEW processor and working-set footprint
  into per-metric trends (direction, slope, monotonicity, first-to-last delta),
  flags anomalous sessions by z-score, and emits ordered agent-readable
  interpretations that surface a monotonic working-set rise as a possible memory
  leak, falling available memory as rising pressure, and rising CPU or disk
  trends, so the agent gains longitudinal troubleshooting context. It orders
  sessions by capture time, needs at least two defined points for a trend, and
  fails closed on an empty observation set. Pure and deterministic.
- A pure frame-to-perfmon aligner lays a benchmark run's perfmon series onto
  the deterministically recorded video frames and splits both across the
  comparison pipeline states via mprr's stopwatch schema: it decodes each
  recorded frame's forty-bit machine strip to its centiseconds (fail-closed to
  null on a bad shape, preamble, or checksum), maps that stopwatch time onto
  the perfmon/state clock through one shared epoch offset, and binds each frame
  to the nearest perfmon sample and to the pipeline state whose window contains
  it, emitting a per-frame perf/state table and a per-state rollup. An
  undecodable frame or a missing perfmon sample is an explicit null, never a
  fabricated value; it fails closed on malformed input. Pure and deterministic
  (schema `vi-history-suite/frame-timing-alignment@v1`).
- A pure renderer projects that frame-timing alignment into GitHub-native
  Mermaid `xychart-beta` blocks keyed by pipeline state — the states are the
  categorical x-axis, one chart carries the per-state mean CPU and disk percent
  and a second the per-state mean available memory — so a pull request prints
  per-state resource pressure from the aligned frames. A null per-state mean
  renders as zero with the state still labeled, an empty rollup yields a plain
  note rather than a broken chart, and it is deterministic. The renderer is
  wired into the first-run performance-monitor pull-request comment: the
  per-state section is appended when a run carries a frame-timing alignment and
  omitted (never fabricated) otherwise.
- A pure per-state run-analytics model projects one comparison run into
  per-pipeline-state analytics (schema `vi-history-suite/per-state-run-analytics@v1`):
  for each state window it records the duration and rolls up the perfmon
  samples inside the window (mean and peak CPU and disk, mean and minimum
  available memory), tags the run's runtime and whether the host frame
  recording was on, and — when a frame-timing alignment is supplied — the
  recorded frame count per state. A state with no samples in its window yields
  explicit null rollups; it fails closed on malformed input. Pure and
  deterministic.
- A pure differ compares two per-state run-analytics models and reports, per
  state, the candidate-minus-reference duration and perfmon deltas (schema
  `vi-history-suite/cross-runtime-perf-diff@v1`); one differ serves both the
  cross-runtime comparison (reference host-native versus a container candidate)
  and the recording-overhead comparison (host recording-off versus
  recording-on), auto-classified by whether the runtimes differ. A metric
  absent on either side is an explicit null delta (never a fabricated zero),
  and a state present on only one side is surfaced rather than dropped. Pure
  and deterministic.
- A pure LabVIEW launch-timing parser reads the deterministic per-launch
  LabVIEW/LabVIEWCLI application log (host-native / mirror-mode only) so a run's
  LabVIEW launch dead time is separable from its active work (schema
  `vi-history-suite/labview-launch-timing@v1`): from one log document it extracts
  the identity headers (app name, version, run mode) and the deterministic
  lifecycle markers — the `#Date:` process start (second-precision), the
