# TEST-714: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/lvkitViScanModel.test.ts tests/unit/lvkitViScanProvider.test.ts tests/unit/lvkitViScanRealIntegration.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-714.

- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › builds a schema-tagged envelope with the fixed schema id and version
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › preserves metadata and normalizes the viPath to POSIX separators
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › trims surrounding whitespace from envelope string fields (VHS-REQ-714.2)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › sorts modules deterministically by relativePath and normalizes separators
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › captures generated python verbatim
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › normalizes generated-Python CRLF line endings to LF for cross-OS parity (VHS-REQ-714)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › identifies the primary module by the VI name slug
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › matches a primary module emitted as an unresolved .error.py stub
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › returns null primaryModule when no generated file matches the VI slug
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › counts error and resolved modules
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › populates resolutionCounts from the module set (#2376 provenance)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › surfaces an inline primitive-raise placeholder that errorModuleCount misses (#2376)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › is deterministic for identical input
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on empty viPath
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on empty contentSignature
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on empty runtime
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a non-string viPath
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a non-ISO generatedAt
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › rejects a parseable-but-non-ISO generatedAt (e.g. "July 24, 2026")
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › rejects an impossible calendar date that Date.parse would roll over (Feb 31)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › accepts a valid ISO-8601 instant with a timezone offset
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on an unknown lvkitSource
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on empty modules (lvkit generate produced no files)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a non-array modules value
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a module missing its relativePath
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a module with non-string python
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on duplicate module relativePath (after separator normalization)
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a null or non-object input
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › fails closed on a null module entry
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › returns a null primaryModule when the VI name has no usable slug
- `tests/unit/lvkitViScanModel.test.ts` › buildLvkitViScanEnvelope (VHS-REQ-714.1, VHS-REQ-714.2) › captures a generated file that does not end in .py verbatim
- `tests/unit/lvkitViScanModel.test.ts` › deriveViNameSlug (VHS-REQ-714) › maps spaces to single underscores and lower-cases
- `tests/unit/lvkitViScanModel.test.ts` › deriveViNameSlug (VHS-REQ-714) › removes non-alphanumeric characters without inserting underscores
- `tests/unit/lvkitViScanModel.test.ts` › deriveViNameSlug (VHS-REQ-714) › collapses repeated whitespace and trims underscores
- `tests/unit/lvkitViScanModel.test.ts` › deriveViNameSlug (VHS-REQ-714) › returns an empty slug for a name with no usable characters
- `tests/unit/lvkitViScanModel.test.ts` › isIsoTimestamp (VHS-REQ-714) › accepts a canonical ISO-8601 instant (UTC and with an offset)
- `tests/unit/lvkitViScanModel.test.ts` › isIsoTimestamp (VHS-REQ-714) › rejects a non-ISO or unparseable string
- `tests/unit/lvkitViScanModel.test.ts` › isIsoTimestamp (VHS-REQ-714) › rejects an impossible calendar instant Date.parse would roll over
- `tests/unit/lvkitViScanModel.test.ts` › isIsoTimestamp (VHS-REQ-714) › rejects a non-string value
- `tests/unit/lvkitViScanModel.test.ts` › classifyModuleResolution (#2376 provenance) › classifies a clean module as resolved
- `tests/unit/lvkitViScanModel.test.ts` › classifyModuleResolution (#2376 provenance) › classifies an inline PrimitiveResolutionNeeded placeholder as unresolved-primitive (NOT .error.py)
- `tests/unit/lvkitViScanModel.test.ts` › classifyModuleResolution (#2376 provenance) › does not false-positive on the import line alone (no raise statement)
- `tests/unit/lvkitViScanModel.test.ts` › classifyModuleResolution (#2376 provenance) › classifies an inline VILibResolutionNeeded placeholder as unresolved-vilib
- `tests/unit/lvkitViScanModel.test.ts` › classifyModuleResolution (#2376 provenance) › classifies a .error.py file as error-stub even if it also carries a raise
- `tests/unit/lvkitViScanModel.test.ts` › summarizeModuleResolutions (#2376 provenance) › tallies each resolution kind and the counts sum to the module count
- `tests/unit/lvkitViScanModel.test.ts` › summarizeModuleResolutions (#2376 provenance) › returns all-zero-but-typed for an empty module list
- `tests/unit/lvkitViScanModel.test.ts` › summarizeModuleResolutions (#2376 provenance) › exposes the full resolution vocabulary
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns blocked-runtime when lvkit is not available
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns blocked-preflight when the relativePath escapes the repository root
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns blocked-preflight when the runtime label is empty
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns blocked-preflight when the VI bytes cannot be read
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns failed when lvkit exits non-zero, and still cleans up the workspace
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns failed when the generated output cannot be read
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns failed when lvkit produced an empty tree (envelope fails closed)
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › completes with a populated envelope on success
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › signs the VI content with a sha256 signature by default
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › invokes lvkit generate as a single-VI, LabVIEW-free, isolated run
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › omits --placeholder-on-unresolved by default and includes it when opted in (#2373)
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › passes a caller projectRoot to lvkit --project-root when set, else an isolated temp store (#2374)
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › removes the temporary workspace on the success path
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › returns blocked-preflight when the runtime is not a string
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › describes a non-Error rejection from the VI reader
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › describes a non-Error rejection from the generated-module reader
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › converts a temporary-workspace failure into a typed failed result
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › serializes the lvkit subprocess on the shared local-runtime lock (VHS-REQ-669)
- `tests/unit/lvkitViScanProvider.test.ts` › createLvkitViScanProvider (VHS-REQ-714.3) › releases the shared lock even when lvkit exits non-zero (VHS-REQ-669)
- `tests/unit/lvkitViScanRealIntegration.test.ts` › createLvkitViScanProvider real lvkit (VHS-REQ-714.3) › scans a real VI into a verbatim, schema-tagged envelope without polluting the repo
- `tests/unit/lvkitViScanRealIntegration.test.ts` › createLvkitViScanProvider real lvkit (VHS-REQ-714.3) › is deterministic: two real runs yield byte-identical generated modules
