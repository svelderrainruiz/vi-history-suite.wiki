# VHS-REQ-616: Runtime Auto-Selection And Stale Settings Repair

## Status

Active

## Parent

VHS-SYS-REQ-004

## Area

Runtime Settings

## Statement

The extension shall detect installed comparison runtimes
(LabVIEW host \u22652025 and Docker CLI) on activation through a bounded
filesystem-only probe and seed or repair the persisted
`viHistorySuite.runtimeProvider`, `viHistorySuite.labviewVersion`, and
`viHistorySuite.labviewBitness` user settings so a working comparison
selection is in place after fresh installs and upgrades without requiring a
manual command.

## Acceptance Criteria

- Activation runs `detectAvailableRuntimes` whose Windows, Linux, and macOS
  branches read only from the filesystem and PATH and never spawn child
  processes.
- When no VI History runtime keys are persisted, the extension seeds the
  user settings.json with the recommended provider, year, and bitness.
- When all three keys are persisted but the persisted combination is not
  satisfiable by the current detection, the extension repairs the values to
  the recommendation; partially populated keys are also repaired.
- When the persisted combination is satisfiable, the extension preserves
  the existing values verbatim.
- When no runtime is detected, the extension leaves persisted values
  unchanged and reports `no-runtime-detected` from the seed module.
- The recommendation precedence is: highest installed LabVIEW year wins,
  tied years prefer x64; otherwise Docker host runtime at year 2026 / x64;
  otherwise no recommendation.
- Failures during detection or seeding never block extension activation;
  they are logged with the `[vi-history-suite]` prefix.

## Agent Work Scope

- Change activation seed/repair logic, detection helpers, and their tests
  together; do not move logic into `comparisonRuntimeLocator` which remains
  the heavier validation surface.

## Implementation References

- `src/extension.ts`
- `src/tooling/runtimeAutoDetect.ts`
- `src/tooling/runtimeSettingsSeed.ts`
- `src/tooling/localRuntimeSettingsCli.ts`

## Verification References

- `tests/unit/runtimeAutoDetect.test.ts`
- `tests/unit/runtimeSettingsSeed.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/runtimeAutoDetect.test.ts`
- `tests/unit/runtimeSettingsSeed.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Keep detection filesystem-only at activation time; richer registry,
  daemon-reachability, or process probes belong to
  `comparisonRuntimeLocator` and `vihs --validate`.

## TestID

[[TEST-616]]
