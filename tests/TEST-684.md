# TEST-684: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/bootstrapLinuxVsCodeHost.test.ts tests/unit/preparePublicRepoCloneScript.test.ts tests/unit/preparePublicTestFixtureScript.test.ts tests/unit/runLinuxIntegrationHost.test.ts tests/unit/runWindowsIntegrationHost.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-684.

- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost (VHS-REQ-684.1) › detects Debian and Ubuntu package families from /etc/os-release content
- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost (VHS-REQ-684.1) › builds an apt install plan that includes Xvfb and the VS Code runtime libraries
- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost main (VHS-REQ-684.1) › help/--help/-h print usage WITHOUT reading /etc/os-release (platform-independent regression guard)
- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost main (VHS-REQ-684.1) › print-plan emits the install-plan JSON for the injected os-release
- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost main (VHS-REQ-684.1) › reads os-release via the injected reader when osReleaseText is absent (non-help action)
- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost main (VHS-REQ-684.1) › install (the default action) runs the apt plan via the injected spawnSync
- `tests/unit/bootstrapLinuxVsCodeHost.test.ts` › bootstrapLinuxVsCodeHost main (VHS-REQ-684.1) › throws on an unsupported action
- `tests/unit/preparePublicRepoCloneScript.test.ts` › prepare public repo clone script (VHS-REQ-684.2) › requires an explicit public repo URL and explains the supported hosts
- `tests/unit/preparePublicRepoCloneScript.test.ts` › prepare public repo clone script (VHS-REQ-684.2) › derives visible repo-sibling target paths and resolves the remote default branch when omitted
- `tests/unit/preparePublicRepoCloneScript.test.ts` › prepare public repo clone script (VHS-REQ-684.2) › normalizes supported GitHub and GitLab URLs and parses remote HEAD output
- `tests/unit/preparePublicRepoCloneScript.test.ts` › prepare public repo clone script (VHS-REQ-684.2) › rejects unsupported hosts and non-https URLs
- `tests/unit/preparePublicTestFixtureScript.test.ts` › prepare public test fixture script (VHS-REQ-684.3) › defaults to the upstream develop branch and a visible sibling target path
- `tests/unit/preparePublicTestFixtureScript.test.ts` › prepare public test fixture script (VHS-REQ-684.3) › keeps the fixture helper on the full-history path and prints the next open-folder step
- `tests/unit/runLinuxIntegrationHost.test.ts` › runLinuxIntegrationHost (VHS-REQ-684.4) › uses xvfb-run for Linux integration tests when no display is present and xvfb-run exists
- `tests/unit/runLinuxIntegrationHost.test.ts` › runLinuxIntegrationHost (VHS-REQ-684.4) › runs the integration host directly when a display is already available
- `tests/unit/runLinuxIntegrationHost.test.ts` › runLinuxIntegrationHost (VHS-REQ-684.4) › runs the integration host directly when xvfb-run is unavailable
- `tests/unit/runWindowsIntegrationHost.test.ts` › runWindowsIntegrationHost (VHS-REQ-684.4) › launches the integration suite through cmd.exe with the windows host marker env
- `tests/unit/runWindowsIntegrationHost.test.ts` › runWindowsIntegrationHost (VHS-REQ-684.4) › prints usage and does not spawn when --help is passed
- `tests/unit/runWindowsIntegrationHost.test.ts` › runWindowsIntegrationHost (VHS-REQ-684.4) › propagates the child process exit status as the process exit code
- `tests/unit/runWindowsIntegrationHost.test.ts` › runWindowsIntegrationHost (VHS-REQ-684.4) › rethrows a spawn error so the launch fails closed
