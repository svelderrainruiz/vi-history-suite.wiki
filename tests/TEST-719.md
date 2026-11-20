# TEST-719: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/branchFlowEnforce.test.ts tests/unit/collabPromote.test.ts tests/unit/agentGateway.test.ts tests/unit/prePushGateWiring.test.ts tests/unit/systemCapability.test.ts tests/unit/agentLaunchGate.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-719.

- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › parses git pre-push stdin and strips refs/heads/
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › ALLOWS a well-formed feature/<issue#> branch whose issue exists
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › BLOCKS a direct push to develop and main (rule no-direct-protected-push)
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › BLOCKS a non-flow branch name with a rename remedy (rule branch-name)
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › BLOCKS a feature branch whose issue does not exist (rule missing-issue)
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › IGNORES tag pushes (refs/tags/*) and branch deletions
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › ALLOWS fix/*, release/v*, hotfix/v*, dependabot/* (Branch Governance parity)
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › EXEMPTS the prototype branch and wip//spike//prototype/ patterns
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › Rule C SKIP-when-unverifiable (no gh) records an audit note, does not block
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › formatViolations renders a remedy block with the agent identity
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › tolerates no arguments and an empty branch name (defensive defaults)
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › honors explicit protectedBranches/allowedPatterns/exemptBranches/exemptPatterns overrides
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › branchNameFromRef passes through a falsy or non-heads ref; isDelete honors all forms
- `tests/unit/branchFlowEnforce.test.ts` › branchFlowEnforce (issue #2392) › formatViolations returns empty for an ok result and tolerates a result without notes
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › trailer build + parse round-trips; normalizeSlug + promoteBranchName
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › validatePromoteSpec: requires issue, slug, and EXACTLY one slice mode
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › validatePromoteSpec: reconcile REQUIRES provenance (trailer never empty)
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › runPromote HAPPY path: collision precheck + gate BEFORE push/openPr/arm, in order
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › runPromote BRANCH-COLLISION precheck aborts before any git mutation
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › runPromote GATE FAILURE aborts, never opens a PR, never arms
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › runPromote reconcile mode applies a file-set (with provenance) + full-suite gate
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › buildPrototypeSourceTrailer returns empty for no shas; normalizeSlug falls back to "change"
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › buildPromoteBody without a summary or trailer is just the Closes line
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › validatePromoteSpec honors an explicit base override
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › runPromote uses an explicit title and tolerates a deps without a log fn
- `tests/unit/collabPromote.test.ts` › collabPromote (issue #2392) › runPromote treats a null gate result as a failure (aborts, opens/arms nothing)
- `tests/unit/agentGateway.test.ts` › agentGateway identity (VHS-REQ-719) › resolveSubagentId precedence: env > cwd-lane > main > pid
- `tests/unit/agentGateway.test.ts` › agentGateway identity (VHS-REQ-719) › formatIdentity joins plane/lane with fallbacks
- `tests/unit/agentGateway.test.ts` › agentGateway lease-state (VHS-REQ-719) › isLeaseStale honors the TTL and guards missing fields
- `tests/unit/agentGateway.test.ts` › agentGateway lease-state (VHS-REQ-719) › describeLease renders free / held / stale
- `tests/unit/agentGateway.test.ts` › agentGateway release-decision canRelease (VHS-REQ-719) › permits force / token / owner-match; refuses otherwise
- `tests/unit/agentGateway.test.ts` › agentGateway release-decision canRelease (VHS-REQ-719) › makeLease builds a stamped record (explicit + default paths)
- `tests/unit/agentGateway.test.ts` › agentGateway lease I/O mutex (VHS-REQ-719, integration) › acquires, refuses while held, releases (token + owner-match + force), reclaims stale
- `tests/unit/agentGateway.test.ts` › agentGateway lease I/O mutex (VHS-REQ-719, integration) › rethrows a non-EEXIST mkdir failure during the atomic lock acquire (VHS-REQ-719)
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.shouldEnforce (VHS-REQ-719) › enforces in a multi-agent context, stays advisory for a solo push
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.backoffMs (VHS-REQ-719) › is exponential and capped
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.classifyAcquireOutcome (VHS-REQ-719) › acquired -> done; last attempt -> advisory-degraded; else retry
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.summarizeResources (VHS-REQ-719) › computes CPU load-per-core + util%, carries GPU + DISK (unified schema)
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.summarizeResources (VHS-REQ-719) › accepts a loadavg array and guards zero cores / absent GPU / util / disk
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.summarizeResources (VHS-REQ-719) › summarizeDisk carries write/read MB/s (unified launch-gate shape) or null-shaped when absent
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.resolveMaxAttempts (VHS-REQ-719) › takes a positive integer, else the default (guards silent loop-disable)
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.buildContentionRecord (VHS-REQ-719) › builds a timestamped, resource-correlated ledger record
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.buildContentionRecord (VHS-REQ-719) › defaults event fields safely
- `tests/unit/prePushGateWiring.test.ts` › prePushGate.buildContentionRecord (VHS-REQ-719) › preserves a valid epoch-0 timestamp (nullish, not falsy)
- `tests/unit/systemCapability.test.ts` › systemCapability.transferMBps (VHS-REQ-719) › computes MB/s (MB = 1e6) and guards a non-positive duration
- `tests/unit/systemCapability.test.ts` › systemCapability.summarizeDisk (VHS-REQ-719) › is a drop-in for the prePushGate #2435 shape (precomputed MB/s, NaN-guarded)
- `tests/unit/systemCapability.test.ts` › systemCapability.summarizeDisk (VHS-REQ-719) › computes MB/s from a raw { bytes, writeMs, readMs } micro-benchmark sample when absent
- `tests/unit/systemCapability.test.ts` › systemCapability.classifyDiskPressure (VHS-REQ-719) › flags a slow/saturated disk on write OR read, honors tunable thresholds, else false
- `tests/unit/systemCapability.test.ts` › systemCapability.sampleDiskTransfer (VHS-REQ-719, DI I/O) › times an fsync-ed write + read-back and computes MB/s over injected io
- `tests/unit/systemCapability.test.ts` › systemCapability.sampleDiskTransfer (VHS-REQ-719, DI I/O) › honors a custom byte count
- `tests/unit/systemCapability.test.ts` › systemCapability.sampleDiskTransfer (VHS-REQ-719, DI I/O) › never throws: an I/O failure yields null timings and still attempts cleanup
- `tests/unit/systemCapability.test.ts` › systemCapability.sampleCpu (VHS-REQ-719, DI I/O) › computes loadPerCore and guards zero cores / a non-array loadavg
- `tests/unit/systemCapability.test.ts` › systemCapability.sampleGpu (VHS-REQ-719, DI I/O) › parses utilization, nulls a non-numeric reading, and treats a probe failure as absent
- `tests/unit/systemCapability.test.ts` › systemCapability.sampleSystemCapability (VHS-REQ-719, DI I/O) › composes one unified { cpu, gpu, disk } snapshot
- `tests/unit/systemCapability.test.ts` › systemCapability module surface (VHS-REQ-719) › exports constants and the real-binding conveniences
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.launchResource (VHS-REQ-719) › sanitizes + prefixes a group, defaulting when empty
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.shouldSerializeLaunch (VHS-REQ-719) › serializes in a multi-agent context, stays advisory for a solo spawn
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.backoffMs (VHS-REQ-719) › is exponential and capped
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.classifyLaunchOutcome (VHS-REQ-719) › acquired -> done; last attempt -> advisory-degraded; else retry
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.phaseAt (VHS-REQ-719) › resolves the latest marker at or before ts, else unknown
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.bucketContentionByPhase (VHS-REQ-719) › buckets contention by phase, attributing GPU / CPU / DISK pressure and excluding non-contention
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.bucketContentionByPhase (VHS-REQ-719) › honors a tunable slow-write floor (per-machine disk threshold)
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.buildLaunchRecord (VHS-REQ-719) › builds the unified cpu+gpu+DISK record and preserves an epoch-0 ts (?? not ||)
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.buildLaunchRecord (VHS-REQ-719) › null-shapes an absent capability
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchAcquire (VHS-REQ-719, DI orchestration) › skips (advisory) in a solo context without touching the lease
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchAcquire (VHS-REQ-719, DI orchestration) › acquires on the first attempt and returns the token
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchAcquire (VHS-REQ-719, DI orchestration) › bounded-retries then DEGRADES TO ADVISORY on sustained contention, recording cpu+gpu+DISK
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchAcquire (VHS-REQ-719, DI orchestration) › acquires on a later attempt after transient contention
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchRelease (VHS-REQ-719, DI orchestration) › releases by token
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchRelease (VHS-REQ-719, DI orchestration) › does not release without a token
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate.runLaunchRelease (VHS-REQ-719, DI orchestration) › never throws: a failing releaseLease degrades to not-released
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate module surface (VHS-REQ-719) › exports constants and the real-binding convenience
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate defensive/fallback branches (VHS-REQ-719) › a bare runLaunchAcquire() defaults to a solo skip (deps/opts/env/worktree defaults)
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate defensive/fallback branches (VHS-REQ-719) › tolerates a minimal deps bag: missing log/now/sampleCapability/appendLedger/sleep and an undefined lease result
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate defensive/fallback branches (VHS-REQ-719) › a bare runLaunchRelease() is a no-op
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate defensive/fallback branches (VHS-REQ-719) › buildLaunchRecord carries explicit fields when provided
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate defensive/fallback branches (VHS-REQ-719) › phaseAt falls back marker.phase -> marker.name -> unknown
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate defensive/fallback branches (VHS-REQ-719) › bucketContentionByPhase tolerates undefined records, skips malformed/non-contention, and honors busy thresholds
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate review-sweep fixes (VHS-REQ-719, issue #2453) › shouldSerializeLaunch honors the VIHS_LAUNCH_SERIALIZE force for a shared worktree
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate review-sweep fixes (VHS-REQ-719, issue #2453) › bucketContentionByPhase falls back to defaults for NaN thresholds (no silent disable)
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate review-sweep fixes (VHS-REQ-719, issue #2453) › bucketContentionByPhase excludes non-launch (pre-push-validation) records from the shared ledger
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate review-sweep fixes (VHS-REQ-719, issue #2453) › runLaunchAcquire is best-effort: a throwing or missing acquireLease degrades to advisory (never hard-blocks)
- `tests/unit/agentLaunchGate.test.ts` › agentLaunchGate review-sweep fixes (VHS-REQ-719, issue #2453) › runLaunchAcquire samples capability at most ONCE across retries (bounded disk benchmark)
