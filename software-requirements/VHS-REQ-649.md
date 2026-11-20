# VHS-REQ-649: Container Image Version Selection Setting And Quick-Pick

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Menu Gating

## Statement

The extension shall expose a container image version setting and a
quick-pick command that lists discovered versions newest-first, marks
locally-present versions, and persists the user's choice (or clears it to the
newest-supported default) for the comparison runtime to consume.

## Acceptance Criteria

- The extension contributes a `viHistorySuite.container.imageVersion` string
  setting that is empty by default and restricted in untrusted workspaces
  because it names the image the comparison launches.
- A `labviewViHistory.pickContainerImageVersion` command lists discovered
  versions newest-first, labels each with its canonical tag, annotates whether
  each is pulled locally or available to pull, and marks the current selection.
- When local presence could not be determined because the Docker engine was
  offline (`localPresenceUnknown`, surfaced by [[VHS-REQ-648]]), non-local versions
  are annotated `Local presence unknown (Docker engine offline)` instead of
  `Available to pull`, so a genuinely-pulled image is never misreported as
  needing a pull while the daemon is down. The same annotation is used by both
  the quick-pick (`buildContainerImageVersionItems`) and the runtime settings
  panel (`presenceLabel`).
- Choosing a version persists its canonical tag to the setting at the Global
  target; a Clear option removes the setting; the command is blocked outside
  trusted workspaces.
- When discovery yields nothing (offline and nothing pulled) and no selection
  is set, the command surfaces an actionable message naming the
  `docker pull nationalinstruments/labview:<tag>` recovery rather than failing.
- The command lists versions for the *active Docker daemon container mode*
  rather than the host OS alone: at picker open it probes the daemon
  (`docker info` OSType) through an injected boundary and lists that platform's
  images, so a Windows host running Docker in Linux-container mode is offered
  Linux images. An unavailable or inconclusive probe falls back to the host
  default for image listing, and an explicit platform override skips the probe.

## Agent Work Scope

- Contribute the setting and command, register the command, and implement the
  window-free helpers (`buildContainerImageVersionItems`,
  `applyContainerImageVersionSelection`,
  `discoverAvailableContainerImageVersions`,
  `resolveConfirmedContainerPlatform`) with their unit tests; keep the
  command surface thin and the daemon probe behind an injected boundary.

## Implementation References

- `package.json`
- `src/commands/pickContainerImageVersionCommand.ts`
- `src/commands/openRuntimeReportPanelCommand.ts`
- `src/extension.ts`

## Verification References

- `tests/unit/pickContainerImageVersionCommand.test.ts`
- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- 1 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep the default resolution backward-compatible: an unset setting must
  preserve the prior pinned image for the current release.

## TestID

[[TEST-649]]
