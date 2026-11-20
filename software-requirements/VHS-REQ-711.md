# VHS-REQ-711: Cross-Host Empty-Swap Comparison Validation

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

The toolset shall provide a versioned, cross-host validation
capability that runs one real LabVIEW comparison for the empty-swap fixture
(base = `empty.vi` bytes, selected = `empty1.vi` bytes on a single tracked
path) through the shipped comparison primitives, and classifies the run as
verified only when the real runtime produced a report that actually shows the
change, so the same validation is parameterized identically across hosts.

## Acceptance Criteria

- Cross-host inputs — provider (host or docker), platform, bitness, LabVIEW
  version, container image, and the corpus base and selected revisions — are
  resolved from the environment against ambient defaults, and resolution fails
  closed when either the base or the selected revision is absent, so the same
  driver is parameterized across hosts but never runs without both revisions
  of the empty-swap corpus path.
- The validation emits a typed evidence record stamped with a versioned schema
  id (`vi-history-suite/empty-swap-comparison@v1`, schema version one) that
  carries the resolved provider, platform, bitness, and LabVIEW version, the
  container image only for the docker provider, the corpus coordinates, and
  outcome fields that start null with the verdict starting not-verified.
- The retained report digest is computed over content normalized for
  carriage-return line endings and trailing whitespace so the digest is stable
  across host line-ending conventions, and the digest is retained evidence
  rather than the cross-host parity key.
- A comparison runtime record is projected into the outcome fields — runtime
  state, report existence, diagnostic reason, failure reason, and blocked
  reason — by reading the runtime-execution sub-record first and falling back
  to the top-level record so a partial record still yields a well-typed
  outcome.
- The rendered comparison report is inspected for VI, cosmetic, and generic
  difference headings by matching the document class attribute rather than
  style selectors, reporting whether a real difference was observed, so
  cross-host parity rests on the semantic outcome rather than a byte-identical
  report hash.
- The run is classified fail-closed: a verified verdict is returned only when
  the runtime succeeded, the report exists, and a difference was detected, and
  any error, blocked, runtime-failure, or unproven state yields a non-verified
  verdict, so a validation run is never reported verified unless a real
  comparison actually observed the empty-swap change.

## Agent Work Scope

- Keep the typed validation contract (option resolution, evidence shaping,
  digest normalization, outcome summarization, difference detection, and
  verdict classification) pure and dependency-free so it is unit tested without
  a runtime; the maintainer `.cjs` harness performs the single real
  `CreateComparisonReport` run and I/O and imports the compiled contract. This
  validation capability never authors `.vi` binaries.

## Implementation References

- `docs/architecture/adr/ADR-0030-cross-host-empty-swap-comparison-validation.md`
- `src/reporting/comparisonValidation/emptySwapComparisonEvidence.ts`

## Verification References

- `tests/unit/emptySwapComparisonEvidence.test.ts`

## Evidence Files

- `tests/unit/emptySwapComparisonEvidence.test.ts`

## Change Guidance

- Evolve the evidence contract additively (schema id
  `vi-history-suite/empty-swap-comparison@v1`); keep the verdict fail-closed so
  only a runtime-succeeded, report-present, difference-detected run is reported
  verified, and keep cross-host parity anchored on the semantic outcome rather
  than the non-deterministic report hash.

## TestID

[[TEST-711]]
