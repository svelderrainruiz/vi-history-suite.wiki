# TEST-646: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/containerImageCatalog.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-646.

- `tests/unit/containerImageCatalog.test.ts` › resolveLinuxContainerLabviewProfile (VHS-REQ-657) › derives the 2026 Q1 profile: labviewprofull + cli-headless (VHS-REQ-657.1)
- `tests/unit/containerImageCatalog.test.ts` › resolveLinuxContainerLabviewProfile (VHS-REQ-657) › derives the 2025 Q3 profile: plain labview + enable-cicd-env (VHS-REQ-657.2)
- `tests/unit/containerImageCatalog.test.ts` › resolveLinuxContainerLabviewProfile (VHS-REQ-657) › treats a future year as headless-flag based (2027)
- `tests/unit/containerImageCatalog.test.ts` › resolveLinuxContainerLabviewProfile (VHS-REQ-657) › falls back to the LabVIEW 2026 profile when the reference is unparseable (VHS-REQ-657.3)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › keeps the tag model free of VS Code, filesystem, child-process, and network dependencies (VHS-REQ-646.5)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › parses a base quarterly tag (VHS-REQ-646.1)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › parses a patch tag and a linux tag (VHS-REQ-646.1)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › rejects malformed, patch-0, and out-of-grammar tags (VHS-REQ-646.2)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › parses a full namespace-pinned reference and rejects foreign namespaces (VHS-REQ-646.2)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › round-trips parse -> format for every valid tag (VHS-REQ-646.4)
- `tests/unit/containerImageCatalog.test.ts` › containerImageCatalog tag model (VHS-REQ-646) › orders newest-first: year, then quarter, then patch (base is oldest in its group) (VHS-REQ-646.3)
- `tests/unit/containerImageCatalog.test.ts` › published registry discovery (VHS-REQ-647) › filters to platform and year floor, parses, and orders newest-first (VHS-REQ-647.2)
- `tests/unit/containerImageCatalog.test.ts` › published registry discovery (VHS-REQ-647) › degrades to an empty result with a non-fatal note when the fetch throws (VHS-REQ-647.3, VHS-REQ-647.4)
- `tests/unit/containerImageCatalog.test.ts` › published registry discovery (VHS-REQ-647) › honors an explicit minimum year override (VHS-REQ-647.2)
- `tests/unit/containerImageCatalog.test.ts` › local image discovery (VHS-REQ-648) › parses local references for the platform and ignores the rest (VHS-REQ-648.1, VHS-REQ-648.5)
- `tests/unit/containerImageCatalog.test.ts` › local image discovery (VHS-REQ-648) › returns empty with localPresenceUnknown when the lister rejects (Docker engine offline) (VHS-REQ-648.4)
- `tests/unit/containerImageCatalog.test.ts` › local image discovery (VHS-REQ-648) › does not flag localPresenceUnknown when the lister resolves an empty list (no images pulled) (VHS-REQ-648.4)
- `tests/unit/containerImageCatalog.test.ts` › merge availability (VHS-REQ-648) › marks local presence and registry publication and keeps local-only versions (VHS-REQ-648.2)
- `tests/unit/containerImageCatalog.test.ts` › selection resolution (VHS-REQ-649/650) › resolves the default reference when no selection is set (VHS-REQ-650.2)
- `tests/unit/containerImageCatalog.test.ts` › selection resolution (VHS-REQ-649/650) › resolves a valid selection to its reference and annotates availability (VHS-REQ-650.1)
- `tests/unit/containerImageCatalog.test.ts` › selection resolution (VHS-REQ-649/650) › fails closed on an unparseable selection instead of substituting the default
- `tests/unit/containerImageCatalog.test.ts` › selection resolution (VHS-REQ-649/650) › fails closed when the selection targets the wrong platform
- `tests/unit/containerImageCatalog.test.ts` › detectContainerImageVersionPlatformConflict (VHS-REQ-650) › flags a selection whose platform differs from the confirmed active platform (VHS-REQ-650.5)
- `tests/unit/containerImageCatalog.test.ts` › detectContainerImageVersionPlatformConflict (VHS-REQ-650) › returns undefined when the selection matches the active platform
- `tests/unit/containerImageCatalog.test.ts` › detectContainerImageVersionPlatformConflict (VHS-REQ-650) › returns undefined when the active platform is not confirmed (VHS-REQ-650.6)
- `tests/unit/containerImageCatalog.test.ts` › detectContainerImageVersionPlatformConflict (VHS-REQ-650) › returns undefined for an empty or unparseable selection
