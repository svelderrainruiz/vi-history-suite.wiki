# VHS-REQ-657: Version-Aware LabVIEW Container Execution

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Runtime Discovery

## Statement

Container runtime behavior shall derive the in-container LabVIEW
executable and headless-engagement mechanism from the selected container
image's LabVIEW release year while treating the Docker runtime provider as
LabVIEW-version-agnostic in settings and labels because the selected container
image already determines the LabVIEW version.

## Acceptance Criteria

- For a Linux container image of LabVIEW 2026 Q1 or later, the LabVIEWCLI
  `CreateComparisonReport` invocation targets
  `/usr/local/natinst/LabVIEW-<year>-64/labviewprofull` and engages headless
  mode with the `-Headless` flag.
- For a Linux container image of LabVIEW 2025 Q3 or earlier, the invocation
  targets `/usr/local/natinst/LabVIEW-<year>-64/labview`, engages CI/CD headless
  behavior by exporting `EnableCICDFeaturesForLabVIEW=TRUE` inside the container
  script, and does not pass `-Headless` (which is not valid for those images per
  NI's ni/labview-for-containers guidance).
- An unparseable or absent image reference falls back to the prior LabVIEW 2026
  `labviewprofull` + `-Headless` behavior so existing selections are unaffected.
- The container comparison runs a single attempt (single-cycle timed loop): the
  resolved headless mechanism (`-Headless` for 2026 Q1+, the
  `EnableCICDFeaturesForLabVIEW=TRUE` env toggle for 2025 Q3 and earlier) is
  applied as selected, with no orchestrator-level headless-session-reset retry.
- The comparison runtime locator no longer rejects a non-2026 Docker request
  with `docker-provider-labview-version-not-implemented`; the resolved image
  governs the version and the supported-floor check
  (`labview-version-unsupported-for-comparison-report`) still rejects versions
  below the minimum.
- The runtime doctor "Requested runtime" line reports the image-derived LabVIEW
  release year for a container provider instead of a persisted or stale year.
- The Docker runtime-provider option is labeled `Docker` (no LabVIEW version or
  bitness); selecting it persists `viHistorySuite.runtimeProvider=docker` and
  clears `viHistorySuite.labviewVersion`/`labviewBitness`. A persisted Docker
  selection is satisfiable, complete (preserved across activation rather than
  repaired), and labeled from the selected container image with the provider key
  alone.
- On Windows the installed-compare version+bitness preflight gate
  (`labview-runtime-selection-required`/`labview-version-required`/
  `labview-bitness-required`) applies only to the host-native lane; a Docker
  request (`requestedProvider=docker`, derived `docker-only` execution) is not
  blocked by that gate even when `requireVersionAndBitness` is set and
  `viHistorySuite.labviewVersion`/`labviewBitness` are unset, so the locator
  proceeds to probe the container provider and the selected image governs the
  LabVIEW version.
- In the Runtime & Report Settings panel the Docker provider option label is
  `Docker` (no version/bitness text), and the LabVIEW container image section is
  shown only when Docker is the comparison runtime (persisted
  `runtimeProvider=docker`, or unset with an auto-detected Docker active
  provider) and hidden for a host selection, coordinating with [[VHS-REQ-651]].

## Agent Work Scope

- Add the pure image→profile resolver and thread it through the Linux-container
  command, script, and LVCompare builders; gate the headless recovery; remove
  the legacy 2026 Docker year pin; derive the doctor's requested year from the
  image; make the Docker provider option, satisfiability, seed completeness,
  status-bar/panel label, and panel selection LabVIEW-agnostic; update the unit
  tests. Do not change Windows-container execution (it remains LabVIEW 2026
  pinned), host-provider behavior, image discovery/selection ([[VHS-REQ-646]]–650),
  or the `vihs` terminal CLI's docker prompt.

## Implementation References

- `src/tooling/containerImageCatalog.ts`
- `src/reporting/comparisonReportRuntimeExecution.ts`
- `src/reporting/comparisonRuntimeLocator.ts`
- `src/reporting/comparisonRuntimeDoctor.ts`
- `src/commands/pickRuntimeProviderCommand.ts`
- `src/tooling/runtimeSettingsSeed.ts`
- `src/ui/runtimeAvailabilityNotice.ts`
- `src/commands/openRuntimeReportPanelCommand.ts`
- `src/ui/runtimeReportPanel.ts`

## Verification References

- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/runtimeSettingsSeed.test.ts`
- `tests/unit/runtimeAvailabilityNotice.test.ts`
- `tests/unit/pickRuntimeProviderCommand.test.ts`
- `tests/unit/openRuntimeReportPanelCommand.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/runtimeSettingsSeed.test.ts`
- `tests/unit/pickRuntimeProviderCommand.test.ts`
- 5 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep the headless mechanism tied to the image year (`-Headless` for 2026 Q1+,
  `EnableCICDFeaturesForLabVIEW=TRUE` for 2025 Q3 and earlier) per NI's
  ni/labview-for-containers guidance, and keep the unparseable-image fallback on
  the LabVIEW 2026 profile. Preserve the Docker provider's LabVIEW-agnostic
  settings shape (the provider key alone is complete and satisfiable) so a
  Docker pick is never clobbered by activation seed/repair. Windows-container
  execution stays LabVIEW 2026 pinned; widen it only under a new requirement.

## TestID

[[TEST-657]]
