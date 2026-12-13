# TEST-609: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/branchGovernanceWorkflow.test.ts tests/unit/marketplaceReleaseWorkflow.test.ts tests/unit/marketplaceListingVerification.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-609.

- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › runs hosted CI on governed branch families (VHS-REQ-597.11)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › runs a Windows unit-test leg alongside the required Ubuntu gate (VHS-REQ-597.1, VHS-REQ-597.2, VHS-REQ-597.6, VHS-REQ-597.13)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › runs a hosted Linux integration-host leg alongside the required Ubuntu gate (VHS-REQ-597.14)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › keeps branch governance inside the required build-test-package job (VHS-REQ-597.12)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › passes the untrusted PR refs through env to avoid script injection
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › allows the dependabot/* head family to target develop (matches dependabot.yml)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › keeps the traceability audit in the required hosted gate (VHS-REQ-597.3)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › keeps the customization audit in the required hosted gate
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › uploads machine-readable customization audit evidence in the hosted gate
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › keeps the docs link-check lychee gate in the required hosted gate (VHS-REQ-597.4)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › keeps the documentation workbench gate in the required hosted gate
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › retains machine-readable coverage evidence in the required hosted gate (VHS-REQ-597.7)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › enforces the coverage risk gate after coverage upload and before packaging (VHS-REQ-613.4)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › keeps the hosted DoD gate in the required CI workflow (VHS-REQ-597.9, VHS-REQ-597.10)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › uploads traceability and DoD gate reports for governance triage
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › allows only release and hotfix branches to target main (VHS-REQ-609.1)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › requires develop-targeted feature branches to reference an issue (VHS-REQ-609.2)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › routes fix branches into feature branches and blocks them from develop or main (VHS-REQ-609.14)
- `tests/unit/branchGovernanceWorkflow.test.ts` › CI branch governance workflow › surfaces the supply-chain provenance read-model as an advisory report on every build (VHS-REQ-668)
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
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › detects the expected version in a Marketplace payload
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › parses Marketplace show JSON and normalizes missing versions
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › parses optional retained report output path
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › parses help flags after positional arguments
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects missing required arguments and unknown options
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects missing values for --out
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects missing values for --report-out
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects missing values for --attempts
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects missing values for --delay-ms
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects invalid attempt count 0
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects invalid attempt count 1.5
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects invalid attempt count not-a-number
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects invalid delay -1
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › rejects invalid delay not-a-number
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › runs pinned vsce show with cwd pass-through and status fallbacks
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › passes immediately and writes the retained evidence file
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › retries bounded propagation lag and retains final listing evidence (VHS-REQ-609.8)
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › records malformed JSON and command failure as retryable attempts
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › uses stderr, error, and status fallback messages for show failures
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › fails with propagation-lag wording after exhausted retries
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › builds a bounded verification report payload for retained evidence
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › keeps the result bounded window when present in the verification result
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › main writes usage to stdout for help and returns success
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › main writes a retained report and stdout on success
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › main writes a retained report and stdout on verification failure
- `tests/unit/marketplaceListingVerification.test.ts` › Marketplace listing verification › main writes parse errors and usage to stderr
