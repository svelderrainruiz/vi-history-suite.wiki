# VHS-REQ-707: Mirror-Mode Dual Real-Runtime LabVIEW Validation

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

Real-runtime LabVIEW validation shall be provided by two
independent channels that produce the same comparison/preview truth and are
reconciled by a subsequent deterministic step: a local Vagrant channel
(VirtualBox, LabVIEW Community 2026 x86) that is also the sole VI-authoring
surface, and a hosted-CI Docker channel (the NI LabVIEW Windows container,
x64) that is run-only. This requirement is the governance foundation recorded
in [[ADR-0028]]; it amends the lightweight hosted-CI posture of [[ADR-0012]] to admit
one heavy mirror lane whose result reaches the required merge gate only
through a committed or published ledger, so the required gate itself stays
deterministic and queue-safe. Producers, the shared comparison-report digest,
the ledger mirror tracks, and the reconciler gate are delivered by later child
work; Phase 0 establishes the contract only.

## Acceptance Criteria

The full text is in [[VHS-REQ-707-Acceptance-Criteria-Part-1]], [[VHS-REQ-707-Acceptance-Criteria-Part-2]]: this page would exceed the wiki page budget of 16384 bytes.

## Agent Work Scope

- Change the ADR, this requirement, and the governance contract test together;
  keep the required gate deterministic and never make a live image pull the
  blocking check. VI binaries are authored only by the human maintainer on the
  Vagrant box and are never created or mutated by automation.

## Implementation References

- `docs/architecture/adr/ADR-0028-mirror-mode-dual-real-runtime-validation.md`
- `src/reporting/mirror/mirrorParityDigest.ts`
- `src/reporting/mirror/mirrorCapabilityFingerprint.ts`
- `src/reporting/mirror/mirrorParityReconciler.ts`
- `scripts/recordMirrorBenchmark.js`
- `scripts/reconcileMirrorParity.js`
- `src/reporting/mirror/perfmonSampleSeries.ts`
- `scripts/renderFirstRunPerfmon.js`
- `src/reporting/mirror/perfmonTdmsModel.ts`
- `src/reporting/mirror/perfmonCapturePlan.ts`
- `src/reporting/mirror/firstRunPerfmonPipeline.ts`
- `src/reporting/mirror/perfmonCaptureScript.ts`
- `src/reporting/mirror/perfmonMprrSync.ts`
- `src/reporting/mirror/deterministicRollingBlockRing.ts`
- `src/reporting/mirror/perfmonSessionPattern.ts`
- `src/reporting/mirror/frameTimingAlignment.ts`
- `src/reporting/mirror/perStateRunAnalytics.ts`
- `src/reporting/mirror/crossRuntimePerfDiff.ts`
- `src/reporting/mirror/labviewLaunchTiming.ts`

## Verification References

- `tests/unit/mirrorModeGovernance.test.ts`
- `tests/unit/mirrorParityDigest.test.ts`
- `tests/unit/mirrorCapabilityFingerprint.test.ts`
- `tests/unit/mirrorLeftProducer.test.ts`
- `tests/unit/mirrorParityReconciler.test.ts`
- `tests/unit/reconcileMirrorParityScript.test.ts`
- `tests/unit/recordMirrorBenchmarkScript.test.ts`
- `tests/unit/perfmonSampleSeries.test.ts`
- `tests/unit/renderFirstRunPerfmonScript.test.ts`
- `tests/unit/perfmonTdmsModel.test.ts`
- `tests/unit/perfmonCapturePlan.test.ts`
- `tests/unit/firstRunPerfmonPipeline.test.ts`
- `tests/unit/perfmonCaptureScript.test.ts`
- `tests/unit/perfmonMprrSync.test.ts`
- `tests/unit/deterministicRollingBlockRing.test.ts`
- `tests/unit/perfmonSessionPattern.test.ts`
- `tests/unit/frameTimingAlignment.test.ts`
- `tests/unit/perStateRunAnalytics.test.ts`
- `tests/unit/crossRuntimePerfDiff.test.ts`
- `tests/unit/labviewLaunchTiming.test.ts`
- `tests/unit/mprrSharedContract.test.ts`

## Evidence Files

- `tests/unit/mirrorModeGovernance.test.ts`
- `tests/unit/mirrorCapabilityFingerprint.test.ts`
- `tests/unit/mirrorLeftProducer.test.ts`
- `tests/unit/renderFirstRunPerfmonScript.test.ts`
- `tests/unit/perfmonTdmsModel.test.ts`
- `tests/unit/firstRunPerfmonPipeline.test.ts`
- `tests/unit/perfmonCaptureScript.test.ts`
- `tests/unit/perfmonMprrSync.test.ts`
- `tests/unit/perStateRunAnalytics.test.ts`
- `tests/unit/crossRuntimePerfDiff.test.ts`
- `tests/unit/mprrSharedContract.test.ts`
- 10 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- This is a governance-foundation requirement: keep the documented invariants
  (human/Vagrant-only authorship, run-only container, Vagrant→`merge_group`
  sequencing, deterministic queue-safe gate) aligned across [[ADR-0028]], this
  block, and the contract test. Later phases add producers, the digest helper,
  ledger tracks, and the reconciler as child work.

## TestID

[[TEST-707]]
