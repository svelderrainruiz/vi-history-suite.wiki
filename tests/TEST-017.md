# TEST-017

## Stimulus

Member commit: vi-history-suite `645ae2add8ff8495ab9852cbc8a59917b87c2e8d`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viHistoryModel.test.ts tests/unit/historyPanelRendering.test.ts tests/unit/runtimeReportPanel.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-017.

- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › evaluates tracked VI eligibility with bounded commit proof (VHS-REQ-006.3, VHS-REQ-635.1, VHS-REQ-008.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › fails eligibility closed when signature or commit proof is insufficient (VHS-REQ-006.2, VHS-REQ-006.3)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › makes a single-commit VI eligible when it has uncommitted working-tree changes (VHS-REQ-641.1)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › probes working-tree status and exposes it for a two-commit VI with uncommitted changes (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › exposes working-tree state on the view model when the file is dirty (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › omits working-tree state when the file is clean (VHS-REQ-641)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › loads factual history model content with previous-hash links and full-history decision
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records capped truncation facts when the configured history window is smaller than total history
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › keeps history loading bounded when total count cannot be resolved
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › resolves the repository root via git when no repoRoot option is provided (VHS-REQ-635)
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › returns an empty commit list without querying entries when the file has zero commits
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped fallback decision when total count is unknown under capped mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the auto truncated decision when loaded commits are fewer than total under auto mode
- `tests/unit/viHistoryModel.test.ts` › viHistoryModel direct history facts › records the capped full-history decision when loaded commits equal total under capped mode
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
- `tests/unit/runtimeReportPanel.test.ts` › VI Preview toggle (VHS-REQ-659) › hides the VI Preview toggle when Docker is not the effective runtime
- `tests/unit/runtimeReportPanel.test.ts` › VI Preview toggle (VHS-REQ-659) › renders the VI Preview toggle checked when enabled on Docker
- `tests/unit/runtimeReportPanel.test.ts` › VI Preview toggle (VHS-REQ-659) › renders the VI Preview toggle unchecked when disabled on Docker
- `tests/unit/runtimeReportPanel.test.ts` › REPORT_OPTION_DESCRIPTORS (VHS-REQ-645.2) › maps the five difference filters to their ignore settings and CLI flags
- `tests/unit/runtimeReportPanel.test.ts` › deriveReportIncludeFlags (VHS-REQ-645.5) › treats an absent or false ignore flag as included (checked)
- `tests/unit/runtimeReportPanel.test.ts` › deriveReportIncludeFlags (VHS-REQ-645.5) › inverts a true ignore flag to a deselected (unchecked) include flag
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders the title, active provider, and the selected provider marker
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › hides the container section when it is not visible (VHS-REQ-651.4)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › shows the container section with a discover affordance when visible (VHS-REQ-651.1)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders discovered container versions as a select with the current tag selected (VHS-REQ-651.1)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › escapes panel values and neutralizes inline script boundaries (VHS-REQ-017.6)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › reflects the include flags as checkbox state (deselected = unchecked) (VHS-REQ-645.5)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders the fixed single-file format note and no format selector (VHS-REQ-645.5, #545)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › renders only an untrusted banner without interactive sections when untrusted
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml (VHS-REQ-620 / VHS-REQ-645) › surfaces a no-detection banner when detection has not completed (VHS-REQ-620.5)
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml advanced runtime section (VHS-REQ-620.8) › renders the CLI connect-timeout number input with the current value and bounds
- `tests/unit/runtimeReportPanel.test.ts` › renderRuntimeReportPanelHtml advanced runtime section (VHS-REQ-620.8) › reflects the current persisted timeout value in the input

Not verified here: `tests/integration/suite/extensionHost.test.ts`: it needs a VS Code extension host, which the evidence does not run.
