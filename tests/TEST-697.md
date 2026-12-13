# TEST-697: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/checkEnvSyncScript.test.ts tests/unit/installGitHooksScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-697.

- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: evaluateEnvSync (VHS-REQ-697.1) › is in sync when the lock hash matches, out is present, and nothing changed
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: evaluateEnvSync (VHS-REQ-697.1) › flags node_modules stale as HARD when the marker is missing
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: evaluateEnvSync (VHS-REQ-697.1) › flags node_modules stale as HARD when the lock hash mismatches
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: evaluateEnvSync (VHS-REQ-697.1) › treats out/ missing and sources-changed as ADVISORY (not hard)
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: evaluateEnvSync (VHS-REQ-697.1) › treats requirements-changed as ADVISORY
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: hash marker (VHS-REQ-697.2) › computes a stable sha256 of the lockfile
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: hash marker (VHS-REQ-697.2) › records the marker and a later collect reports in-sync
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: hash marker (VHS-REQ-697.2) › reports lockHashMatches=false when the lockfile changes after recording
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: hash marker (VHS-REQ-697.2) › skips recording when node_modules is absent
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: hash marker (VHS-REQ-697.2) › reports lockHashMatches=undefined (hard) when the marker is missing
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: run (VHS-REQ-697.3) › --enforce exits 0 when in sync
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: run (VHS-REQ-697.3) › --enforce exits 1 when node_modules is hard-stale (marker missing)
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: run (VHS-REQ-697.3) › --report never fails even when hard-stale
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: run (VHS-REQ-697.3) › --record-lock-hash exits 0
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: renderReport + marker path › renders an in-sync line and a labelled blocking report
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: renderReport + marker path › marker lives under node_modules (git-ignored)
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › computeLockHash uses the real fs by default and returns undefined when the lockfile is absent
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › readInstalledLockHash uses the real fs by default and returns undefined when the marker is missing
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › recordInstalledLockHash skips when the lockfile is absent (computeLockHash undefined)
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › recordInstalledLockHash reports a failed action when the marker write throws
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › recordInstalledLockHash records via the real fs when a lockfile and node_modules exist
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › collectEnvFacts treats an existsSync failure as out/ absent
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › collectEnvFacts defaults repoRoot to the process cwd and uses the real fs
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › run emits JSON when --json is supplied
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › run defaults repoRoot to the process cwd for a --report and never fails
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › readInstalledLockHash treats a whitespace-only marker as absent
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › recordInstalledLockHash stringifies a non-Error write failure
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › renderReport omits the blocking remedy line for advisory-only problems
- `tests/unit/checkEnvSyncScript.test.ts` › checkEnvSync: default fs factories and error paths (VHS-REQ-697.4) › --record-lock-hash includes the skip reason when no lockfile is present
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks (VHS-REQ-697.4) › sets core.hooksPath when unset
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks (VHS-REQ-697.4) › no-ops when core.hooksPath already points at .githooks
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks (VHS-REQ-697.4) › skips when not inside a git work-tree
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks (VHS-REQ-697.4) › reports failure when git config cannot be set
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main CLI reporter (VHS-REQ-697.4) › prints the set message on stdout and exits 0
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main CLI reporter (VHS-REQ-697.4) › prints the already-set message on stdout and exits 0
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main CLI reporter (VHS-REQ-697.4) › prints the skipped reason on stdout and exits 0
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main CLI reporter (VHS-REQ-697.4) › prints a failure hint on stderr but still exits 0 (never fails the install)
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main CLI reporter (VHS-REQ-697.4) › defaults to the real installer (injected spawnSync) when no installer dep is given
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks failure-reason branches (VHS-REQ-697.4) › uses the spawn error when git config fails without stderr
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks failure-reason branches (VHS-REQ-697.4) › falls back to a generic reason when git config fails with neither stderr nor error
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main default streams (VHS-REQ-697.4) › writes the set message to process.stdout when no stdout dep is given
- `tests/unit/installGitHooksScript.test.ts` › installGitHooks main default streams (VHS-REQ-697.4) › writes the failure hint to process.stderr when no stderr dep is given
