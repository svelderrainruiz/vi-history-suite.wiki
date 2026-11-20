# TEST-625: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportPreflight.test.ts tests/unit/comparisonReportPacket.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-625.

- `tests/unit/comparisonReportPreflight.test.ts` › buildRevisionBlobSpecifier (VHS-REQ-127) › derives <revision>:<normalized-relative-path>, normalizing Windows separators (VHS-REQ-127.1)
- `tests/unit/comparisonReportPreflight.test.ts` › buildRevisionBlobSpecifier (VHS-REQ-127) › fails closed when the revision identifier is missing (VHS-REQ-127.2)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › resolves revision-specific relative paths across a followed rename before blob preflight
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › reads the working-tree sentinel from disk and detects its signature (VHS-REQ-641.2)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › blocks the working-tree sentinel when the on-disk file is not a VI (VHS-REQ-641.2)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › 'base revision identifier is missing' (VHS-REQ-127)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › 'selected revision identifier is missi…' (VHS-REQ-127)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › normalizes resolved repo-relative paths with spaces and Windows separators for both blob reads (VHS-REQ-127.1, VHS-REQ-127.3)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › reports preflight blocked when left blob is not a VI (VHS-REQ-128.1, VHS-REQ-128.2)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › reports preflight blocked when right blob is not a VI (VHS-REQ-128.1, VHS-REQ-128.2, VHS-REQ-128.3)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › reports preflight blocked when right blob cannot be read (VHS-REQ-128.2, VHS-REQ-128.3)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › retains dual-side blocked details when left blob is not a VI and right blob cannot be read (VHS-REQ-128.1, VHS-REQ-128.3)
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight › does not use the working-tree file when one requested revision no longer has the VI blob (VHS-REQ-127.4)
- `tests/unit/comparisonReportPreflight.test.ts` › detectComparedViLibraryMembership (VHS-REQ-625) › detects a VI listed as a member of a .lvlib at the selected revision (VHS-REQ-625.1)
- `tests/unit/comparisonReportPreflight.test.ts` › detectComparedViLibraryMembership (VHS-REQ-625) › reports non-membership for a VI that is not listed in any library
- `tests/unit/comparisonReportPreflight.test.ts` › detectComparedViLibraryMembership (VHS-REQ-625) › surfaces membership through preflight on the selected revision (VHS-REQ-625.1)
- `tests/unit/comparisonReportPreflight.test.ts` › detectComparedViLibraryMembership (VHS-REQ-625) › treats library membership detection as best-effort and never blocks preflight (VHS-REQ-625.2)
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › returns undefined when zero candidates are selected
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › returns undefined when only one candidate is selected
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › returns a selected/base pair when exactly two candidates are selected (VHS-REQ-133.1)
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › sorts candidates by commitIndex so lower index becomes selectedHash (VHS-REQ-133.2)
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › returns undefined when more than two candidates are selected (VHS-REQ-133.3)
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › returns undefined when two candidates have the same hash (duplicate selection)
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › filters out candidates with empty hash before pair resolution
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › resolveSelectedComparePair › filters out candidates with non-finite commitIndex before pair resolution
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › reports no-selection state for zero retained revision selections
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › reports need-one-more state for one retained revision selection
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › reports pair-ready state for two distinct retained revision selections
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › reports too-many state for more than two retained revision selections
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › reports too-many state for four retained revision selections
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › includes resolved pair in pair-ready state for reviewable selected/base pair
- `tests/unit/comparisonReportPreflight.test.ts` › explicitComparePairWorkflow › deriveCompareSelectionState › assigns selectedHash to the newer commit (lower commitIndex) regardless of selection order
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight branch coverage (VHS-REQ-127) › skips path resolution and reports both revision ids missing when neither is supplied
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight branch coverage (VHS-REQ-127) › maps a left blob read failure to the left-blob-read-failed blocked reason
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight branch coverage (VHS-REQ-127) › returns not-a-member immediately when the target path normalizes to empty
- `tests/unit/comparisonReportPreflight.test.ts` › comparisonReportPreflight branch coverage (VHS-REQ-127) › maps the worktree sentinel directly without following git rename history
- `tests/unit/comparisonReportPacket.test.ts`
