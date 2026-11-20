# TEST-672: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viPreviewCacheBundle.test.ts tests/unit/viPreviewCacheBundleCli.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-672.

- `tests/unit/viPreviewCacheBundle.test.ts` › computeBundleIntegrity (VHS-REQ-672.1) › is the sha256 of the document bytes
- `tests/unit/viPreviewCacheBundle.test.ts` › buildViPreviewCacheBundleManifest (VHS-REQ-672.1) › builds a self-describing, sorted, integrity-bearing manifest
- `tests/unit/viPreviewCacheBundle.test.ts` › buildViPreviewCacheBundleManifest (VHS-REQ-672.1) › drops invalid keys and collapses duplicates, merging their VI paths
- `tests/unit/viPreviewCacheBundle.test.ts` › buildViPreviewCacheBundleManifest (VHS-REQ-672.1) › records provenance when supplied
- `tests/unit/viPreviewCacheBundle.test.ts` › buildViPreviewCacheBundleManifest (VHS-REQ-672.1) › normalizes backslash VI paths to forward slashes
- `tests/unit/viPreviewCacheBundle.test.ts` › verifyViPreviewCacheBundle (VHS-REQ-672.2) › passes when every document matches its integrity digest
- `tests/unit/viPreviewCacheBundle.test.ts` › verifyViPreviewCacheBundle (VHS-REQ-672.2) › fails on a tampered document
- `tests/unit/viPreviewCacheBundle.test.ts` › verifyViPreviewCacheBundle (VHS-REQ-672.2) › fails on a missing document
- `tests/unit/viPreviewCacheBundle.test.ts` › planViPreviewCacheBundleImport (VHS-REQ-672.3) › adds absent keys, skips present ones, and rejects integrity mismatches (lossless merge)
- `tests/unit/viPreviewCacheBundle.test.ts` › planViPreviewCacheBundleImport (VHS-REQ-672.3) › rejects an entry whose document is missing from the bundle
- `tests/unit/viPreviewCacheBundle.test.ts` › buildViPreviewCacheBundleManifest viPaths ordering (VHS-REQ-672.1) › sorts several out-of-order viPaths for one document deterministically
- `tests/unit/viPreviewCacheBundleCli.test.ts` › parseArgs (VHS-REQ-672.4) › parses the bundle subcommand and flags
- `tests/unit/viPreviewCacheBundleCli.test.ts` › parseArgs (VHS-REQ-672.4) › parses the unbundle subcommand and target
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache bundle round-trip over a real filesystem (VHS-REQ-672.4) › exports a cache directory to a bundle and reimports it into a fresh cache
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache bundle round-trip over a real filesystem (VHS-REQ-672.4) › skips already-present keys on reimport (lossless merge)
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache bundle round-trip over a real filesystem (VHS-REQ-672.4) › fails import with integrity-failed when a bundle document is tampered
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache bundle round-trip over a real filesystem (VHS-REQ-672.4) › fails import with bundle-not-found when the manifest is absent
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle CLI main (VHS-REQ-672.4) › requires --cache-dir and --bundle-dir for bundle
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle CLI main (VHS-REQ-672.4) › requires --bundle-dir and --into for unbundle
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle CLI main (VHS-REQ-672.4) › returns 2 with usage for an unknown command
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle CLI main (VHS-REQ-672.4) › bundles then unbundles through main over the real filesystem
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle CLI main (VHS-REQ-672.4) › exits 1 when unbundle fails
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle parseArgs, warm-manifest, and malformed-bundle edges (VHS-REQ-672.4) › defaults a trailing value-flag to an empty string
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle parseArgs, warm-manifest, and malformed-bundle edges (VHS-REQ-672.4) › ignores a missing or entry-less warm manifest when annotating VI paths
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle parseArgs, warm-manifest, and malformed-bundle edges (VHS-REQ-672.4) › merges repeated VI paths for one key and skips non-string manifest fields
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle parseArgs, warm-manifest, and malformed-bundle edges (VHS-REQ-672.4) › reports bundle-not-found for a manifest that is invalid JSON or has non-array entries
- `tests/unit/viPreviewCacheBundleCli.test.ts` › preview-cache-bundle parseArgs, warm-manifest, and malformed-bundle edges (VHS-REQ-672.4) › emits human-readable bundle output and JSON unbundle output through main
