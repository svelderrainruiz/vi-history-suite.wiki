# VHS-REQ-651: Chain Container Image Version Pick After Docker Provider Selection

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Menu Gating

## Statement

The Runtime & Report Settings panel shall co-locate the LabVIEW
container image version selector with the runtime provider selection, so a user
who selects the container-based provider is offered the matching image version
([[VHS-REQ-649]]) inline in the same panel instead of through a chained quick-pick,
the Command Palette, or the raw setting.

## Acceptance Criteria

- The panel renders a container image section only when Docker is the
  comparison runtime — the persisted `viHistorySuite.runtimeProvider` is
  `docker`, or it is unset and the active auto-detected provider is Docker —
  showing the current `viHistorySuite.container.imageVersion` selection (or the
  newest supported default when unset). The Docker provider option is labeled
  `Docker` with no LabVIEW version or bitness ([[VHS-REQ-657]]).
- Selecting a discovered version persists it, and the Clear/default choice
  removes the setting, through `applyContainerImageVersionSelection` writing to
  `ConfigurationTarget.Global`.
- Version discovery reuses the published and local image catalog behind injected
  fetch and list boundaries and degrades to the current selection without
  throwing when discovery is unavailable.
- A `host` selection (including an auto-detected host runtime) and the Clear
  option present no container section (host comparisons use no container image).
- The standalone `labviewViHistory.pickContainerImageVersion` command remains
  registered for the compare-preflight remediation CTAs but is removed from the
  Command Palette.

## Agent Work Scope

- Render and persist the container image selection inside the Runtime & Report
  Settings panel reusing the discovery and apply helpers; keep the standalone
  image picker for the in-app remediation CTAs. Do not change the image picker's
  discovery model or the locator.

## Implementation References

- `src/commands/openRuntimeReportPanelCommand.ts`
- `src/ui/runtimeReportPanel.ts`
- `src/commands/pickContainerImageVersionCommand.ts`
- `src/extension.ts`
- `package.json`

## Verification References

- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Keep the container image selection co-located with the docker provider choice
  and discovery best-effort and bounded; never let an unavailable discovery or a
  cancelled selection throw out of the panel or clobber the persisted selection.

## TestID

[[TEST-651]]
