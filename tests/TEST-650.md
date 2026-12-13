# TEST-650: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonRuntimeLocator.test.ts tests/unit/comparisonRuntimeDoctor.test.ts tests/unit/comparisonReportAction.test.ts tests/unit/openViHistoryCommand.test.ts tests/unit/pickContainerImageVersionCommand.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-650.

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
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
