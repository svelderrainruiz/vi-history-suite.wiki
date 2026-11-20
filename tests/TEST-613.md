# TEST-613

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/coverageMapScript.test.ts tests/unit/closeoutEvidenceScript.test.ts tests/unit/requirementsDocs.test.ts tests/unit/traceabilityAuditScript.test.ts tests/unit/mutationWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-613.

- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › parses coverage map arguments with safe defaults and threshold overrides
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › joins coverage, inventory, and RTM records into requirement risk facts (VHS-REQ-613.1, VHS-REQ-613.2, VHS-REQ-613.3)
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › renders GitHub-ready Markdown for low mapped and zero supporting risk (VHS-REQ-613.2, VHS-REQ-613.3)
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › emits a self-describing packet aligned with the published schema, with a --schema mode (VHS-REQ-613)
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › fails closed when retained coverage evidence is missing (VHS-REQ-613.7)
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › parses the enforce flag with an advisory default
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › rejects combining --json and --schema, and honors --include-provenance in markdown output (VHS-REQ-613)
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › summarizes enforcement risk from mapped-below-threshold and zero-coverage supporting files
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › fails closed under --enforce when requirement-mapped or supporting risk exists (VHS-REQ-613.4)
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › rejects positional arguments and non-numeric or negative risk thresholds
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › parses quoted CSV cells with escaped quotes and CRLF line endings
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › orders multiple mapped-below and zero-coverage supporting files deterministically
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › renders empty-state Markdown rows when no mapped-below or zero-coverage risk exists
- `tests/unit/coverageMapScript.test.ts` › coverage traceability map script › supports help, schema, json, and enforce-success output modes through main
- `tests/unit/coverageMapScript.test.ts` › branch-measurement exemption (VHS-REQ-613) › lists only the documented branch-measurement-limited file
- `tests/unit/coverageMapScript.test.ts` › branch-measurement exemption (VHS-REQ-613) › waives ONLY the branch metric for a listed file while lines/statements/functions are 100%
- `tests/unit/coverageMapScript.test.ts` › branch-measurement exemption (VHS-REQ-613) › re-enforces the branch floor (fail-closed) when any non-branch metric drops below 100%
- `tests/unit/coverageMapScript.test.ts` › branch-measurement exemption (VHS-REQ-613) › keeps the exemption branch-only: a listed file below threshold on functions still fails closed
- `tests/unit/coverageMapScript.test.ts` › branch-measurement exemption (VHS-REQ-613) › does not exempt an unlisted file with low branch coverage
- `tests/unit/closeoutEvidenceScript.test.ts`
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › restores the active requirements package
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps active SRS requirements and RTM rows on the same ID set (VHS-REQ-601.2)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps active SRS requirement blocks agent-targetable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps RTM implementation and verification references resolvable (VHS-REQ-601.11)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps every requirements CSV row aligned to its header column count (VHS-REQ-601)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps requirements cross-references resolvable (VHS-REQ-601)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps historical IDs discoverable through the ID index (VHS-REQ-601.3)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › does not reintroduce retired authority or release-control claims into active requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the core implementation areas represented as agent targets
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps lightweight hosted CI traceability and docs link gating documented (VHS-REQ-597.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps coverage intelligence traceable for VHS-REQ-613
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the coverage floor ratchet at or above the initial baseline (VHS-REQ-613.6)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps coverage instrumentation scoped to product code and requirement-supporting scripts (VHS-REQ-613.5)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps VS Code test harness architecture traceable for VHS-REQ-614 (VHS-REQ-614.3, VHS-REQ-614.4)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps Definition-of-Done operating requirement traceable for VHS-REQ-615 (VHS-REQ-615.2, VHS-REQ-615.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps command and history flow coverage mapped to existing requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps comparison orchestration coverage mapped to active comparison requirements
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps dependency maintenance automation targetable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps trusted maintainer evidence contract traceable for VHS-REQ-598
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps diagnostic test VSIX distribution traceable for VHS-REQ-608
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps governed branch promotion and Marketplace release automation traceable (VHS-REQ-609.11)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps dashboard aggregate review traceable for VHS-REQ-610
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps installed bundled documentation traceable for VHS-REQ-611
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps installed runtime settings CLI preparation traceable for VHS-REQ-612
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the LabVIEW CLI open gate traceable for VHS-REQ-627
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps pre-panel runtime open-gate wiring traceable for VHS-REQ-631 and VHS-REQ-634
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps onboarding feedback traceable to source evaluation and Marketplace metadata
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps VI Preview custom-editor contribution traceable for VHS-REQ-659 (VHS-REQ-659.8)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps the requirement-targeted issue template aligned with the agent contract (VHS-REQ-601.4, VHS-REQ-601.5, VHS-REQ-601.6, VHS-REQ-601.7, VHS-REQ-601.8, VHS-REQ-601.9, VHS-REQ-601.10)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps agent customization contract surfaces synchronized
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps workspace customization files structurally aligned
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps customization frontmatter quality and safety defaults aligned
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps selected-file eligibility requirement wave traceable
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps selected-file eligibility intake separated from runtime validation output (VHS-REQ-607.1, VHS-REQ-607.2, VHS-REQ-607.3, VHS-REQ-607.4, VHS-REQ-607.5)
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps architecture evidence package traceable for standards review
- `tests/unit/requirementsDocs.test.ts` › requirements documentation coherence › keeps traceability steward inventory traceable for VHS-REQ-601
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
- `tests/unit/mutationWorkflow.test.ts` › Mutation workflow (VHS-REQ-613) › runs on a schedule and manual dispatch, never as a pull-request gate (VHS-REQ-613.9)
- `tests/unit/mutationWorkflow.test.ts` › Mutation workflow (VHS-REQ-613) › runs the advisory mutation command and retains the report as run evidence (VHS-REQ-613.9)
