# TEST-644: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportPacket.test.ts tests/unit/comparisonReportAction.test.ts tests/unit/comparisonReportExport.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-644.

- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/comparisonReportExport.test.ts` › buildComparisonReportExportDirectoryName › slugifies the report title and appends a filesystem-safe timestamp
- `tests/unit/comparisonReportExport.test.ts` › buildComparisonReportExportDirectoryName › falls back to a default slug when the title has no alphanumeric characters
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › explains a preflight block with the underlying detail
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › explains a runtime block with the underlying detail
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › explains a runtime failure with the underlying detail
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › explains a non-Windows / unavailable runtime without a detail clause
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › explains a not-run comparison
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › explains a generated report that vanished from disk
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › falls back to a generic reason when no status context is present
- `tests/unit/comparisonReportExport.test.ts` › describeMissingGraphicsReportReason › omits the parenthetical detail clause when no underlying reason is retained
- `tests/unit/comparisonReportExport.test.ts` › resolveComparisonReportExportPlan › prefers the generated report with its assets directory when both exist (VHS-REQ-626.2)
- `tests/unit/comparisonReportExport.test.ts` › resolveComparisonReportExportPlan › omits the assets directory when only the generated report HTML exists
- `tests/unit/comparisonReportExport.test.ts` › resolveComparisonReportExportPlan › falls back to the packet when the generated report flag is set but the file is missing
- `tests/unit/comparisonReportExport.test.ts` › resolveComparisonReportExportPlan › uses the packet when no generated report was produced
- `tests/unit/comparisonReportExport.test.ts` › resolveComparisonReportExportPlan › returns undefined when neither artifact exists on disk
- `tests/unit/comparisonReportExport.test.ts` › exportComparisonReportBundle › copies the report HTML and its assets directory preserving original names (VHS-REQ-626.2)
- `tests/unit/comparisonReportExport.test.ts` › exportComparisonReportBundle › copies only the HTML when the plan has no assets directory
- `tests/unit/comparisonReportExport.test.ts` › exportComparisonReportBundle › exports a self-contained single-file report as the HTML alone (VHS-REQ-640, VHS-REQ-626.2)
- `tests/unit/comparisonReportExport.test.ts` › exportComparisonReportBundle › embeds the revision context into the exported generated report without mutating the source (multi-file) (VHS-REQ-626.3, VHS-REQ-644.2)
- `tests/unit/comparisonReportExport.test.ts` › exportComparisonReportBundle › embeds the revision context into a self-contained single-file report (VHS-REQ-640)
- `tests/unit/comparisonReportExport.test.ts` › exportComparisonReportBundle › copies the packet export verbatim without injecting context (it already renders the cards)
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › warns and returns when there is no active comparison report
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › warns and returns when the source artifacts are missing on disk
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › returns cancelled when the destination dialog is dismissed
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › exports the bundle into timestamped folders under the chosen directory without overwriting prior exports (VHS-REQ-626.5)
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › opens the exported HTML in the browser when the user selects that action (VHS-REQ-626.6)
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › reveals the exported HTML in the OS file manager when requested (VHS-REQ-626.6)
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › surfaces an error message and export-failed outcome when the copy throws
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › does not prompt when a generated graphics report is available
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › confirms with a modal reason before falling back to the evidence packet (VHS-REQ-626.4)
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › cancels without picking a folder when the packet confirmation is declined (VHS-REQ-626.4)
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › uses the default filesystem existence check when no pathExists dependency is injected
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › seeds the open dialog with the default destination directory when provided
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › returns cancelled with the graphics-unavailable reason when the folder dialog is dismissed after confirming the packet
- `tests/unit/comparisonReportExport.test.ts` › runComparisonReportExport › stamps the export directory with the default clock when no now dependency is injected
- `tests/unit/comparisonReportExport.test.ts` › ComparisonReportExportRegistry › tracks the source of the active panel on registration
- `tests/unit/comparisonReportExport.test.ts` › ComparisonReportExportRegistry › does not adopt a panel that registers while inactive
- `tests/unit/comparisonReportExport.test.ts` › ComparisonReportExportRegistry › switches the active source as panels gain and lose focus
- `tests/unit/comparisonReportExport.test.ts` › ComparisonReportExportRegistry › clears the active source when the active panel is disposed
- `tests/unit/comparisonReportExport.test.ts` › ComparisonReportExportRegistry › ignores a view-state change on a panel that is not the active source
- `tests/unit/comparisonReportExport.test.ts` › ComparisonReportExportRegistry › ignores disposal of a panel that is not the active source
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › injects the context style into <head> and the markup at the start of <body>
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › escapes HTML and preserves a multi-line commit body
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › renders the not-retained fallback when revision metadata is absent
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › renders the empty-body fallback for a retained revision with no body
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › wraps content that has no <head> or <body> tags
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › inserts a commit subject/body containing $-sequences literally (no replacement-pattern corruption)
- `tests/unit/comparisonReportExport.test.ts` › injectRevisionContextIntoExportedReportHtml › injects context into a report that has a <head> but no <body> tag
