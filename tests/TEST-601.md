# TEST-601: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/requirementsCsvColumns.test.ts tests/unit/requirementsIntegrity.test.ts tests/unit/requirementVerificationLinkage.test.ts tests/unit/requirementCriteriaInventory.test.ts tests/unit/requirementsManifestExport.test.ts tests/unit/schemaEnvelopeLib.test.ts tests/unit/outputContractLib.test.ts tests/unit/recordRuntimeValidationScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-601.

- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › counts quote-aware columns and preserves commas inside quoted fields
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › handles doubled-quote escaping and CRLF line endings
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › flags a data row whose unquoted field adds columns
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › passes when every row matches the header column count
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › validates every configured requirements CSV through injected reads
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › renders the runtime contract, requirement IDs, and violation table for the step summary (VHS-REQ-601.12)
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › main writes the step summary, reports failure on stderr, and returns 1 when malformed (VHS-REQ-601.12)
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › main returns 0 and reports success on stdout when all rows are aligned
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › parses a final row that is not terminated by a trailing newline
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › skips a fully-empty line between data rows
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › resolves the working directory from argv[0] when no cwd dep is provided
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › falls back to process.cwd() and process.stdout when neither is provided
- `tests/unit/requirementsCsvColumns.test.ts` › requirements CSV column-integrity guard › appends the step summary via the default fs writer when none is injected
- `tests/unit/requirementsIntegrity.test.ts`
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › treats only tests/ paths as citeable, ignoring manual/external and stripping anchors
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › classifies linked, unlinked, and manual-only requirements
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › audits an injected RTM and returns the active-requirement partition
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › throws an actionable error when the RTM cannot be read
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › renders the unlinked list and the advisory contract in both summaries (VHS-REQ-601.14)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › main writes the report and step summary and always returns 0 (advisory)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › fails closed under --enforce when a requirement is unlinked (VHS-REQ-601, VHS-REQ-601.15)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › passes under --enforce when every requirement is linked and manual-only never fails (VHS-REQ-601)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › renders enforcement wording only when enforcing (VHS-REQ-601)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › skips rows with an empty ReqID and treats a row lacking VerificationRefs as manual-only (VHS-REQ-601)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › omits the manual/external summary line when there are no manual-only requirements (VHS-REQ-601)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › omits the unlinked step-summary table when there are no unlinked requirements (VHS-REQ-601)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › main uses the default fs step-summary writer and process.stdout when deps omit them (VHS-REQ-601)
- `tests/unit/requirementVerificationLinkage.test.ts` › requirement verification-linkage report (VHS-REQ-601) › reports VHS-REQ-601 itself as linked on the real repository
- `tests/unit/requirementCriteriaInventory.test.ts`
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › parses only Active requirements with positional criterion ids and stripped refs (VHS-REQ-601)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › builds a schema-tagged manifest envelope with counts (VHS-REQ-601.29)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › keeps the integrity digest version/time-independent but content-sensitive (VHS-REQ-601.29)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › fails closed when the SRS and RTM active ID sets disagree (VHS-REQ-601)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › renders a human-readable markdown table (VHS-REQ-601)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › writes json and markdown build products with injected version/commit stamping (VHS-REQ-601.29)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › skips markdown when includeMarkdown is false (VHS-REQ-601)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › main returns 0 and prints a stamp line on success, 1 on failure (VHS-REQ-601)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest › publishes the manifest JSON Schema via --schema without exporting (VHS-REQ-601)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › reads the extension version from package.json via the default getPackageVersion
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › fails closed when the RTM carries an active ID absent from the SRS
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › honors an injected schema flag over parsed argv
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › writes the markdown build product by default (no --no-markdown)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › exports against the real repository SRS/RTM using the default fs factories
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › parses edge-case requirement blocks (empty title, absent scalar, wrapped statement)
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › main honors an injected includeMarkdown flag over the parsed toggle
- `tests/unit/requirementsManifestExport.test.ts` › exportRequirementsManifest additional coverage (#2331) › main falls back to the default process streams when none are injected
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › exposes the single provenance extension key and JSON Schema dialect
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › renderSchemaDocument serializes stably and attaches provenance under the shared key
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › renderSchemaDocument rejects a non-object schema
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › schemaEnvelopeFields returns the self-describing top-level fields and validates inputs
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › schemaEnvelopePropertyNodes constrains $schema/schemaVersion to consts
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › collectSchemaEnvelopeDrift reports no problems for an aligned packet
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › collectSchemaEnvelopeDrift catches missing keys and const mismatches
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › collectSchemaEnvelopeDrift fails closed on malformed inputs
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › provenanceFooterLines emits nothing without provenance and labeled lines with it
- `tests/unit/schemaEnvelopeLib.test.ts` › schemaEnvelope shared read-model helper (VHS-REQ-601) › assertSingleOutputMode returns the single active mode and throws on conflicts
- `tests/unit/outputContractLib.test.ts`
- `tests/unit/recordRuntimeValidationScript.test.ts` › isValidVersion (VHS-REQ-601.32) › accepts x.y.z and rejects anything else
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › updates the named track version/commit/evidence without mutating the input
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › preserves existing commit/evidence when they are not supplied
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › fails closed on an unknown track
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › fails closed on a malformed version
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › fails closed on a missing track id or a manifest without a tracks array
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › records a structured boxSha256 (lowercased) and boxFileName when supplied (#1507)
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › fails closed on a malformed boxSha256 and preserves tracks without one (#1507)
- `tests/unit/recordRuntimeValidationScript.test.ts` › applyRuntimeValidationRecord (VHS-REQ-601.32) › clears an existing boxSha256/boxFileName on --clear-box-sha256 and rejects clear+set (#1530)
- `tests/unit/recordRuntimeValidationScript.test.ts` › serializeManifest (VHS-REQ-601.32) › emits two-space JSON with a trailing newline
- `tests/unit/recordRuntimeValidationScript.test.ts` › resolveLedgerPath (VHS-REQ-601.32) › defaults to the committed ledger path and rejects absolute/escaping paths
- `tests/unit/recordRuntimeValidationScript.test.ts` › parseArgs (VHS-REQ-601.32) › parses the record flags and rejects unknown flags / missing values
- `tests/unit/recordRuntimeValidationScript.test.ts` › parseArgs (VHS-REQ-601.32) › parses --box-sha256 and --box-file-name (#1507)
- `tests/unit/recordRuntimeValidationScript.test.ts` › main (VHS-REQ-601.32) › reads, updates, and writes the ledger via injected fs and reports the recorded track
- `tests/unit/recordRuntimeValidationScript.test.ts` › main (VHS-REQ-601.32) › returns exit 1 without writing on an unknown track
- `tests/unit/recordRuntimeValidationScript.test.ts` › main (VHS-REQ-601.32) › returns exit 1 on a malformed version
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › parseArgs collects positional arguments
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › returns exit 1 when argument parsing fails
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › returns exit 1 when the ledger path escapes the working directory
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › returns exit 1 when the ledger is not valid JSON
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › renders a human-readable summary when --json is omitted
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › falls back to process.cwd() when cwd is not injected
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › writes to the real process streams when stdout/stderr are not injected
- `tests/unit/recordRuntimeValidationScript.test.ts` › main default factories and error paths (VHS-REQ-601.32) › reads and writes a real ledger via the default fs factories
