# TEST-008: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/gitCli.test.ts tests/unit/viHistoryModel.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-008.

- `tests/unit/gitCli.test.ts` › gitCli parsing › recognizes the working-tree revision sentinel (VHS-REQ-641)
- `tests/unit/gitCli.test.ts` › gitCli parsing › detects tracked change from git status porcelain output (VHS-REQ-641.1)
- `tests/unit/gitCli.test.ts` › gitCli parsing › parses NUL-separated tracked files safely
- `tests/unit/gitCli.test.ts` › gitCli parsing › parses staged ls-files entries with object IDs and stages
- `tests/unit/gitCli.test.ts` › gitCli parsing › parses bounded commit hashes
- `tests/unit/gitCli.test.ts` › gitCli parsing › drops staged ls-files entries whose metadata is malformed (VHS-REQ-641.1)
- `tests/unit/gitCli.test.ts` › gitCli parsing › parses history entry records including single-line, multi-line, and empty commit bodies
- `tests/unit/gitCli.test.ts` › gitCli parsing › normalizes Windows-style separators for Git paths
- `tests/unit/gitCli.test.ts` › gitCli parsing › preserves a commit body that itself contains the field-separator byte
- `tests/unit/gitCli.test.ts` › gitCli parsing › prefers an explicit git executable override
- `tests/unit/gitCli.test.ts` › gitCli parsing › resolves a deterministic Windows git path when PATH is unavailable
- `tests/unit/gitCli.test.ts` › gitCli parsing › returns stable Windows git candidates without duplicates
- `tests/unit/gitCli.test.ts` › gitCli parsing › returns trimmed HEAD, repository root, and tracked files from a real temporary Git repo
- `tests/unit/gitCli.test.ts` › gitCli parsing › returns tracked file entries with blob object IDs from a real temporary Git repo
- `tests/unit/gitCli.test.ts` › gitCli parsing › lists dirty, staged, and unmerged tracked paths once
- `tests/unit/gitCli.test.ts` › gitCli parsing › reports per-file working-tree dirtiness scoped to the path (VHS-REQ-641.1)
- `tests/unit/gitCli.test.ts` › gitCli parsing › lists commits reachable from HEAD in reverse chronological order
- `tests/unit/gitCli.test.ts` › gitCli parsing › finds only requested commits reachable from HEAD
- `tests/unit/gitCli.test.ts` › gitCli parsing › returns bounded commit hashes and structured history entries from a real temporary Git repo (VHS-REQ-008.1, VHS-REQ-008.2, VHS-REQ-639.3)
- `tests/unit/gitCli.test.ts` › gitCli parsing › returns the first existing Windows Git candidate before falling back (VHS-REQ-641.1)
- `tests/unit/gitCli.test.ts` › gitCli parsing › falls back to bare git when no Windows candidate exists
- `tests/unit/gitCli.test.ts` › gitCli parsing › rejects Git subprocess failures
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › follows renamed file history and returns commit hashes from before the rename (VHS-REQ-008.3)
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › returns empty commit hashes for untracked files in a repository with history (VHS-REQ-006.1)
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › rejects queries for files outside the repository boundary
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › handles paths with special characters safely when NUL-delimited (VHS-REQ-007.1)
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › fails closed when tracked path enumeration cannot run at the caller boundary (VHS-REQ-007.3)
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › parses NUL-separated paths with empty segments and trailing NUL bytes correctly (VHS-REQ-007.2)
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › parses NUL-separated buffer output with UTF-8 paths
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › parses commit hashes with CRLF line endings
- `tests/unit/gitCli.test.ts` › gitCli eligibility edge cases (VHS-REQ-006, VHS-REQ-007) › normalizes mixed path separators and collapses multiple consecutive separators
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › exercises the default fs.existsSync probe when no pathExists override is supplied
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › returns the configured remote URL and undefined when the remote is absent
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › treats an empty relative path as not dirty without invoking git (VHS-REQ-641.1)
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › reports not dirty when git status fails outside a repository (VHS-REQ-641.1)
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › returns an empty reachable set without streaming when no hashes are requested
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › stops streaming early once every requested commit is found
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › rejects a streamed git command that exits non-zero with stderr detail
- `tests/unit/gitCli.test.ts` › gitCli remote, dirtiness, and streaming edge cases › rejects a streamed git command when the executable cannot be spawned
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › evaluates tracked VI eligibility with bounded commit proof (VHS-REQ-006.3, VHS-REQ-635.1, VHS-REQ-008.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › fails eligibility closed when signature or commit proof is insufficient (VHS-REQ-006.2, VHS-REQ-006.3)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › makes a single-commit VI eligible when it has uncommitted working-tree changes (VHS-REQ-641.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › probes working-tree status and exposes it for a two-commit VI with uncommitted changes (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › exposes working-tree state on the view model when the file is dirty (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › omits working-tree state when the file is clean (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › loads factual history model content with previous-hash links and full-history decision
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records capped truncation facts when the configured history window is smaller than total history
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › keeps history loading bounded when total count cannot be resolved
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › resolves the repository root via git when no repoRoot option is provided (VHS-REQ-635)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › returns an empty commit list without querying entries when the file has zero commits
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped fallback decision when total count is unknown under capped mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the auto truncated decision when loaded commits are fewer than total under auto mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped full-history decision when loaded commits equal total under capped mode
