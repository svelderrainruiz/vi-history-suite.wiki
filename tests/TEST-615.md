# TEST-615

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/definitionOfDoneGate.test.ts tests/unit/closeoutEvidenceScript.test.ts tests/unit/assuranceStateScript.test.ts tests/unit/multiStandardsAuditScript.test.ts tests/unit/marketplaceReleaseWorkflow.test.ts tests/unit/releaseReadinessScript.test.ts tests/unit/requirementsDocs.test.ts tests/unit/traceabilityAuditScript.test.ts tests/unit/customizationGovernanceAuditScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-615.

- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › passes for the committed repo contract (VHS-REQ-615.9)
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › keeps the required hosted and closeout gate order explicit (VHS-REQ-613.8, VHS-REQ-615.7)
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › pins the hosted scanner-visible DoD gate to the required CI workflow (VHS-REQ-615.10)
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › fails ordered checks when a required predecessor moves later
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › detects stale deferred DoD wording in active evidence docs
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › parses quoted CSV cells for traceability checks
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › requires decision-complete issue template fields and optional copilot prompt slot (VHS-REQ-615.1)
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › requires lightweight requirement-targeted PR evidence in docs and PR template (VHS-REQ-615.3, VHS-REQ-615.4)
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › requires the local agent-workflow templates to mirror the enforced contracts (VHS-REQ-615.3, VHS-REQ-615.4)
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › reports missing labels through assertOrdered when a needle is absent
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › parseCsvRows pads short rows with empty trailing cells
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › renderResult marks failing checks and a failed gate
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › resolves the working directory from process.cwd() when no cwd option is supplied
- `tests/unit/definitionOfDoneGate.test.ts` › Definition-of-Done gate › surfaces every failing check against a mutated repo fixture (VHS-REQ-615.9)
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/assuranceStateScript.test.ts`
- `tests/unit/multiStandardsAuditScript.test.ts`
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
- `tests/unit/releaseReadinessScript.test.ts`
- `tests/unit/requirementsDocs.test.ts`
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › exports valid classification constants (VHS-REQ-601.19)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › defines implementation and test glob patterns
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › parses CSV with quoted fields and semicolons
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › parses CSV with escaped doubled quotes inside a quoted field
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › parses CSV with CRLF line endings
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › returns an empty inventory when the inventory file is absent
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › splits references on semicolons
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › converts glob patterns to regex
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit script › extracts RTM paths from implementation and verification refs
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › loads the committed traceability inventory
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › uses only valid classifications in the inventory
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › has required columns in the inventory CSV
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › has unique paths in the inventory
- `tests/unit/traceabilityAuditScript.test.ts` › traceability inventory coherence › marks mapped files correctly against RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › runs successfully against the repository baseline
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails closed when the inventory file is missing
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails closed when the RTM file is missing but the inventory exists
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › flags invalid classifications and unmapped implementation/test candidates
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › reports gap count as informational
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › reports total inventory entries
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails when inventory RtmCoverage disagrees with RTM membership
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails when gap entries are already represented in RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › keeps genuine gap entries informational when they are not in RTM (VHS-REQ-601.21)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › fails closed when an inventory row still carries the retired dev-only classification (VHS-REQ-701.1)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › exposes dev-only as retired so it fails closed while staying parseable (VHS-REQ-701.2)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit execution › flags missing inventory entries across expanded traceability surface (VHS-REQ-601.20, VHS-REQ-601.22)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability policy documentation › documents the traceability inventory in requirements README
- `tests/unit/traceabilityAuditScript.test.ts` › traceability policy documentation › documents agent response for unmapped code (VHS-REQ-601.23)
- `tests/unit/traceabilityAuditScript.test.ts` › traceability policy documentation › defines classification categories
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › parseCsv drops an all-empty row while keeping rows with content
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › extractRtmPaths ignores a reference that cleans down to an empty path
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › records a gap-classified entry that is already represented in the RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › does not flag an implementation file absent from inventory but present in the RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › does not flag a test file absent from inventory but present in the RTM
- `tests/unit/traceabilityAuditScript.test.ts` › traceability audit residual branch coverage (#2333) › falls back to process.stdout/process.stderr when streams are not injected
- `tests/unit/customizationGovernanceAuditScript.test.ts`
