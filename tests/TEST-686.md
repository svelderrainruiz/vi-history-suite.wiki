# TEST-686: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `92195ff55408713b69f6876d7bc0b9fdd9f98b42`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/vagrantLanePreflight.test.ts tests/unit/verifyVagrantBox.test.ts tests/unit/vagrantReleaseValidate.test.ts tests/unit/vagrantValidationProofDriver.test.ts tests/unit/vagrantBoxProvenance.test.ts tests/unit/vagrantDriverArgs.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-686.

- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › parses the vagrant version banner
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › parses vagrant box list rows
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › parses the real nested-arch box list format
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › detects a registered box by name
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › parses the VM lifecycle state
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › parses the extended VirtualBox lifecycle states
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › skips box-list lines that do not match the "name (provider, ...)" shape
- `tests/unit/vagrantLanePreflight.test.ts` › vagrantLanePreflight parsers (VHS-REQ-686.1) › returns a null lifecycle state for non-string status output
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantLane › reports satisfied when every required check passes
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantLane › honors VIHS_VAGRANT_BOX override
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantLane › fails closed when the vagrant CLI is missing and skips the box check
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantLane › fails when the Vagrantfile is absent
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantLane › fails when the expected box is not registered
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantLane › reports 'vagrant box list' failure when the CLI is present but listing fails
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantStatus › returns the parsed lifecycle state
- `tests/unit/vagrantLanePreflight.test.ts` › inspectVagrantStatus › reports unavailable when vagrant status fails
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › renders a PASS report when ready
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › main returns 0 and writes to stdout when ready
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › main returns 1 and writes to stderr when not ready
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › main status mode always returns 0
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › main --json emits the structured preflight report on stdout when ready
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › main --json emits the report on stderr and returns 1 when not ready
- `tests/unit/vagrantLanePreflight.test.ts` › formatPreflightReport + main › main status --json emits the structured status
- `tests/unit/vagrantLanePreflight.test.ts` › default injected boundaries (VHS-REQ-686.1) › uses the default spawnSync-backed runCommand when no runner is injected
- `tests/unit/vagrantLanePreflight.test.ts` › default injected boundaries (VHS-REQ-686.1) › uses the default spawnSync-backed runCommand for status when no runner is injected
- `tests/unit/vagrantLanePreflight.test.ts` › default injected boundaries (VHS-REQ-686.1) › main falls back to process.stdout when no stream is injected
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › accepts a well-formed manifest
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › accepts the committed box manifest
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › rejects a non-object manifest
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › rejects a wrong schema id
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › rejects a wrong schema version
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › rejects a missing or malformed sha256
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › rejects a non-positive or non-integer sizeBytes
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › collects multiple problems at once
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.validateManifestShape (VHS-REQ-686.2) › exposes a strict lowercase-hex sha256 pattern
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › parses --print mode
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › parses --generate with a box path and optional --note
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › parses --verify with a box path
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › requires a mode
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › requires a box path for --generate
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › requires a box path for --verify
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › reports an unknown argument
- `tests/unit/verifyVagrantBox.test.ts` › verifyVagrantBox.parseArgs › treats a non-array argv as empty (missing mode)
- `tests/unit/vagrantReleaseValidate.test.ts` › vagrantReleaseValidate.buildReleaseComparisonGuestScript (VHS-REQ-686.3) › enforces the VHS-REQ-665 x86 host-native headless env contract
- `tests/unit/vagrantReleaseValidate.test.ts` › vagrantReleaseValidate.buildReleaseComparisonGuestScript (VHS-REQ-686.3) › fails fast in-guest and stops on first error
- `tests/unit/vagrantReleaseValidate.test.ts` › vagrantReleaseValidate.buildReleaseComparisonGuestScript (VHS-REQ-686.3) › injects the provided repo/vi/base/selected paths
- `tests/unit/vagrantReleaseValidate.test.ts` › vagrantReleaseValidate.buildReleaseComparisonGuestScript (VHS-REQ-686.3) › compiles then runs the in-repo windows compare driver
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › accepts a ready packet emitted with vagrant line prefixes
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › fails when no JSON object is present
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › fails on non-string input
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › fails on malformed JSON
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › fails on a schema mismatch
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › fails when runtime.validationOutcome is missing
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › fails and surfaces blockedReason when outcome is not ready
- `tests/unit/vagrantValidationProofDriver.test.ts` › vagrantValidationProofDriver.parseValidationProofPacket (VHS-REQ-686.3) › treats a missing runtime block as a missing outcome
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.isBoxOverride (VHS-REQ-686.4) › is false when VIHS_VAGRANT_BOX is unset or empty
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.isBoxOverride (VHS-REQ-686.4) › is false when set to the default box name
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.isBoxOverride (VHS-REQ-686.4) › is true when set to a different box name
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.readCommittedBoxSha256 › returns the manifest sha256 on the default box
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.readCommittedBoxSha256 › returns undefined under a box override (never false provenance)
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.readCommittedBoxSha256 › returns undefined when the manifest is unreadable
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.readCommittedBoxSha256 › returns undefined when the manifest is not valid JSON
- `tests/unit/vagrantBoxProvenance.test.ts` › vagrantBoxProvenance.readCommittedBoxSha256 › returns undefined when sha256 is missing or malformed
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › defaults to no skip-up and no evidence
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › parses --skip-up
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › parses --evidence <note>
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › parses both flags together in any order
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › reports an error for a trailing --evidence with no value
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › reports an error for an unknown argument
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › treats a non-array argv as empty
- `tests/unit/vagrantDriverArgs.test.ts` › vagrantDriverArgs.parseDriverArgs (VHS-REQ-686.4) › accepts an evidence value that looks like a flag
