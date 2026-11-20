# TEST-622

## Stimulus

Member commit: vi-history-suite `d7e47032eed0c258c78347e67d7fbe578beadf81`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runWindowsRuntimeMatrixScript.test.ts tests/unit/windowsRuntimeMatrixWorkflow.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-622.

- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › defines exactly 30 canonical scenarios covering the four families (VHS-REQ-713.1)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › has unique canonical ids that match the CANONICAL_SCENARIOS order
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › bitness rows pair the same year at opposite bitness; supported years assert the bitness-conflict reason (VHS-REQ-713.1, #2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › version rows pair the same bitness at different years; selected-year comparison support drives the reason (VHS-REQ-713.1, VHS-REQ-713.4, #2338)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › match rows admit an identical host/selected on the default port (supported years) (VHS-REQ-713.1, #2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › port rows admit an identical host/selected and derive the port from the selected ini (supported years) (VHS-REQ-713.1, #2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › reclassifies EVERY selected-below-min row (any family) to unsupported-for-comparison with no port attributes (#2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › resolves every legacy alias to the correct canonical row parameters (VHS-REQ-713.3)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.SCENARIO_MANIFEST › preserves the legacy steady-A/steady-B bitness directions at 2026 (VHS-REQ-713.3)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs › defaults to running all scenarios with LabVIEW 2026 and the closeout evidence path
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs › accepts each known scenario id
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs › rejects an unknown scenario value
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs › rejects an unknown flag
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs › requires a value after a flag
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs › no longer accepts --host-tcp-port (port-A self-derives from the selected ini)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.selectScenarios › returns every canonical scenario (not aliases) when asked for all (VHS-REQ-713.1)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.selectScenarios › returns the lighter CI tier when asked for light (VHS-REQ-713.2)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.selectScenarios › light tier covers every bitness in a real conflict and a real admit direction, plus 2020 unsupported coverage (VHS-REQ-713.2, #2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.selectScenarios › returns a single-element list for a specific canonical scenario
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.selectScenarios › returns the legacy alias id unchanged so dispatch keeps working (VHS-REQ-713.3)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.ensurePlatformGuard › passes on Windows
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.ensurePlatformGuard › passes on non-Windows when VIHS_FAKE_WINDOWS=1 is set
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.ensurePlatformGuard › throws on non-Windows without the test override (VHS-REQ-622.1)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildScenarioPlan › emits a per-scenario plan with proof and log paths under the proof directory (VHS-REQ-622.2)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildScenarioPlan › honors an explicit --proof-dir
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildScenarioPlan › marks port-A to derive its expected port from the selected install ini (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildScenarioPlan › does not mark non-port scenarios for ini-derived port assertion
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › passes scenario, bitness, paths, and labview version to the helper (VHS-REQ-622.2)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › passes the scenario-specific host/selected years and version-conflict reason (VHS-REQ-653.7)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › adds -KeepRunning when requested
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › signals -DerivePortFromSelectedIni (no port number) for the port-admit scenario (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › passes -PortMode non-default for the port-admit family and default for match (#2337, VHS-REQ-623)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › omits port-admit flags for non-port scenarios
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.buildPowershellArgs › never emits an empty-string argument
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › passes when scenario log reports pass and matches expected observations (VHS-REQ-622.2)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails when the blocked reason does not match
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails when the PowerShell helper exited non-zero and no scenario log was written
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › passes a version scenario when the proof reports windows-host-version-conflict (VHS-REQ-653.7)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails a version scenario when the proof still reports a bitness conflict (VHS-REQ-653.7)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails a selected-2020 scenario when the observed host/selected years do not match the manifest row (VHS-REQ-713.4, #2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › passes the selected-2020 unsupported-for-comparison direction when the observed years match the manifest row (VHS-REQ-713.4, #2340)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › passes when the host is admitted and the product observed the selected install ini port (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › self-configures to whatever non-default port the selected ini declares (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails when the observed port does not match the port derived from the selected ini (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails when the product read a DIFFERENT ini than the selected install (latest-used regression guard, VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › matches the selected ini path case- and separator-insensitively (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails when no VI Server port was observed (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails when the helper surfaced no port oracle at all (VHS-REQ-623.6)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › fails the non-default port family when the selected ini resolves to the DEFAULT port (#2337)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.summarizeScenario › enforces the default port for the match family (#2337)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix › writes an evidence file with passing summary when all runtime scenarios match expectations (VHS-REQ-622.1, VHS-REQ-622.3, VHS-REQ-623.6, VHS-REQ-653.7, VHS-REQ-713.1)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix › tolerates a UTF-8 BOM in the scenario log (Windows PowerShell Set-Content)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix › exits non-zero when any scenario fails (VHS-REQ-622.3)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix › refuses to run on non-Windows without VIHS_FAKE_WINDOWS (VHS-REQ-622.1)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs help + flag-value guards › returns immediately for --help / -h without validating the scenario
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.parseArgs help + flag-value guards › rejects a flag whose value looks like another flag
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix edge branches › prints usage and exits 0 for --help without touching the runtime
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix edge branches › falls back to the default env and clock when neither is injected
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix edge branches › treats a missing scenario log as no observations (readScenarioLog undefined path)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.runRuntimeMatrix edge branches › records a read error when a scenario log is not valid JSON (readScenarioLog catch path)
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.main › sets process.exitCode from a successful runRuntimeMatrix run
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix.main › writes to stderr and sets exitCode 1 when runRuntimeMatrix throws
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix residual branch coverage (#2333) › parses the labview-version, out, proof-dir, and keep-running flags
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix residual branch coverage (#2333) › buildEvidence falls back to process.platform and os.hostname when those deps are omitted
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix residual branch coverage (#2333) › runRuntimeMatrix falls back to process cwd/platform/streams when those deps are omitted
- `tests/unit/runWindowsRuntimeMatrixScript.test.ts` › runWindowsRuntimeMatrix residual branch coverage (#2333) › main resolves process.stderr when a thrown run supplies no stderr stream
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › is manual-only and cannot run on pull requests or pushes (VHS-REQ-622.4, VHS-REQ-653.7)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › uses the maintainer-only Windows runner label and read-only permissions (VHS-REQ-622.4, VHS-REQ-653.7)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › defaults to Windows PowerShell so the harness PowerShell helpers run
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › fails closed to trusted refs (main, release/v*, exact v* tags only) (VHS-REQ-622.4)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › refuses Marketplace publishing tokens on the runner
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › invokes the matrix driver and uploads matrix evidence + proofs (VHS-REQ-622.4, VHS-REQ-653.7)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › does not expose a host_tcp_port input; port-A self-derives from the selected install ini (VHS-REQ-623.6)
- `tests/unit/windowsRuntimeMatrixWorkflow.test.ts` › Windows runtime matrix workflow › recreates the runner-evidence directory in a post-checkout step so the guard summary survives checkout (regression)
