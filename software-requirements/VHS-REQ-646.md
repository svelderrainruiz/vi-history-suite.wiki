# VHS-REQ-646: LabVIEW Container Image Tag Model

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Runtime Discovery

## Statement

The extension shall provide a pure model that parses, formats, and
orders `nationalinstruments/labview` container image tags of the form
`<year>q<quarter>[patch<n>]-<windows|linux>` into structured
`{ year, quarter, patch, platform }` data, so available image versions are
derived data rather than hardcoded strings.

## Acceptance Criteria

- A strict parser decomposes `2026q1-windows`, `2026q1patch2-windows`, and
  `2026q1-linux` into year (4-digit), quarter (1–4), optional patch (>=1), and
  platform (`windows` | `linux`).
- Any string that does not match the grammar (including a `patch0` tag), and
  any full reference whose repository is not the official
  `nationalinstruments/labview` namespace, is rejected and never produces an
  image reference.
- Ordering is newest-first by year, then quarter, then patch, where a higher
  patch is newer and the base (no-patch) release is the oldest within its
  year/quarter group.
- A formatter reconstructs the canonical tag and full reference; parsing then
  formatting is the identity for every valid tag.
- The model performs no I/O (no VS Code, filesystem, child process, or
  network) and is unit-tested.

## Agent Work Scope

- Add the `containerImageCatalog` model (parser, formatter, comparator). No
  locator, settings, or command wiring belongs in this requirement.

## Implementation References

- `src/tooling/containerImageCatalog.ts`

## Verification References

- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/containerImageCatalog.test.ts`

## Change Guidance

- Keep the tag grammar and namespace pin strict; widening either is a security
  decision (untrusted registry input), not a cosmetic change.

## TestID

[[TEST-646]]
