# TEST-622

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runWindowsRuntimeMatrixScript.test.ts tests/unit/windowsRuntimeMatrixWorkflow.test.ts tests/unit/requirementsDocs.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-622.

- `tests/unit/runWindowsRuntimeMatrixScript.test.ts`
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › is manual-only and cannot run on pull requests or pushes (VHS-REQ-622.4, VHS-REQ-653.7)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › uses the maintainer-only Windows runner label and read-only permissions (VHS-REQ-622.4, VHS-REQ-653.7)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › defaults to Windows PowerShell so the harness PowerShell helpers run
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › fails closed to trusted refs (main, release/v*, exact v* tags only) (VHS-REQ-622.4)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › refuses Marketplace publishing tokens on the runner
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › invokes the matrix driver and uploads matrix evidence + proofs (VHS-REQ-622.4, VHS-REQ-653.7)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › does not expose a host_tcp_port input; port-A self-derives from the selected install ini (VHS-REQ-623.6)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › recreates the runner-evidence directory in a post-checkout step so the guard summary survives checkout (regression)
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
