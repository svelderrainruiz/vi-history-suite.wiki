# TEST-683: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/checkBuildInfoIntegrityScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-683.

- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › passes a well-formed record with a hex commit
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › accepts the <unknown> commit sentinel
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › fails closed on a non-object record
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › flags a missing key and an invalid version
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › flags a version mismatch against the expected version
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › flags a malformed commit that is neither hex nor the sentinel
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: validateBuildInfoRecord (VHS-REQ-683.1) › flags an empty commit string
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: checkBuildInfoContract (VHS-REQ-683.2) › runs the generator read-only and validates its output against package.json
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: checkBuildInfoContract (VHS-REQ-683.2) › fails closed when the generator emits a version that disagrees with package.json
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: checkBuildInfoContract (VHS-REQ-683.2) › the real generator satisfies the contract in this repo
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: renderBuildInfoIntegrity (VHS-REQ-683.2) › renders OK when clean
- `tests/unit/checkBuildInfoIntegrityScript.test.ts` › checkBuildInfoIntegrity: renderBuildInfoIntegrity (VHS-REQ-683.2) › lists problems when failing
