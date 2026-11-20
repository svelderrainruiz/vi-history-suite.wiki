# VHS-REQ-156: Linux Host-Native Headless Comparison Invocation

## Status

Active

## Parent

VHS-SYS-REQ-007

## Area

Comparison Reports

## Statement

When the active runtime selection is host-native LabVIEW CLI on
Linux, the comparison execution path shall invoke LabVIEW headless
unconditionally (matching the Docker Linux LabVIEW image, which always forces
`-Headless`) so a comparison never opens an interactive LabVIEW GUI window and
a broken `HeadlessManager` (LabVIEW logs `Failed to initialize headless
LabVIEW.`) or the `(Hex 0x8) File permission error.` +
`CreateComparisonReport operation failed.` stderr signature is classified into
an actionable failure reason instead of an unbounded stall.

## Acceptance Criteria

- Linux host-native LabVIEWCLI args always include `-Headless`; there is no
  opt-out environment variable.
- The Linux container provider continues to invoke LabVIEWCLI with
  `-Headless`.
- Windows host-native invocations remain unchanged unless
  `LV_RTE_HEADLESS=1` or an explicit headless request is present.
- Headless-log scanning emits `linux-headless-init-failed` when
  `Failed to initialize headless LabVIEW.` is observed.
- Stderr classification recognizes the LabVIEW error 8 /
  `CreateComparisonReport operation failed.` failure with reason
  `labview-cli-create-report-permission-error`.
- Either Linux headless reason (`linux-headless-init-failed` or
  `linux-headless-recursive-load`) wins over more general stderr or
  LabVIEW CLI diagnostic-log reasons. The comparison runs a single attempt
  (single-cycle timed loop) with no headless-session-reset retry, so a
  classified headless failure is surfaced as a genuine result rather than
  retried.
- Before launching LabVIEWCLI, Linux host-native `labview-cli` runs read
  the active `labview.conf` (searched under
  `~/natinst/.config/LabVIEW-<version>/`,
  `~/.config/natinst/LabVIEW-<version>/`, and
  `/etc/natinst/LabVIEW-<version>/`) and block execution with
  `blockedReason: 'linux-vi-server-tcp-disabled'` when
  `server.tcp.enabled=False`, when the key is absent in a readable
  config, or when no candidate config is readable at all (NI Linux
  defaults VI Server TCP off, so the surface cannot be confirmed
  enabled). When the runtime selection does not carry an explicit
  `requestedLabviewVersion`, the year is inferred from the resolved
  `labviewExe` directory segment (e.g. `LabVIEW-2026-64`) so the preflight
  can still locate the config. The `lvcompare` engine is exempt from this
  preflight because it does not connect to LabVIEW VI Server. When VI Server
  TCP is enabled, the Linux host-native comparison does NOT pass `-PortNumber`
  to LabVIEWCLI: it lets LabVIEWCLI auto-connect to the running VI Server
  (LabVIEWCLI resolves the port itself). Passing `-PortNumber` explicitly —
  even the resolved, disk-declared `server.tcp.port` — drives a divergent
  LabVIEWCLI VI-Server attach path that recursive-loads the packed Getting
  Started Window (`GSW.lvlibp/GSW_MainPanel.vi`) on Linux host-native LabVIEW
  2026 and fails the operation (exit 157 / `linux-headless-recursive-load`);
  this was proven by a reversible single-variable toggle (present → recursion,
  absent → success) and generalizes the previously-scoped "fabricated 3363"
  observation to ANY explicit `-PortNumber` ([[VHS-REQ-706]]). Because the Linux
  host-native path no longer supplies `-PortNumber`, a declared
  `server.tcp.port` is NOT required to proceed; the prior
  `linux-vi-server-tcp-port-unknown` fail-closed block is removed for this
  path (a still-required `server.tcp.enabled=True` remains enforced as above).
- Linux host-native runs mirror the staged VI inputs and report output
  under a short tmpdir (default `${os.tmpdir()}/vi-history-suite-runtime`,
  overridable via `LVIE_LINUX_RUNTIME_TMPDIR`, opt-out via
  `LVIE_LINUX_DISABLE_RUNTIME_TMPDIR=1`) before invoking LabVIEWCLI. The
  "already inside the tmp root" guard uses an exact directory boundary
  match so similarly-prefixed paths (e.g. `/tmp/foo` vs `/tmp/foo-old`)
  do not falsely disable the workaround. The
  rewritten command targets the tmp paths; on success the produced
  report and any sibling assets are copied back to the canonical
  `reportFilePath`. The tmp directory is removed after every run
  (success or failure). This works around a LabVIEW 2026 (26.1.1f1)
  Linux path-table corruption that surfaces as
  `Possible path leak, unable to purge elements of base #0` followed by
  `(Hex 0x8) File permission error.` when staged inputs live under
  deep, dot-prefixed paths such as
  `~/.config/Code/User/workspaceStorage/...`.
- Copying the generated report and its sibling `<report>_files` asset
  tree back to the canonical `reportFilePath` is resilient to the
  read-only directories LabVIEW emits (for example the `support/`
  folder): a prior run's destination is removed by normalizing
  permissions (`chmod`) and retrying on `EACCES`/`EPERM` rather than
  relying on force-overwrite, and the freshly copied tree is normalized
  to owner-writable so subsequent runs can replace it. When the report
  command itself succeeds but this copy-back step fails, the runtime
  surfaces the distinct `failureReason: 'report-finalize-failed'` (with a
  diagnostic note naming the copy failure) instead of misclassifying it
  as `command-spawn-failed`. When the copy-back still cannot clear the
  destination after the permission reset (an `EPERM`/`EACCES` typically
  caused by a prior containerized run leaving root-owned files), the
  diagnostic note explains the cross-ownership cause and includes the
  exact `rm -rf` (prefix with `sudo`) remediation.
- Linux containerized comparisons isolate their root-owned output in a
  dedicated `container-out/` subdirectory of the report directory instead
  of the shared retained report path. LabVIEW runs as root inside the
  container, so its generated report, `<report>_files`, and
  `container-temp` artifacts are confined to `container-out/`; the host
  copies the finished report back into the canonical `reportFilePath` as
  the invoking user, keeping the retained host-native report path
  user-owned and immune to cross-ownership collisions from prior
  container runs.

## Agent Work Scope

- Change the execution plan, runtime classification, and unit tests
  together; update troubleshooting notes when surfacing new symptoms.

## Implementation References

- `src/reporting/comparisonReportExecutionPlan.ts`
- `src/reporting/comparisonReportRuntimeExecution.ts`

## Verification References

- `tests/unit/comparisonReportExecutionPlan.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`

## Evidence Files

- `tests/unit/comparisonReportExecutionPlan.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`

## Change Guidance

- Keep the headless decision inside the plan so runtime evidence reflects
  the actual args used. Linux host-native runs are unconditionally headless
  (criterion above; no opt-out). Linux host-native comparison MUST NOT emit
  `-PortNumber`; gate `appendLabviewCliPortNumberArg` off for the
  `platform=linux + engine=labview-cli + provider=host-native` triple so
  LabVIEWCLI auto-connects to the VI Server declared in `labview.conf`.
  Passing `-PortNumber` recursive-loads the Getting Started Window on Linux
  host-native LabVIEW 2026 ([[VHS-REQ-706]]). VI Server TCP/IP must still be
  enabled (`server.tcp.enabled=True`), but a declared `server.tcp.port` is no
  longer required. Container (Docker) and Windows host-native invocations
  still append `-PortNumber` as before.

## TestID

[[TEST-623]], [[TEST-156]]
