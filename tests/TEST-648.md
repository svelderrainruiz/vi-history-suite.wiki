# TEST-648: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/containerImageCatalog.test.ts tests/unit/pickContainerImageVersionCommand.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-648.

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
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › emits newest-first version entries with presence annotations and a trailing clear option (VHS-REQ-649.2)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › marks the current selection with a check glyph (VHS-REQ-649.2)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › labels non-local images "local presence unknown" when the Docker engine is offline (VHS-REQ-649.3)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › returns no items when nothing is discovered and there is no current selection
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › still offers a clear option when a selection persists but nothing was discovered
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › flags a stale cross-platform selection with a leading warning clear row (VHS-REQ-650.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › surfaces the stale warning clear row even when nothing is discovered (VHS-REQ-650.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › does not flag a selection that matches the active platform (VHS-REQ-650.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › buildContainerImageVersionItems (VHS-REQ-649) › does not flag any selection when the active platform is unknown (VHS-REQ-650.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › applyContainerImageVersionSelection (VHS-REQ-649) › persists the chosen tag to the Global target (VHS-REQ-649.4, VHS-REQ-651.2)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › applyContainerImageVersionSelection (VHS-REQ-649) › clears the setting (undefined) for a clear pick (VHS-REQ-649.4, VHS-REQ-651.2)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › discoverAvailableContainerImageVersions (VHS-REQ-647/648) › merges published and local discovery and collects degradation notes (VHS-REQ-648.2)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › discoverAvailableContainerImageVersions (VHS-REQ-647/648) › degrades to local-only with a note when the registry fetch fails (VHS-REQ-647.3, VHS-REQ-648.3)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › discoverAvailableContainerImageVersions (VHS-REQ-647/648) › flags localPresenceUnknown when the local lister rejects (Docker engine offline) (VHS-REQ-648.4, VHS-REQ-649.3)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › discoverAvailableContainerImageVersions (VHS-REQ-647/648) › does not flag localPresenceUnknown when local discovery succeeds (VHS-REQ-648.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › runs published discovery lazily on picker command execution, not registration (VHS-REQ-647.1)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › blocks execution outside trusted workspaces (VHS-REQ-649.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › warns when no versions are discovered (VHS-REQ-649.5)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › persists the picked version and surfaces a confirmation toast (VHS-REQ-649.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › lists images for the probed Docker daemon mode, not just the host OS (VHS-REQ-649.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › filters unparseable and wrong-platform versions before persistence (VHS-REQ-650.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › skips the daemon probe when an explicit platform override is provided (VHS-REQ-649.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › does not flag a persisted selection when the daemon probe is inconclusive (VHS-REQ-650.6)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › registerPickContainerImageVersionCommand (VHS-REQ-649) › clears the selection and surfaces the clear toast (VHS-REQ-649.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultListLocalImages (VHS-REQ-648/649) › parses trimmed, newline-delimited image references on a successful run (VHS-REQ-648.1, VHS-REQ-648.5)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultListLocalImages (VHS-REQ-648/649) › resolves an empty list when the Docker CLI is absent (spawn error) (VHS-REQ-648.3, VHS-REQ-648.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultListLocalImages (VHS-REQ-648/649) › rejects on a non-zero exit so local presence is reported unknown, never empty (VHS-REQ-648.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultListLocalImages (VHS-REQ-648/649) › rejects when spawn throws synchronously
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultListLocalImages (VHS-REQ-648/649) › settles once and ignores late events after resolving
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultFetchPublishedTags (VHS-REQ-647) › returns an empty list without any request for a non-pinned repository
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultFetchPublishedTags (VHS-REQ-647) › requests only pinned anonymous HTTPS tag pages with bounded page size and page count (VHS-REQ-647.1)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultFetchPublishedTags (VHS-REQ-647) › collects string tag names across pages, following the next link (VHS-REQ-647.4)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultFetchPublishedTags (VHS-REQ-647) › stops with the tags gathered so far when a page request fails (VHS-REQ-647.3)
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultFetchPublishedTags (VHS-REQ-647) › tolerates a payload whose results field is not an array
- `tests/unit/pickContainerImageVersionCommand.test.ts` › defaultFetchPublishedTags (VHS-REQ-647) › stops at the bounded page cap even if the registry keeps advertising more
- `tests/unit/pickContainerImageVersionCommand.test.ts` › createHttpsGetJson (VHS-REQ-647) › resolves parsed JSON on a 200 response
- `tests/unit/pickContainerImageVersionCommand.test.ts` › createHttpsGetJson (VHS-REQ-647) › rejects on a non-2xx status
- `tests/unit/pickContainerImageVersionCommand.test.ts` › createHttpsGetJson (VHS-REQ-647) › rejects when the body is not valid JSON
- `tests/unit/pickContainerImageVersionCommand.test.ts` › createHttpsGetJson (VHS-REQ-647) › destroys the request when the body exceeds the size cap
- `tests/unit/pickContainerImageVersionCommand.test.ts` › createHttpsGetJson (VHS-REQ-647) › rejects on a request timeout
- `tests/unit/pickContainerImageVersionCommand.test.ts` › createHttpsGetJson (VHS-REQ-647) › rejects when the request emits an error
