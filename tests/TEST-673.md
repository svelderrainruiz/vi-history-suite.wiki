# TEST-673: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viPreviewCacheExchange.test.ts tests/unit/viPreviewCacheExchangeCli.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-673.

- `tests/unit/viPreviewCacheExchange.test.ts` › computeBundleContentDigest / deriveExchangeReleaseTag (VHS-REQ-673.1) › is order-independent over the bundle entries
- `tests/unit/viPreviewCacheExchange.test.ts` › computeBundleContentDigest / deriveExchangeReleaseTag (VHS-REQ-673.1) › changes when a document integrity digest changes
- `tests/unit/viPreviewCacheExchange.test.ts` › computeBundleContentDigest / deriveExchangeReleaseTag (VHS-REQ-673.1) › derives a preview-cache-<12hex> tag
- `tests/unit/viPreviewCacheExchange.test.ts` › planExchangePublish (VHS-REQ-673.1) › publishes a new bundle
- `tests/unit/viPreviewCacheExchange.test.ts` › planExchangePublish (VHS-REQ-673.1) › skips a bundle whose content-addressed tag is already published (idempotent)
- `tests/unit/viPreviewCacheExchange.test.ts` › planExchangePublish (VHS-REQ-673.1) › skips an empty bundle
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › selects an explicit tag when given
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › selects the most recent preview-cache release by default (ignoring non-cache tags)
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › returns undefined when nothing matches
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › breaks a createdAt tie deterministically by tag (higher tag first)
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › treats missing createdAt as the oldest and still applies the tag tie-break
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › ranks a release with a createdAt above one missing createdAt
- `tests/unit/viPreviewCacheExchange.test.ts` › selectExchangeReleaseToFetch (VHS-REQ-673.2) › ranks a shuffled multi-release set with a createdAt tie (both comparator directions)
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › parseArgs (VHS-REQ-673.3) › parses publish and fetch subcommands
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache exchange publish/fetch round-trip (VHS-REQ-673.4) › publishes a bundle then fetches and merges it into a fresh cache
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache exchange publish/fetch round-trip (VHS-REQ-673.4) › is idempotent: re-publishing the same content skips the existing release
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache exchange publish/fetch round-trip (VHS-REQ-673.4) › fails publish with bundle-not-found when the bundle directory has no manifest
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache exchange publish/fetch round-trip (VHS-REQ-673.4) › fails fetch with no-release-found when nothing is published
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps default adapter (VHS-REQ-673.4) › round-trips a directory through real tar pack/extract and the fs helpers
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps default adapter (VHS-REQ-673.4) › creates and removes a temp directory
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps default adapter (VHS-REQ-673.4) › listReleases returns an array even when gh cannot resolve a repo context
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange CLI main (VHS-REQ-673.3) › requires --bundle-dir for publish
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange CLI main (VHS-REQ-673.3) › requires --into for fetch
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange CLI main (VHS-REQ-673.3) › returns 2 with usage for an unknown command
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange CLI main (VHS-REQ-673.3) › exits 0 on a successful publish and 1 on failure
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange CLI main (VHS-REQ-673.3) › exits 0 on a successful fetch and 1 on failure
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › publish returns bundle-not-found when the manifest entries are not an array
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › fetch returns archive-missing when the archive cannot be extracted
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › fetch surfaces the bundle import failure reason for an invalid extracted bundle
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › fetch swallows a workspace cleanup failure in the finally block
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › main publish --json prints the serialized publish result
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › main fetch --json prints the serialized fetch result
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › preview-cache-exchange edge branches (VHS-REQ-673.4) › main publish non-json success tolerates a result with no plan (defensive optional chain)
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps GitHub adapter with a canned process runner (VHS-REQ-673.4) › listReleases parses gh JSON, keeps tagged entries and drops untagged ones
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps GitHub adapter with a canned process runner (VHS-REQ-673.4) › listReleases returns [] when gh exits non-zero
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps GitHub adapter with a canned process runner (VHS-REQ-673.4) › listReleases returns [] when gh emits non-JSON output
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps GitHub adapter with a canned process runner (VHS-REQ-673.4) › createRelease shells gh release create with assets, title, notes and prerelease
- `tests/unit/viPreviewCacheExchangeCli.test.ts` › nodeExchangeDeps GitHub adapter with a canned process runner (VHS-REQ-673.4) › downloadRelease shells gh release download into the destination directory
