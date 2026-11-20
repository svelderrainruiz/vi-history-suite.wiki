# TEST-687: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runtimeSettingsLiveSessionProbe.test.ts tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-687.

- `tests/unit/runtimeSettingsLiveSessionProbe.test.ts` › runtimeSettingsLiveSessionProbe (VHS-REQ-687.1) › marks drift when persisted and live provider facts diverge
- `tests/unit/runtimeSettingsLiveSessionProbe.test.ts` › runtimeSettingsLiveSessionProbe (VHS-REQ-687.1) › keeps drift false when persisted and live facts match after normalization
- `tests/unit/runtimeSettingsLiveSessionProbe.test.ts` › runtimeSettingsLiveSessionProbe (VHS-REQ-687.1) › returns undefined mutation-target receipts when the persisted provider is neither host nor docker
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › persists run-scoped and latest JSON/Markdown probe packets
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › retains bidirectional provider coverage and explicit alignment receipts across retained runs
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › classifies an all-unknown run as insufficient evidence with none receipts
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › counts false boolean receipts and a host mutation target as their own branches
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › derives a prior run live-uptake observation from persisted driftDetected when re-reading history
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › treats an unrecognized mutation-provider-target string as unknown
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › re-reads a diverse retained-run history through an injected fs, covering every observation, target, and receipt branch (VHS-REQ-687.2)
- `tests/unit/runtimeSettingsLiveSessionProbePacket.test.ts` › runtimeSettingsLiveSessionProbePacket (VHS-REQ-687.2) › renders <none> receipts, drift = yes, and safe-restore = no with the default clock
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › derives a toggled mutation bundle from persisted facts
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › restores the original settings file after a successful probe mutation
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › restores missing-file baseline by deleting files created during probe mutation
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › rethrows probe operation errors after restoring baseline content
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › toggles host<->docker and rejects invalid persisted facts
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › captureRuntimeSettingsFileSnapshot reports missing files and rethrows other errors
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › verifyRuntimeSettingsFileSnapshot compares existence and content
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › restoreRuntimeSettingsFileSnapshot recreates parent directories for existed snapshots
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › reports a restore-verification failure when the restored file does not match
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore (VHS-REQ-687.3) › combines the probe failure and restore failure messages when both fail
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore snapshot restore edge cases (VHS-REQ-687.3) › restores an existed snapshot that carries no captured text as an empty file
- `tests/unit/runtimeSettingsLiveSessionSafeRestore.test.ts` › runtimeSettingsLiveSessionSafeRestore snapshot restore edge cases (VHS-REQ-687.3) › verifies an existed snapshot with absent text against an empty on-disk file
