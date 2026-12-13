# TEST-675: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viPreviewCacheHealth.test.ts tests/unit/viPreviewCacheHealthCli.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-675.

- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › classifies cached, stale, missing, and failed VIs against the manifest and cache dir (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › reports orphaned cache keys not referenced by the manifest (VHS-REQ-675.2)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › reports manifest VIs no longer present in the workspace as removed (VHS-REQ-675.2)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › is healthy only when every workspace VI is cached and none failed (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › treats every workspace VI as missing when no manifest is supplied (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › normalizes separators, de-duplicates, and sorts workspace paths
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › reports 100% coverage for an empty workspace but is not healthy
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › classifies a blocked manifest outcome as failed (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › reports a failed entry whose cache key is still present as cacheFilePresent (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › deduplicates and sorts duplicate workspace VI paths (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › treats a rendered manifest entry with no key as an uncovered stale entry (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › sorts multiple orphaned cache keys and removed VI paths deterministically (VHS-REQ-675.2)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › sorts reverse-ordered workspace paths into ascending order (VHS-REQ-675.1)
- `tests/unit/viPreviewCacheHealth.test.ts` › buildViPreviewCacheHealth (VHS-REQ-675) › sorts shuffled orphaned cache keys and removed VI paths ascending (VHS-REQ-675.2)
- `tests/unit/viPreviewCacheHealthCli.test.ts` › parseArgs (VHS-REQ-675.3) › parses the health CLI flags
- `tests/unit/viPreviewCacheHealthCli.test.ts` › runViPreviewCacheHealth (VHS-REQ-675.3) › gathers workspace VIs, cache keys, and the manifest and builds the report
- `tests/unit/viPreviewCacheHealthCli.test.ts` › runViPreviewCacheHealth (VHS-REQ-675.3) › does not read a manifest when none was requested
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health CLI main (VHS-REQ-675.3) › fails closed with a remedy when --cache-dir is absent
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health CLI main (VHS-REQ-675.3) › exits 0 by default even when coverage is incomplete
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health CLI main (VHS-REQ-675.3) › exits 1 under --strict when the cache is not fully healthy
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health CLI main (VHS-REQ-675.3) › exits 0 under --strict when the cache is fully healthy
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health CLI main (VHS-REQ-675.3) › retains the report through a path-safe --output
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › enumerates workspace VIs, lists cache keys, and parses the manifest from disk
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › treats a missing or unparseable manifest as no manifest
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › returns empty cache keys when the cache directory is unreadable
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › main writes the report to disk via the default path-safe writer and prints a summary
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › main default writer rejects an absolute --output path
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › main default writer rejects a parent-escaping --output path
- `tests/unit/viPreviewCacheHealthCli.test.ts` › preview-cache-health default node deps over a real filesystem (VHS-REQ-675.3) › main prints JSON on stdout under --json with the default runner
