# VHS-REQ-650: Selected Container Version Drives Both Providers With Fail-Closed Resolution

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Runtime Discovery

## Statement

The comparison runtime locator shall consume the selected container
image version for both the Windows-container and Linux-container providers and
fail closed when a selected version cannot be launched rather than silently
substituting a different version.

## Acceptance Criteria

- When `viHistorySuite.container.imageVersion` is set to a valid version for
  the active container platform, the locator resolves it to the concrete
  `nationalinstruments/labview:<tag>` reference and uses it for both the
  Windows-container and Linux-container providers; an explicit full-string
  `windowsContainerImage`/`linuxContainerImage` override still takes precedence.
- With the setting unset, the locator resolves the prior platform default
  reference, preserving current behavior, and existing locator tests pass
  unchanged.
- When a container image version is explicitly selected, a docker request for a
  host LabVIEW year other than the legacy default no longer resolves to
  `docker-provider-labview-version-not-implemented`; the selected image governs
  instead.
- A selected version that cannot be acquired fails closed through the existing
  classified container-image acquisition path; an unparseable or wrong-platform
  setting value is rejected at the picker boundary before it is persisted.
- When a selected version's platform conflicts with the active Docker container
  host mode (for example a `-linux` token while the engine runs Windows
  containers), the locator fails closed with the classified
  `container-image-platform-mismatch` blocked reason — reporting the selected
  image and naming both the active host mode and the two fixes (switch the
  Docker engine, or pick/clear the version) — instead of silently substituting
  the platform default. A full per-platform image override governs the active
  platform and suppresses the conflict.
- The compare path makes the mismatch one-click recoverable rather than
  text-only: when a comparison is blocked with
  `container-image-platform-mismatch`, a concise warning toast frames the
  constraint — naming the selected image's container platform and the active
  Docker engine mode and steering to the two fixes (switch Docker's container
  mode, or pick a matching image version) without provider/rejected-provider
  internals or the misleading host-native clause — and offers a
  `Pick Image Version` action that opens
  `labviewViHistory.pickContainerImageVersion`. The blocked-evidence report is
  not auto-opened for this reason (the packet is still persisted and explicit
  `Export Comparison Report` still works), mirroring the concise Docker block
  toasts ([[VHS-REQ-642]]/643) and the host-conflict toasts ([[VHS-REQ-621]]/653,
  #532). The image-version picker surfaces a
  stale cross-platform persisted selection as a leading warning Clear row that
  names the stale tag and the active Docker platform instead of hiding it. The
  stale-selection flag fires only when the active platform is confirmed (an
  explicit override or a successful daemon probe); when the daemon mode is
  unknown (Docker stopped or the probe times out) no stale warning is shown, so
  a valid selection is never flagged against a host-OS guess.
- The mismatch remediation is delivered through the concise warning toast and
  the `labviewViHistory.pickContainerImageVersion` command (palette and toast
  action); the minimized History panel does not render an in-panel
  Pick Image Version call-to-action or a compare-preflight section. After the
  picker completes, a subsequent Compare re-resolves the runtime, so a selection
  that clears the mismatch is honored without an in-panel preflight re-render.

## Agent Work Scope

- Thread `containerImageVersion` from settings into the locator's per-provider
  image resolution and bypass the legacy year pin when a version is selected;
  keep resolution pure and unit-tested. Do not change host-native selection.
- Keep the remediation surfaces thin and pattern-consistent: the toast action
  reuses the existing blocked-runtime warning path, and the picker's stale-row
  detection stays in the pure `buildContainerImageVersionItems` helper.

## Implementation References

- `src/reporting/comparisonRuntimeLocator.ts`
- `src/reporting/comparisonRuntimeDoctor.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/commands/openViHistoryCommand.ts`
- `src/commands/pickContainerImageVersionCommand.ts`

## Verification References

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/pickContainerImageVersionCommand.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/pickContainerImageVersionCommand.test.ts`

## Change Guidance

- Preserve the fail-closed runtime contract (VHS-SYS-REQ-007): a
  requested-but-missing runtime is always a classified block, never a silent
  substitution that would make report evidence ambiguous about which LabVIEW
  produced it.

## TestID

[[TEST-650]]
