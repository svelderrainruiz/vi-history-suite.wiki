# TEST-597

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/branchGovernanceWorkflow.test.ts tests/unit/docsLinkCheckScript.test.ts`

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
