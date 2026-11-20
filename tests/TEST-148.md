# TEST-148

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonReportRuntimeExecution.test.ts tests/unit/comparisonReportPacket.test.ts tests/unit/comparisonReportAction.test.ts tests/unit/comparisonRuntimeDoctor.test.ts tests/unit/diagnosticsRecorder.test.ts tests/unit/labviewCliIni.test.ts tests/unit/windowsContainerLabviewCliScript.test.ts tests/unit/linuxContainerLabviewCliScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-148.

- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts`
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › attemptDirectoryPath › builds a deterministic per-attempt directory under diagnostics/
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › attemptDirectoryPath › rejects non-positive attempt indices
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint › captures schema-versioned snapshot with extension version, OS, provider, and ini hash
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint › never throws when filesystem writes fail
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint › omits cliConnectTimeoutHardening when no context is provided
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint › emits the cliConnectTimeoutHardening block when context supplies it
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint › emits a non-applied cliConnectTimeoutHardening block with reason when supplied
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › pre-launch baseline › captures process and TCP listener observations on Windows host-native
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › pre-launch baseline › records non-applicable baseline on non-Windows hosts
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › pre-launch baseline › records non-applicable baseline when observe deps are not injected
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › failure classification › writes a clamped, attempt-scoped classification record
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › manifest › lists every emitted artifact and includes existing runtime files
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › archiveAttemptArtifacts › copies canonical runtime artifacts into attempt-N and registers manifest entries
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › archiveAttemptArtifacts › skips silently when sources are missing
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › failure fragment extraction › extracts a context window around -350000 from stderr when no fragment supplied
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › failure fragment extraction › returns no fragment when reason has no anchor
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › failure fragment extraction › falls back to the diagnostic log when the stderr read fails
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › failure fragment extraction › skips sources without a configured path and matches stdout
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › noopDiagnosticsRecorder › returns a recorder that performs no work and never throws
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint edge branches › omits toolchain fingerprints when no tool or ini paths are present
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint edge branches › defaults runtimeExecution to an empty object when the record omits it
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › environment fingerprint edge branches › decodes a Buffer-returning ini readFile before hashing and key extraction
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › failure fragment Buffer decoding › decodes a Buffer-returning artifact readFile when extracting the fragment
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › additional archive and baseline branches › copies a Buffer-returning artifact readFile into attempt-N
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder › additional archive and baseline branches › leaves observedListenerOnRequestedPort undefined when no port is requested
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder default boundaries + guard branches › binds the default fs/clock boundaries and skips mtime when a stat carries none
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder default boundaries + guard branches › takes the fragment early-return guard and skips registration when the classification write fails
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder default boundaries + guard branches › skips the not-applicable baseline registration when the write fails
- `tests/unit/diagnosticsRecorder.test.ts` › diagnosticsRecorder default boundaries + guard branches › deduplicates already-registered runtime artifacts across repeated manifest flushes
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › parser helpers › parseLabVIEWCliIniValue returns the value when present
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › parser helpers › parseLabVIEWCliIniValue returns undefined when missing
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › parser helpers › setLabVIEWCliIniValue replaces an existing line in place
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › parser helpers › setLabVIEWCliIniValue appends when the key is missing
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › returns no-candidate without writing when no candidate ini exists
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › writes both keys atomically and creates a one-time backup on first run
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › short-circuits with already-current when both keys already match
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › does not overwrite an existing backup on subsequent runs
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › returns read-failed without writing when the ini cannot be read
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › returns write-failed when the tempfile write throws
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › returns rename-failed and leaves the original intact
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › rejects non-positive or non-integer values without touching the filesystem
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › handles parallel-call simulation: second call short-circuits as already-current
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › exports the documented default candidate paths
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › applies primary write even when the backup write throws (fail-soft backup)
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › proceeds to write when only one of the two keys already matches
- `tests/unit/labviewCliIni.test.ts` › applyLabVIEWCliIniHardening › decodes a Buffer returned by readFile before parsing
- `tests/unit/labviewCliIni.test.ts` › parseLabVIEWCliIniValue and setLabVIEWCliIniValue edge cases › parseLabVIEWCliIniValue trims surrounding whitespace around the value
- `tests/unit/labviewCliIni.test.ts` › parseLabVIEWCliIniValue and setLabVIEWCliIniValue edge cases › parseLabVIEWCliIniValue returns an empty string when the value is blank
- `tests/unit/labviewCliIni.test.ts` › parseLabVIEWCliIniValue and setLabVIEWCliIniValue edge cases › setLabVIEWCliIniValue appends without a leading newline on empty contents
- `tests/unit/labviewCliIni.test.ts` › parseLabVIEWCliIniValue and setLabVIEWCliIniValue edge cases › setLabVIEWCliIniValue trims trailing whitespace before appending
- `tests/unit/labviewCliIni.test.ts` › parseLabVIEWCliIniValue and setLabVIEWCliIniValue edge cases › hardens a real ini file end-to-end using the default fs and token injectables
- `tests/unit/labviewCliIni.test.ts` › parseLabVIEWCliIniValue and setLabVIEWCliIniValue edge cases › returns no-candidate via the real defaultPathExists when no file exists
- `tests/unit/windowsContainerLabviewCliScript.test.ts` › buildWindowsContainerLabviewCliScript cliConnectTimeoutSeconds parity (VHS-REQ-148) › uses the 180s default when no override is supplied
- `tests/unit/windowsContainerLabviewCliScript.test.ts` › buildWindowsContainerLabviewCliScript cliConnectTimeoutSeconds parity (VHS-REQ-148) › substitutes the configured cliConnectTimeoutSeconds value into both ini keys
- `tests/unit/windowsContainerLabviewCliScript.test.ts` › buildWindowsContainerLabviewCliScript cliConnectTimeoutSeconds parity (VHS-REQ-148) › falls back to the 180s default when the override is not a positive integer
- `tests/unit/linuxContainerLabviewCliScript.test.ts` › buildLinuxContainerLabviewCliScript connect-window parity (VHS-REQ-148) › uses the 180s default connect window when no override is supplied
- `tests/unit/linuxContainerLabviewCliScript.test.ts` › buildLinuxContainerLabviewCliScript connect-window parity (VHS-REQ-148) › substitutes the configured cliConnectTimeoutSeconds into the connect window
- `tests/unit/linuxContainerLabviewCliScript.test.ts` › buildLinuxContainerLabviewCliScript connect-window parity (VHS-REQ-148) › falls back to the 180s default when the override is not a positive integer
- `tests/unit/linuxContainerLabviewCliScript.test.ts` › buildLinuxContainerLabviewCliScript connect-window parity (VHS-REQ-148) › hardens the per-version LabVIEW .conf connect-window keys fail-soft
- `tests/unit/linuxContainerLabviewCliScript.test.ts` › buildLinuxContainerLabviewCliScript connect-window parity (VHS-REQ-148) › runs the CLI exactly once with no cold-launch retry loop (single-cycle)
