# TEST-692: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/readRepoTruthScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-692.

- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: extractMergeQueuePolicy › extracts the normalized merge-queue policy from a ruleset detail (VHS-REQ-692.2)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: extractMergeQueuePolicy › returns { present: false } when no merge_queue rule exists (VHS-REQ-692.2)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: summarizeOpenWork (VHS-REQ-692.1) › counts open PRs by mergeable state
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: summarizeOpenWork (VHS-REQ-692.1) › handles no open PRs and missing state
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: isAuthFailureText › recognizes auth/authorization failure signatures
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: collectRuntimeFidelityDomain (VHS-REQ-692) › reports per-track freshness vs the current build, excluding release-gating tracks
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: collectRuntimeFidelityDomain (VHS-REQ-692) › is allFresh when every Linux track matches the current build
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: collectRuntimeFidelityDomain (VHS-REQ-692) › degrades to available:false when the ledger is missing
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: buildRepoTruthPacket › assembles a self-describing packet across the three slice-1 domains (VHS-REQ-691.1, VHS-REQ-692.1)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: buildRepoTruthPacket › downgrades a sibling domain to available:false when its script yields no JSON (VHS-REQ-692.4)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: buildRepoTruthPacket › fails closed (throws RepoTruthAuthError) when the gh ruleset call is unauthenticated (VHS-REQ-692.3)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: buildRepoTruthPacket › fails closed when gh is not installed (ENOENT) (VHS-REQ-692.3)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run › emits a schema-valid JSON packet in --json mode (VHS-REQ-692.1)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run › emits the JSON Schema without any gh call in --schema mode (VHS-REQ-692.5)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run › exits 2 with an actionable message when it fails closed on auth (VHS-REQ-691.2, VHS-REQ-692.3)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run › renders a text summary by default (VHS-REQ-692.5)
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: runGhJson error propagation (VHS-REQ-692.3) › throws a generic (non-auth) error when gh fails to spawn without ENOENT
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: runGhJson error propagation (VHS-REQ-692.3) › throws a generic (non-auth) error when gh exits nonzero without an auth signature
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: runGhJson error propagation (VHS-REQ-692.3) › throws when gh returns invalid JSON on a successful exit
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: sibling read-model degradation (VHS-REQ-692.4) › degrades coverage to available:false when the node script fails to spawn
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: sibling read-model degradation (VHS-REQ-692.4) › degrades coverage to available:false when the node script emits invalid JSON
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: sibling read-model degradation (VHS-REQ-692.4) › degrades requirement health to available:false when its script yields no JSON
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run rendering across modes and degraded domains (VHS-REQ-692.5) › renders "no merge_queue rule" and unavailable domain lines in text mode
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run rendering across modes and degraded domains (VHS-REQ-692.5) › renders the domain table with available facts in markdown mode
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run rendering across modes and degraded domains (VHS-REQ-692.5) › renders no-queue / unavailable cells in markdown mode when domains are degraded
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run rendering across modes and degraded domains (VHS-REQ-692.5) › reports a generic (non-auth) read-model failure as exit 1
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run --include-provenance across modes (VHS-REQ-692.5) › appends a provenance footer in text mode
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run --include-provenance across modes (VHS-REQ-692.5) › attaches provenance under the schema key in json mode
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run --include-provenance across modes (VHS-REQ-692.5) › appends a provenance footer in markdown mode
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: run --include-provenance across modes (VHS-REQ-692.5) › embeds provenance in schema mode without any gh/node call
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › normalizes a merge_queue rule with a non-string ruleset name and no parameters
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › treats falsy inputs to isAuthFailureText as non-auth
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › passes numeric (non-array) coverage counts straight through
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › falls back to {} when the requirement-health packet has no summary object
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › maps a stale track with no recorded version to a null lastValidatedVersion and skips non-object tracks
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › reports a null current version when package.json is unreadable but the ledger is present
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › leaves authorityComplete undefined when the release packet authority is not an object
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › defaults the sibling read-model repo root to process.cwd() when none is injected
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › defaults the runtime-fidelity repo root to process.cwd() when none is injected
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › stringifies a gh spawn error object that carries no message
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › reports a gh nonzero exit with an empty stderr as a generic failure
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › stringifies a sibling read-model spawn error object that carries no message
- `tests/unit/readRepoTruthScript.test.ts` › readRepoTruth: normalization fallback branches (#2333) › skips ruleset summaries that carry no id when collecting the merge-queue policy
