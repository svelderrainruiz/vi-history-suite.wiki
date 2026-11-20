# VHS-REQ-612: Installed Runtime Settings CLI Preparation

## Status

Active

## Parent

VHS-SYS-REQ-004

## Area

Runtime Settings

## Statement

The extension shall keep installed runtime settings CLI preparation
available through `labviewViHistory.prepareLocalRuntimeSettingsCli` while
auto-materializing the local `vihs` launcher on every activation and surfacing
preparation failures, including stale-launcher recovery, as actionable outcomes
so users do not need to rerun the prepare command after install or upgrade.

## Acceptance Criteria

- The extension manifest contributes
  `labviewViHistory.prepareLocalRuntimeSettingsCli` and activates on
  `onStartupFinished` plus that command.
- Activation calls `admitLocalRuntimeSettingsCliToTerminalPath` idempotently
  so the bare `vihs` terminal entrypoint always points at the currently
  installed extension build.
- Command registration routes manual preparation through the same admission
  helper, returns `prepared-local-runtime-settings-cli` with
  launcher/settings-target contract fields, and surfaces an actionable
  success message.
- When extension global storage is unavailable, the command reports
  `missing-global-storage-uri` and a user-facing warning that preparation
  could not proceed.
- Preparation remains admitted in untrusted workspaces as a low-risk local
  materialization path while compare execution remains blocked there.
- The generated `vihs` JavaScript launcher self-heals when its stamped
  module path is missing by scanning the per-user VS Code extension roots
  for any installed `svelderrainruiz.vi-history-suite-*` build.

## Agent Work Scope

- Change command exposure evidence, requirement mapping, and verification
  references together without changing runtime provider selection behavior.

## Implementation References

- `package.json`
- `src/extension.ts`
- `src/tooling/localRuntimeSettingsCli.ts`

## Verification References

- `tests/unit/localRuntimeSettingsCli.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/integration/suite/extensionHost.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/localRuntimeSettingsCli.test.ts`
- `tests/unit/extensionActivationLazySideEffects.test.ts`

## Change Guidance

- Keep this requirement focused on installed CLI preparation, activation
  auto-materialization, and launcher self-healing; do not change runtime
  selection semantics here. Selection seed-or-repair and missing-runtime UX
  are owned by [[VHS-REQ-616]] and [[VHS-REQ-617]] respectively.

## TestID

[[TEST-612]]
