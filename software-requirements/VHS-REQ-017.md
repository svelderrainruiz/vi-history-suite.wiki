# VHS-REQ-017: Factual History Panel Content

## Status

Active

## Parent

VHS-SYS-REQ-001

## Area

History Panel

## Statement

The history panel shall show the selected file's relative path and a
selectable table of retained commit facts so the user can review the commits
and choose a pair to compare.

## Acceptance Criteria

- The panel renders a slim orientation title carrying the selected file's
  relative path and the retained commit count.
- The panel renders a commit table with one row per retained revision, each row
  carrying the abbreviated commit hash, author date, author name, commit
  subject, and the full commit body.
- Revisions with an empty commit body render a factual fallback rather than a
  blank cell.
- The commit table does not render a per-row action column; the panel exposes
  no per-row Open@commit or Copy hash buttons. The Select checkboxes and the
  explicit Compare action remain the panel's interactive controls.
- The panel does not render the prior procedural sections (review-facts,
  repository-facts, binary-review-limitation, reviewer-guidance,
  confidence-and-scope, latest-compare-runtime, or host-review-submission); the
  factual review packet remains available through the
  `labviewViHistory.copyReviewPacket` command ([[VHS-REQ-039]]).
- User-controlled or path-derived panel values are escaped in rendered HTML
  text and attribute contexts. Inline script contexts (e.g., JSON-serialized
  data in `<script>` blocks) must neutralize script-tag boundaries in
  serialized payloads before embedding (for example replacing `<` with
  `\u003C`) so `</script>` data cannot terminate the script block.

## Agent Work Scope

- Change `historyPanel` rendering, unit tests, and extension-host assertions
  together.
- Change shared panel escaping or inline-script serialization safeguards with
  the owning renderer and unit tests together.

## Implementation References

- `src/ui/historyPanel.ts`
- `src/services/viHistoryModel.ts`
- `src/ui/runtimeReportPanel.ts`

## Verification References

- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/historyPanelRendering.test.ts`
- `tests/unit/runtimeReportPanel.test.ts`
- `tests/integration/suite/extensionHost.test.ts`

## Evidence Files

- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/historyPanelRendering.test.ts`
- `tests/unit/runtimeReportPanel.test.ts`

## Change Guidance

- Do not replace factual Git content with inferred summaries. Keep the panel
  focused on the commit table and the explicit Compare action; route additional
  factual evidence to the review-packet command rather than re-adding panel
  sections.

## TestID

[[TEST-017]]
