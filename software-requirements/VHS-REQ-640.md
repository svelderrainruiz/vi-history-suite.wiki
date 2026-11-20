# VHS-REQ-640: Self-Contained Single-File Comparison Report Output

## Status

Active

## Parent

VHS-SYS-REQ-008

## Area

Comparison Reports

## Statement

The extension shall generate LabVIEW comparison reports as a
self-contained single-file HTML document, with all difference images embedded
in the report file, so the comparison-report webview renders every image
without issuing one sub-resource request per image.

## Acceptance Criteria

- The LabVIEW comparison runtime is invoked with the single-file report type
  (`-ReportType htmlsinglefile`) for every supported provider (host-native,
  Linux container, and Windows container).
- A freshly generated report is a single HTML file whose images are embedded
  as data URIs; no sibling `<report>_files` assets directory is required for
  the report to display.
- The comparison-report panel renders the generated single-file report with
  all images visible and keeps webview scripts disabled.
- Previously retained multi-file reports continue to render; the report panel
  still loads their images without regression.

## Agent Work Scope

- Change the report format in the execution plan together with the
  execution-plan and report-panel tests; update the diagnostics-bundle and
  changelog notes describing the report file shape.

## Implementation References

- `src/reporting/comparisonReportExecutionPlan.ts`
- `src/reporting/comparisonReportPlan.ts`
- `src/reporting/comparisonReportAction.ts`

## Verification References

- `tests/unit/comparisonReportExecutionPlan.test.ts`
- `tests/unit/comparisonReportAction.test.ts`

## Evidence Files

- `tests/unit/comparisonReportExecutionPlan.test.ts`
- `tests/unit/comparisonReportAction.test.ts`

## Change Guidance

- Keep the single-file report type applied uniformly across providers; do not
  reintroduce a per-image multi-file layout for newly generated reports. Keep
  the interim lazy-image-loading behavior so retained multi-file reports still
  render.

## TestID

[[TEST-640]]
