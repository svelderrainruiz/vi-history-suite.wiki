# TEST-670: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/releaseStateScript.test.ts tests/unit/releaseReadinessScript.test.ts tests/unit/marketplaceReleaseWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-670.

- `tests/unit/releaseStateScript.test.ts` › deriveStages (VHS-REQ-670) › marks every stage reached for a fully-published, backsynced release (VHS-REQ-670.1)
- `tests/unit/releaseStateScript.test.ts` › deriveStages (VHS-REQ-670) › leaves published null when the marketplace version cannot be queried (VHS-REQ-670.1)
- `tests/unit/releaseStateScript.test.ts` › deriveStages (VHS-REQ-670) › tagged is false when the tag tree version does not match the target
- `tests/unit/releaseStateScript.test.ts` › deriveStages (VHS-REQ-670) › tagged is null (unverified) when tag existence cannot be determined
- `tests/unit/releaseStateScript.test.ts` › deriveStages (VHS-REQ-670) › develop-ready is false without an [Unreleased] CHANGELOG section
- `tests/unit/releaseStateScript.test.ts` › stageGaps (VHS-REQ-670) › flags a definitively unreached stage sitting before the furthest reached one (VHS-REQ-670.2)
- `tests/unit/releaseStateScript.test.ts` › stageGaps (VHS-REQ-670) › does not treat an unverified (null) later stage as a gap (VHS-REQ-670.2)
- `tests/unit/releaseStateScript.test.ts` › deriveReleaseAuthority gated single-principal posture (VHS-REQ-670) › complete when the manual-approval gate is enforced and a publish token is present (VHS-REQ-670.3)
- `tests/unit/releaseStateScript.test.ts` › deriveReleaseAuthority gated single-principal posture (VHS-REQ-670) › incomplete when the approval gate is enforced but no publish token
- `tests/unit/releaseStateScript.test.ts` › deriveReleaseAuthority gated single-principal posture (VHS-REQ-670) › degrades to null (unverified) when the approval gate cannot be read (VHS-REQ-670.3)
- `tests/unit/releaseStateScript.test.ts` › buildReleaseState rollup (VHS-REQ-670) › is ready when authority is complete and there are no stage gaps
- `tests/unit/releaseStateScript.test.ts` › buildReleaseState rollup (VHS-REQ-670) › is attention when authority is definitively incomplete
- `tests/unit/releaseStateScript.test.ts` › buildReleaseState rollup (VHS-REQ-670) › is attention when a stage gap exists even with complete authority
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState + CLI (VHS-REQ-670) › collects a ready packet from injected signals (VHS-REQ-670.4)
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState + CLI (VHS-REQ-670) › --strict exits nonzero when the packet status is attention (VHS-REQ-670.2)
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState + CLI (VHS-REQ-670) › --strict exits zero for a ready packet
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState + CLI (VHS-REQ-670) › --schema emits valid JSON Schema without running aggregation (VHS-REQ-670.5)
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState default boundary readers (VHS-REQ-670.4, VHS-REQ-670.6) › derives a fully-reached ready packet from injected low-level git/gh/vsce readers
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState default boundary readers (VHS-REQ-670.4, VHS-REQ-670.6) › marks the tag stages not reached when git rev-parse for the tag throws
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState default boundary readers (VHS-REQ-670.4, VHS-REQ-670.6) › marks on-main not reached when the tag is not an ancestor of main
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState default boundary readers (VHS-REQ-670.4, VHS-REQ-670.6) › degrades authority and published to unverified when repo slug and extension id are absent
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState default boundary readers (VHS-REQ-670.4, VHS-REQ-670.6) › captures dispatcher actions-write when a reader is injected
- `tests/unit/releaseStateScript.test.ts` › collectReleaseState default boundary readers (VHS-REQ-670.4, VHS-REQ-670.6) › degrades a signal getter that returns undefined to null (unverified) via safe()
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › renders a text summary with provenance and stage gaps
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › names incomplete and unverified authority in the text summary
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › renders markdown without a provenance section
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › renders markdown with a provenance section
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › renders unverified stages (reachedLabel null) via the default process.stdout stream
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › renders a <none> furthest stage and no gaps for an all-unreached state
- `tests/unit/releaseStateScript.test.ts` › release-state rendering (VHS-REQ-670.5) › returns 1 and writes to stderr when the arguments cannot be parsed
- `tests/unit/releaseStateScript.test.ts` › release-state low-level default readers, called directly (VHS-REQ-670.4, VHS-REQ-670.6) › getPackageVersion reads a real package.json with the default fs reader, else 0.0.0
- `tests/unit/releaseStateScript.test.ts` › release-state low-level default readers, called directly (VHS-REQ-670.4, VHS-REQ-670.6) › defaultQueryEnvironmentReviewerConfigured reflects the required-reviewers protection rule
- `tests/unit/releaseStateScript.test.ts` › release-state low-level default readers, called directly (VHS-REQ-670.4, VHS-REQ-670.6) › defaultQueryMarketplaceVersion resolves the latest published version or null
- `tests/unit/releaseReadinessScript.test.ts`
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › runs only from a manual maintainer dispatch with a protected environment (VHS-REQ-609.3)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › has no automatic trigger and is dispatch-only, agent-responsible (VHS-REQ-609.13)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › fails closed unless the ref is an exact SemVer release tag (VHS-REQ-609.4)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › guards the two-key publish-authority posture before publishing (VHS-REQ-670.7)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › verifies package version and main reachability before publishing (VHS-REQ-609.4)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › runs release validation and publishes the located VSIX with pinned vsce (VHS-REQ-609.5, VHS-REQ-609.6, VHS-REQ-609.10)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › enforces the mandatory release runtime attestation gate before publish (VHS-REQ-666.3)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › enforces the supply-chain provenance freshness gate before publish (VHS-REQ-668.5)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › verifies the live Marketplace listing after publish and uploads retained release evidence (VHS-REQ-609.6, VHS-REQ-609.10, VHS-REQ-609.12)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › keeps release-readiness evidence decision-complete (VHS-REQ-615.11)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › publishes idempotently and uploads evidence even when verification times out (VHS-REQ-609.7, VHS-REQ-609.9)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › derives the Marketplace channel from version minor parity before publish (VHS-REQ-678.1)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › exposes an optional channel dispatch input that must agree with parity (VHS-REQ-678.3)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › passes --pre-release only on the pre-release channel (VHS-REQ-678.2)
- `tests/unit/marketplaceReleaseWorkflow.test.ts` › Marketplace release workflow › keeps every VHS-REQ-609/670 release guard applying to both channels with no auto trigger (VHS-REQ-678.4)
