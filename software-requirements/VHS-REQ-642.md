# VHS-REQ-642: Docker Daemon Not Running Comparison Toast

## Status

Active

## Parent

VHS-SYS-REQ-007

## Area

Comparison Reports

## Statement

When a comparison is blocked because the Docker daemon is not
reachable (the daemon is explicitly unreachable and the Docker CLI is not
confirmed absent), the extension shall suppress the full diagnostics report
webview and instead show a concise, actionable notification offering Retry and
Show diagnostics, so users can start the platform's Docker surface and rerun
without parsing the diagnostics packet.

## Acceptance Criteria

- `isDockerDaemonNotRunningBlock(facts)` returns true only when
  `reportStatus === 'blocked-runtime'`, `blockedReason` is one of
  `docker-provider-unavailable`, `docker-only-provider-unavailable`, or
  `auto-docker-installed-provider-unavailable`, `dockerDaemonReachable ===
  false`, and `dockerCliAvailable !== false` (i.e. the CLI is not confirmed
  absent — `true` or `undefined`). The `!== false` CLI check mirrors the
  doctor next-action partition in `deriveContainerRecoveryAction`
  (`dockerCliAvailable === false` steers to "install Docker"; any other state
  with an unreachable daemon steers to "start Docker Desktop"), so the concise
  toast fires in exactly the cases the diagnostics classify as daemon-down,
  including the real-world `dockerCliAvailable === undefined` shape. The daemon
  side stays strict: a `dockerDaemonReachable === undefined` (unknown daemon
  state) returns false. Docker-not-installed (`dockerCliAvailable === false`),
  a reachable daemon, image-acquisition failures, bitness or VI-Server blocks,
  and preflight blocks all return false.
- `ComparisonReportActionResult` carries `dockerCliAvailable`,
  `dockerDaemonReachable`, and the selected runtime `platform` (sourced from
  the runtime selection with the `windowsContainer*` fallback for the Docker
  facts) and, on a daemon-down block, the outcome
  `blocked-docker-daemon-not-running`.
- On that outcome the comparison-report action does not create the report
  webview panel; the blocked packet is still persisted (and archived for
  committed pairs) so the full diagnostics remain reachable on demand. The
  webview is suppressed unless archiving genuinely FAILED
  (`archiveFailureReason === 'retained-archive-write-failed'`); on a real
  archive write failure the action falls through to open the webview directly
  so the user is never left without a diagnostics surface. A working-tree
  comparison that is not archived because a blocked/daemon-down run produced no
  content-addressed snapshot identity ([[VHS-REQ-641]],
  `archiveFailureReason === 'retained-archive-unavailable'`,
  `retainedArchiveAvailable === false`) is still suppressed — the guard keys on
  the genuine write-failure reason, not on `retainedArchiveAvailable`, so a
  daemon-down working-tree compare no longer leaks an auto-opened report tab.
- The comparison-report command shows a single warning notification whose copy
  is built by `buildDockerDaemonNotRunningMessage(platform)` and names the
  platform-appropriate recovery surface (Docker Desktop on `win32`, the Docker
  daemon otherwise), with a `Retry` action that re-runs the same comparison
  for the same revision pair and a `Show diagnostics` action that opens the
  retained comparison packet. The verbose
  `buildComparisonRuntimeWarningMessage` notification is not shown for this
  outcome.
- All other blocked and failed reasons retain their existing webview and
  diagnostics surfaces unchanged.

## Agent Work Scope

- Add the pure `isDockerDaemonNotRunningBlock` predicate and
  `buildDockerDaemonNotRunningMessage` copy builder, and surface the Docker
  facts plus the selected `platform` and the new outcome on the action result
  in `comparisonReportAction.ts`; gate the panel open on the predicate and on
  archive success. Branch the toast in `openViHistoryCommand.ts` ahead of the
  existing warning and information notification paths. Keep the decision and
  copy window-free and unit-tested.

## Implementation References

- `src/reporting/comparisonReportAction.ts`
- `src/commands/openViHistoryCommand.ts`
- `src/ui/historyPanelTracker.ts`

## Verification References

- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`

## Change Guidance

- Scope strictly to the daemon-down case; never suppress diagnostics for
  image-acquisition, connection (`-350000`), bitness, or VI-Server failures.
  Detection of the Docker facts stays in the locator ([[VHS-REQ-155]]); this
  requirement owns only the suppression gate and toast copy.

## TestID

[[TEST-642]]
