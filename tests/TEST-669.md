# TEST-669: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/localViServerAcquisitionLock.test.ts tests/unit/cycleMeter.test.ts tests/unit/viPreviewExecution.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-669.

- `tests/unit/localViServerAcquisitionLock.test.ts` › localViServerLockKey (VHS-REQ-669.2) › derives a stable key from provider and port
- `tests/unit/localViServerAcquisitionLock.test.ts` › localViServerLockKey (VHS-REQ-669.2) › falls back to default when the port is missing, zero, negative, or non-integer
- `tests/unit/localViServerAcquisitionLock.test.ts` › localViServerLockKey (VHS-REQ-669.2) › gives distinct ports distinct keys so they do not serialize together
- `tests/unit/localViServerAcquisitionLock.test.ts` › createLocalViServerAcquisitionLock (VHS-REQ-669.1) › serializes same-key acquirers in FIFO order
- `tests/unit/localViServerAcquisitionLock.test.ts` › createLocalViServerAcquisitionLock (VHS-REQ-669.1) › does not block distinct keys against each other (VHS-REQ-669.2)
- `tests/unit/localViServerAcquisitionLock.test.ts` › createLocalViServerAcquisitionLock (VHS-REQ-669.1) › has an idempotent release that only frees the slot once (VHS-REQ-669.4)
- `tests/unit/localViServerAcquisitionLock.test.ts` › createLocalViServerAcquisitionLock (VHS-REQ-669.1) › reports idle state and prunes fully released keys
- `tests/unit/localViServerAcquisitionLock.test.ts` › sharedLocalViServerAcquisitionLock (VHS-REQ-669.3) › is a usable process-wide lock instance
- `tests/unit/cycleMeter.test.ts` › createCycleMeter (VHS-REQ-669.5) › measures a single cycle duration and outcome with a deterministic clock
- `tests/unit/cycleMeter.test.ts` › createCycleMeter (VHS-REQ-669.5) › reports the inter-cycle gap between back-to-back cycles
- `tests/unit/cycleMeter.test.ts` › createCycleMeter (VHS-REQ-669.5) › throws if a cycle is completed twice
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › builds a host-native plan using the resolved LabVIEWCLI executable (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › blocks host-native when the LabVIEWCLI path is missing (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › builds a docker plan for the linux-container provider (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › blocks linux-container when no image is selected (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › builds a host-PowerShell plan for the windows-container provider
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › blocks windows-container when no image is selected
- `tests/unit/viPreviewExecution.test.ts` › buildViPreviewCommandPlan › blocks windows-container when the host PowerShell executable is unresolved (VHS-REQ-659.4)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › reports rendered when the command succeeds and the output exists (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › reports failed with command-exited-nonzero on a nonzero exit (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › reports failed with preview-output-not-produced when no document is written (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › does not run the command when the plan is blocked (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › surfaces a host-native cold-launch -350000 as a genuine failure without retrying (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › classifies host-native -350000 as labview-cli-connection-failed on the single attempt (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › does not orchestrator-retry a container connectivity failure (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › does not retry a host-native non-connectivity failure (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › classifies the operation-class load failure (error 1125) as labview-preview-operation-load-failed and does not retry (VHS-REQ-659.6)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › acquires a local VI Server slot before a host-native launch and releases it after (VHS-REQ-669.3)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › keys the slot by the derived VI Server port (VHS-REQ-669.2)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › releases the local VI Server slot even when the host-native launch fails (VHS-REQ-669.4)
- `tests/unit/viPreviewExecution.test.ts` › executeViPreview › does not acquire a local VI Server slot for a container run (VHS-REQ-669.3)
