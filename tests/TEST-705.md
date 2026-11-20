# TEST-705: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/copilotSetupStepsTemplate.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-705.

- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › defines exactly the job id GitHub honors for the coding agent (VHS-REQ-705.1)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › pins the vi-history-suite ref to an immutable release tag, not a floating branch (VHS-REQ-705.2)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › runs on an Ubuntu x64 runner within the 59-minute cap (VHS-REQ-705.1)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › clones vi-history-suite at a pinned ref and builds out/ (VHS-REQ-705.2)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › validates Docker and pre-pulls the canonical NI image, failing loud (VHS-REQ-705.3)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › prepares a container-visible TMPDIR under $HOME (VHS-REQ-705.3)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent setup-steps consumer template (VHS-REQ-705) › does not auto-trigger on push/PR and reads least-privilege permissions (VHS-REQ-705.1)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent MCP runbook (VHS-REQ-705) › documents a local/stdio MCP server launching the built entrypoint (VHS-REQ-705.4)
- `tests/unit/copilotSetupStepsTemplate.test.ts` › Copilot cloud-agent MCP runbook (VHS-REQ-705) › allowlists the live comparison tools and prefixes secrets with COPILOT_MCP_ (VHS-REQ-705.4)
