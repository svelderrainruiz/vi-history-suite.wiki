# TEST-639

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/gitCli.test.ts tests/unit/historyPanelRendering.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-639.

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
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › panel title (orientation header) › renders a slim title with the relative path and commit count (VHS-REQ-017.1)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › panel title (orientation header) › uses a singular commit label for a single retained commit
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › panel title (orientation header) › escapes the relative path in the title
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › panel title (orientation header) › embeds the distinct-hash guard in the webview compare-pair resolver (VHS-REQ-133.3)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › per-revision preview button (VHS-REQ-659.7, VHS-REQ-659.15) › shows the Preview button when VI Preview is enabled and comparison is available
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › per-revision preview button (VHS-REQ-659.7, VHS-REQ-659.15) › hides the Preview button when VI Preview is disabled (opt-in default)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › working-tree comparison (VHS-REQ-641) › renders a selectable working-tree row when uncommitted changes are present
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › working-tree comparison (VHS-REQ-641) › omits the working-tree row when the file is clean
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › working-tree comparison (VHS-REQ-641) › omits the working-tree row when comparison generation is unavailable
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders history table with all commit rows
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders commit hash in each row
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders commit date in each row
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders commit author in each row
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders commit subject in each row
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders the commit body in a dedicated cell for each row (VHS-REQ-639.1, VHS-REQ-639.2)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › preserves multi-line commit bodies as line breaks and escapes HTML (VHS-REQ-639.4)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › preserves leading indentation in the commit body instead of trimming it
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › renders a factual fallback for commits with an empty body (VHS-REQ-017.3, VHS-REQ-639.5)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › commit table rendering (VHS-REQ-017.2, VHS-REQ-639) › does not render per-row commit action buttons (VHS-REQ-017.4)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › explicit compare control (VHS-REQ-133) › renders a Compare button disabled by default
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › explicit compare control (VHS-REQ-133) › pins the Compare button in a sticky footer bar (#559)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › explicit compare control (VHS-REQ-133) › renders a selection checkbox for each commit row (VHS-REQ-639.6)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › explicit compare control (VHS-REQ-133) › disables the selection checkboxes when comparison generation is unavailable
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › HTML escaping for user and path-derived values (VHS-REQ-017) › escapes HTML entities in commit author name
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › HTML escaping for user and path-derived values (VHS-REQ-017) › escapes HTML entities in commit subject
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › HTML escaping for user and path-derived values (VHS-REQ-017) › escapes HTML entities in commit hash data attributes
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › HTML escaping for user and path-derived values (VHS-REQ-017) › escapes single quotes in commit values
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › HTML escaping for user and path-derived values (VHS-REQ-017) › escapes ampersands in commit values
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › minimized panel surface › does not render the removed factual/guidance/runtime/preflight sections (VHS-REQ-017.5)
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › minimized panel surface › does not render the in-panel copy/docs/benchmark/pick-image buttons
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › minimized panel surface › does not render the eligibility/signature/window status header
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › edge cases › handles an empty commits array gracefully
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › edge cases › handles a single commit gracefully
- `tests/unit/historyPanelRendering.test.ts` › historyPanelRendering › surface capabilities fallback › renders without capability-gated affordances when surfaceCapabilities is absent

Not verified here: `tests/integration/suite/extensionHost.test.ts`: it needs a VS Code extension host, which the evidence does not run.
