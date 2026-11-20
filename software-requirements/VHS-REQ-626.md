# VHS-REQ-626: Comparison Report Export For External Viewing

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

The extension shall let users export an open comparison report,
together with its graphics dependency folder, to a user-chosen accessible
location for viewing in an external browser.

## Acceptance Criteria

- An export action is available from the comparison-report panel title bar
  while a comparison-report webview panel is the active panel.
- The export prefers the LabVIEW-generated graphics report. A self-contained
  single-file report ([[VHS-REQ-640]]) is exported as the HTML file alone; a
  retained multi-file report also copies its sibling assets directory so
  relative image links keep resolving when the exported HTML is opened in an
  external browser.
- The exported LabVIEW-generated graphics report embeds the same revision
  context block shown in the in-panel webview — the selected and base revision
  hash, date, author, subject, and full commit body — rendered through the
  shared context renderer so the commit body keeps its escaping, multi-line,
  not-retained, and empty-body behavior ([[VHS-REQ-644]]). The context is injected
  into the exported copy only; the retained source report is not mutated, no
  `<base href>` is added, and the report's relative `<name>_files/...` image
  links keep resolving in an external browser.
- When no LabVIEW-generated graphics report is available, the export states
  the specific reason and only writes the diagnostic evidence packet after an
  explicit user confirmation.
- The export writes a self-contained, timestamped bundle into the
  user-selected destination folder without overwriting prior exports.
- After a successful export the user can open the exported HTML in the default
  external browser or reveal it in the operating-system file manager.
- The comparison-report webview keeps scripts disabled; the export action is
  driven through the extension command surface rather than in-webview scripts.

## Agent Work Scope

- Change the export module, panel registration, command registration, and
  export tests together when changing export behavior.

## Implementation References

- `package.json`
- `src/reporting/comparisonReportExport.ts`
- `src/reporting/comparisonReportAction.ts`
- `src/reporting/comparisonReportContextMarkup.ts`
- `src/extension.ts`

## Verification References

- `tests/unit/packageManifest.test.ts`
- `tests/unit/comparisonReportExport.test.ts`
- `tests/unit/comparisonReportAction.test.ts`

## Evidence Files

- `tests/unit/comparisonReportExport.test.ts`
- `tests/unit/comparisonReportAction.test.ts`

## Change Guidance

- Keep the export limited to retained comparison evidence placed in an
  accessible location; the exported copy may embed retained revision context
  via the shared renderer, but the export must not run comparison execution or
  mutate the retained source artifacts on disk.

## TestID

[[TEST-626]]
