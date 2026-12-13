# TEST-698: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/renderControlPlaneDigestScript.test.ts tests/unit/controlPlaneLoopWorkflow.test.ts tests/unit/controlPlaneApplyScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-698.

- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › renders the sticky marker and an in-sync board section when there is no drift
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › lists each board drift update and counts them
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › renders gate health, open work, and debt sections when present
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › omits optional sections that are absent
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › renders release-state and supply-chain sections when present
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › renders the real-runtime fidelity section with stale tracks
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: buildControlPlaneDigest (VHS-REQ-698.1) › tolerates a non-object signals argument
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: collectControlPlaneSignals (VHS-REQ-698.1) › collects board drift via the injected board-sync plan and never writes
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: collectControlPlaneSignals (VHS-REQ-698.1) › includes optional sections only when their collectors are provided
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: collectControlPlaneSignals (VHS-REQ-698.1) › degrades the board section on a board-read failure but keeps the other sections
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: collectControlPlaneSignals (VHS-REQ-698.1) › renders a clear board-unavailable line rather than a false in-sync claim
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: collectControlPlaneSignals (VHS-REQ-698.1) › still fails closed on the board read when explicitly requested
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › derives gate health from ADR/requirement/coverage domains
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › marks a gate failing with detail when a domain is unhealthy
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › omits gate health entirely when no domain is available
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › derives open work with the blocked count, undefined when the domain is unavailable
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › derives debt from coverage + requirement attention, undefined when neither present
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › derives release state, undefined when the domain is unavailable
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › derives supply chain, undefined when the domain is unavailable
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model section mappers (VHS-REQ-698.1) › derives runtime fidelity, undefined when the domain is unavailable
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model-driven collector (VHS-REQ-698.1) › populates all rich sections from an injected read-model packet
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model-driven collector (VHS-REQ-698.1) › builds the packet via an injected builder and degrades on a builder error
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: read-model-driven collector (VHS-REQ-698.1) › an explicit collector overrides the read-model-derived section
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: additional branch coverage (#2331) › derives an unhealthy requirement gate with and without a status string
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: additional branch coverage (#2331) › renders an unknown ADR violation count as "?" when it is absent
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: additional branch coverage (#2331) › resolves domains nested under a .domains envelope
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: additional branch coverage (#2331) › renders a failing gate with the generic "failing" label when no detail is given
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: additional branch coverage (#2331) › renders the all-fresh runtime-fidelity section
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: additional branch coverage (#2331) › renders open work with no blocked count and no queue depth
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › falls back to "unknown" for a non-string release stage and status
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › falls back to "unknown" for a non-string supply-chain status
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › falls back to an empty stale-tracks array when the domain field is not an array
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › renders an incomplete publish authority when authorityComplete is false
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › renders the debt header while omitting both bullets when neither field is present
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › uses explicit release/supply/runtime collectors over the read-model packet
- `tests/unit/renderControlPlaneDigestScript.test.ts` › renderControlPlaneDigest: fallback branch coverage (#2333) › omits release/supply/runtime sections when neither a collector nor a packet is provided
- `tests/unit/controlPlaneLoopWorkflow.test.ts` › Control-plane loop workflow (VHS-REQ-698) › is board-read-only in its own token scope with least-privilege permissions (VHS-REQ-698.2)
- `tests/unit/controlPlaneLoopWorkflow.test.ts` › Control-plane loop workflow (VHS-REQ-698) › gates the Tier-1 apply step on the provisioned Projects secret (VHS-REQ-698.3)
- `tests/unit/controlPlaneLoopWorkflow.test.ts` › Control-plane loop workflow (VHS-REQ-698) › runs on manual dispatch only, never on push or schedule (VHS-REQ-698.2)
- `tests/unit/controlPlaneLoopWorkflow.test.ts` › Control-plane loop workflow (VHS-REQ-698) › renders the digest with a live token then upserts the sticky issue (VHS-REQ-698.1)
- `tests/unit/controlPlaneLoopWorkflow.test.ts` › Control-plane loop workflow (VHS-REQ-698) › upserts a single sticky issue via the marker rather than posting duplicates (VHS-REQ-698.1)
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: resolveFieldTarget (VHS-REQ-698.3) › resolves the two Tier-1 targets
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: resolveFieldTarget (VHS-REQ-698.3) › returns null for any field/value Tier-1 may not set
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: createGhFieldUpdater (VHS-REQ-698.3) › invokes gh project item-edit with the mapped field/option ids
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: createGhFieldUpdater (VHS-REQ-698.3) › refuses to apply an unsupported update (Tier-1 boundary)
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: runControlPlaneApply (VHS-REQ-698.3) › does nothing when the write path is disabled
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: runControlPlaneApply (VHS-REQ-698.3) › applies verified Done/Proven updates when enabled and logs them
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: runControlPlaneApply (VHS-REQ-698.3) › does not infer state for unverified items
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: createGhFieldUpdater gh boundary errors (VHS-REQ-698.3) › wraps a gh spawn error as a BoardSyncAuthError
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: createGhFieldUpdater gh boundary errors (VHS-REQ-698.3) › wraps a nonzero gh exit (with stderr) as a BoardSyncAuthError
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: createGhFieldUpdater gh boundary errors (VHS-REQ-698.3) › falls back to "unknown error" when a nonzero gh exit has no stderr
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: main CLI reporter (VHS-REQ-698.3) › prints a no-writes line and exits 0 when nothing executed
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: main CLI reporter (VHS-REQ-698.3) › prints an applied summary and exits 0 when writes executed
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: main CLI reporter (VHS-REQ-698.3) › prints the error on stderr and exits 1 when the runner throws
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: main CLI reporter (VHS-REQ-698.3) › stringifies a non-Error throw when reporting the failure
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: main CLI reporter (VHS-REQ-698.3) › falls back to the real apply runner (disabled config) when none is injected
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: main CLI reporter (VHS-REQ-698.3) › falls back to process.stdout / process.stderr when streams are not injected
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: default boundary fallbacks (#2333) › resolves its own write config and the default gh-backed readers from injected boundaries
- `tests/unit/controlPlaneApplyScript.test.ts` › controlPlaneApply: default boundary fallbacks (#2333) › treats a disabled loaded config as a clean no-op (no gh writes)
