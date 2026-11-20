# TEST-681: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/checkGovernanceGatesScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-681.

- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › passes when every gate script exists and its alias invokes it
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › fails closed when a gate script is missing on disk
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › fails closed when the npm alias is absent
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › fails closed when the alias no longer invokes the declared script
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › flags malformed gates and duplicate ids
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › flags a gate whose id and script are strings but alias is not
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: evaluateGovernanceGates (VHS-REQ-681.1) › treats an empty/non-array manifest as vacuously ok
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: renderGovernanceGates (VHS-REQ-681.2) › renders an OK line when there are no problems
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: renderGovernanceGates (VHS-REQ-681.2) › lists each problem when failing
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: real repo manifest (VHS-REQ-681.3) › the shipped GOVERNANCE_GATES manifest passes against the real repo
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: real repo manifest (VHS-REQ-681.3) › declares at least the core governance gates
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: default injected collaborators (VHS-REQ-681.1) › uses a fail-closed default existsSync and empty package scripts when deps are omitted
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: loadPackageScripts (VHS-REQ-681.3) › returns the parsed scripts map from an injected reader
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: loadPackageScripts (VHS-REQ-681.3) › returns an empty map when package.json declares no scripts object
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: loadPackageScripts (VHS-REQ-681.3) › fails closed to an empty map when package.json cannot be read or parsed
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: loadPackageScripts (VHS-REQ-681.3) › falls back to process.cwd() when the repoRoot argument is empty
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: main CLI entrypoint (VHS-REQ-681.3) › returns 0 and prints OK when every declared gate is present and wired
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: main CLI entrypoint (VHS-REQ-681.3) › returns 1 and prints FAIL when a declared gate script is missing
- `tests/unit/checkGovernanceGatesScript.test.ts` › checkGovernanceGates: main CLI entrypoint (VHS-REQ-681.3) › writes to process.stdout by default when no write collaborator is injected
