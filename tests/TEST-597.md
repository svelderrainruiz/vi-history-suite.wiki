# TEST-597

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/branchGovernanceWorkflow.test.ts tests/unit/docsLinkCheckScript.test.ts tests/unit/requirementsDocs.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-597.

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
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › checks committed Markdown and bundled docs while skipping generated roots (VHS-REQ-597.5)
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › ignores generated validation and evidence docs while still checking real docs
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › extracts Markdown links while ignoring fenced and inline code
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › extracts HTML href and src targets with line numbers
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › passes local file and anchor links while skipping external URLs
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › resolves absolute, encoded, duplicate, explicit, html, htm, and self anchors
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › fails when a local link resolves outside the repository
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › keeps malformed percent-encoded paths checkable without throwing
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › fails when a Markdown target file is missing
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › checks bundled HTML local links
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › fails when a local Markdown anchor is missing
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › renders success and failure summaries
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › main writes success summaries to stdout and returns zero
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › main writes failure summaries to stderr and returns one
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › skips Markdown links whose normalized target is empty
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › skips HTML links whose trimmed target is empty
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › skips headings that slug to an empty anchor
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › resolves the working directory from argv[0] when no cwd dependency is supplied
- `tests/unit/docsLinkCheckScript.test.ts` › docs link check script › skips directory entries that are neither files nor directories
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
