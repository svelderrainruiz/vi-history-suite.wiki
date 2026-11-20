# VHS-REQ-617: Missing-Runtime User Notification And Status Surface

## Status

Active

## Parent

VHS-SYS-REQ-004

## Area

Runtime Settings

## Statement

The extension shall surface comparison runtime availability in
the VS Code status bar and raise a one-time first-run notification when no
comparison runtime is detected, with a focus-event re-detect that is throttled
so users learn promptly when they install LabVIEW or Docker without paying
repeated detection costs.

## Acceptance Criteria

- A status bar item titled `VI History runtime` is shown after activation
  and reflects the latest detection outcome. When a runtime is available,
  the label includes the provider-specific suffix (e.g.,
  `VI History runtime: LabVIEW 2026 x64`, `VI History runtime: Docker`);
  when no runtime is detected, the label reads
  `VI History runtime: missing`.
- When detection reports no runtime, the extension shows a single
  information notification per user globalState flag
  `vihs.firstRunNoRuntimeNoticeShown` so the message is not repeated on
  subsequent activations until the user clears it.
- The watcher re-detects on `vscode.window.onDidChangeWindowState` focus
  transitions and ignores re-detect requests received within
  `RUNTIME_RE_DETECT_THROTTLE_MS` of the last run.
- The watcher is registered as an extension subscription so its status bar
  item and listener are disposed when the extension deactivates.
- Detection failures inside the watcher are logged but never throw out of
  activation.
- The extension contributes three palette commands under category `VI
  History`: `Detect Runtime Now`
  (`labviewViHistory.detectRuntimeNow`), `Reset First-Run Runtime Notice`
  (`labviewViHistory.resetFirstRunNotice`), and `Show Runtime Summary`
  (`labviewViHistory.showRuntimeSummary`). Each command refuses to run in
  untrusted workspaces with a warning message.
- `Detect Runtime Now` bypasses the focus-event throttle by forcing a
  fresh detection pass and updating the status bar.
- `Reset First-Run Runtime Notice` requires explicit modal confirmation
  before clearing the `vihs.firstRunNoRuntimeNoticeShown` globalState
  flag.
- `Show Runtime Summary` writes a structured multi-line report (platform,
  host installations, docker availability, recommendation, persisted
  settings) to the `VI History: Runtime` output channel and offers a
  `Copy` action to place the report on the clipboard.

## Agent Work Scope

- Change runtime availability UX surfaces, their pure decision helpers,
  and their tests together; modal copy and external install URLs are
  centralized in `runtimeAvailabilityNotice.ts`. The three runtime
  convenience commands live in `src/commands/runtimeCommands.ts` and
  inject `detect`/`isTrusted` boundaries for deterministic tests.

## Implementation References

- `src/extension.ts`
- `src/ui/runtimeAvailabilityNotice.ts`
- `src/commands/runtimeCommands.ts`

## Verification References

- `tests/unit/runtimeAvailabilityNotice.test.ts`
- `tests/unit/runtimeCommands.test.ts`
- `tests/unit/runtimeAvailabilityWatcher.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/runtimeAvailabilityNotice.test.ts`
- `tests/unit/runtimeCommands.test.ts`
- `tests/unit/runtimeAvailabilityWatcher.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Keep first-run gating, throttling, and copy in this requirement; runtime
  detection itself stays under [[VHS-REQ-616]].

## TestID

[[TEST-617]]
