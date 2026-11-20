# TEST-016

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/openViHistoryCommand.test.ts tests/unit/viHistoryService.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-016.

- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryService.test.ts` › viHistoryService › selects the most specific matching Git API repository root
- `tests/unit/viHistoryService.test.ts` › viHistoryService › matches a repository root when the target path equals the root exactly
- `tests/unit/viHistoryService.test.ts` › viHistoryService › matches Git API repository roots across slash variants
- `tests/unit/viHistoryService.test.ts` › viHistoryService › loads history using the most specific Git API root and forwarded configuration
- `tests/unit/viHistoryService.test.ts` › viHistoryService › falls back to Git CLI repository-root resolution when the Git API has no matching repository
- `tests/unit/viHistoryService.test.ts` › viHistoryService › uses the explicit capped history window when configured
- `tests/unit/viHistoryService.test.ts` › viHistoryService › delegates Git URI translation only when a Git API is available
- `tests/unit/viHistoryService.test.ts` › viHistoryService › reads the history-service settings from workspace configuration
- `tests/unit/viHistoryService.test.ts` › viHistoryService › uses maxHistoryEntries as the historyLimit in capped mode (VHS-REQ-621)
- `tests/unit/viHistoryService.test.ts` › viHistoryService › clamps maxHistoryEntries to a minimum of 2 (VHS-REQ-621)
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › returns undefined when no Git API repository matches a path
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › selects the most specific root when multiple nested repositories match (VHS-REQ-061.1)
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › does not match repositories with prefix collisions
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › handles multi-root workspace with independent repositories
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › falls back to CLI repository discovery when Git API cannot match a file path (VHS-REQ-061.2)
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › propagates CLI fallback failure when file is outside any Git repository
- `tests/unit/viHistoryService.test.ts` › viHistoryService eligibility edge cases (VHS-REQ-006, VHS-REQ-061) › does not call CLI fallback when Git API match is available
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has unknown signature and no commits
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has valid signature but no commits (untracked) (VHS-REQ-006.1)
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has valid signature but only one commit (VHS-REQ-006.2)
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns ineligible when file has unknown signature even with commits (VHS-REQ-006.3)
- `tests/unit/viHistoryService.test.ts` › viHistoryService blocked and empty state handling (VHS-REQ-016) › returns eligible when file has valid signature and at least two commits
- `tests/unit/viHistoryService.test.ts` › viHistoryService repository-root normalization branches (VHS-REQ-006, VHS-REQ-061) › matches a filesystem-root repository whose path normalizes to "/"
- `tests/unit/viHistoryService.test.ts` › viHistoryService repository-root normalization branches (VHS-REQ-006, VHS-REQ-061) › compares repository roots case-insensitively on a win32 host
- `tests/unit/viHistoryService.test.ts` › viHistoryService repository-root normalization branches (VHS-REQ-006, VHS-REQ-061) › resolves the repository root through the Git CLI when no Git API is present

Not verified here: `tests/integration/suite/extensionHost.test.ts`: it needs a VS Code extension host, which the evidence does not run.
