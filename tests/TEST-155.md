# TEST-155

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/comparisonRuntimeLocator.test.ts tests/unit/comparisonRuntimeDoctor.test.ts tests/unit/comparisonReportPacket.test.ts tests/unit/comparisonReportRuntimeExecution.test.ts tests/unit/comparisonReportAction.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-155.

- `tests/unit/comparisonRuntimeLocator.test.ts`
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › summarizes requested and selected runtime facts for blocked selections
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for configured LabVIEWCLI path failures
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for missing LabVIEW runtime
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for missing LabVIEWCLI
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › keeps unsupported LabVIEW version guidance version-specific
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › does not treat unimplemented Docker LabVIEW versions as Docker repair work
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › reports the image-derived LabVIEW year for a container provider (VHS-REQ-657.6)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › points failed container image acquisition at image recovery
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › guides a container image platform mismatch toward the engine or version fix (VHS-REQ-650.5)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › retains settings freshness guidance for blocked requested providers
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › includes provider decisions in summary lines (VHS-REQ-155)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › includes checked tool facts in summary for blocked host selection (VHS-REQ-155)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › includes checked container facts in summary for blocked Docker selection (VHS-REQ-155)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › includes selection notes in summary for blocked selections (VHS-REQ-155)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for concurrent LabVIEW bitness conflict (VHS-REQ-621.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › falls back to a generic bitness message when the observed bitness is unknown (VHS-REQ-621.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for concurrent LabVIEW version conflict (VHS-REQ-653.5)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for post-failure labview-host-bitness-conflict (VHS-REQ-621.4, VHS-REQ-630.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › gives an actionable next step for post-failure labview-vi-version-too-new (VHS-REQ-658.5)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › names VI Server and the enable path for a Windows VI-Server-disabled block (VHS-REQ-628.1, VHS-REQ-628.3, VHS-REQ-628.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › names VI Server and the enable path for a Linux VI-Server-disabled block (VHS-REQ-628.2, VHS-REQ-628.3, VHS-REQ-628.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › cli connect window surfacing (VHS-REQ-148) › emits applied=true line when hardening succeeded
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › cli connect window surfacing (VHS-REQ-148) › emits applied=false line with reason when hardening did not apply
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › cli connect window surfacing (VHS-REQ-148) › omits the line when cliConnectTimeoutHardening is absent
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › cli connect window surfacing (VHS-REQ-148) › omits the line for other failure reasons even when hardening data is present
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor diagnostics › cli connect window surfacing (VHS-REQ-148) › names VI Server and the enable path as the next action (VHS-REQ-630.1, VHS-REQ-630.2)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for installed-provider-invalid
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for labview-version-required
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for labview-bitness-required
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for configured-labview-exe-path-missing
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for labview-cli-not-found-for-bitness
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for labview-exe-ambiguous
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for labview-cli-ambiguous-for-bitness
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for comparison-tool-not-found
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for windows-vi-server-tcp-disabled
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for linux-vi-server-tcp-disabled
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for linux-vi-server-tcp-port-unknown
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for docker-only-provider-not-supported-on-platform
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for docker-provider-not-supported-on-platform
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for docker-only-requires-windows-x64-provider
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › gives a settings-oriented next action for docker-provider-requires-windows-x64
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › offers both host and Docker recovery paths for a contaminated Windows host surface
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › derives Docker recovery guidance {"platform":"win32","dockerCliAvailable":false}
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › derives Docker recovery guidance {"platform":"linux","dockerCliAvailable":false}
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › derives Docker recovery guidance {"platform":"win32","dockerCliAvailable":true,"dockerDaemonReachable":false}
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › derives Docker recovery guidance {"platform":"linux","dockerCliAvailable":true,"dockerDaemonReachable":false}
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › derives Docker recovery guidance {"platform":"win32","dockerCliAvailable":true,"dockerDaemonReachable":true,"containerCapabilityAvailable":false}
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › names the auto-Docker no-host-fallback rule for installed Docker Desktop
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › names the container-image platform mismatch and both fixes (VHS-REQ-650.5)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › falls back to the host-native guidance for an unmapped blocked reason with a host request
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › falls back to the generic provider guidance for an unmapped reason with an auto request
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › guides password-protected VI comparison failures (VHS-REQ-630.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › guides forward-version VI failures with the selected engine facts (VHS-REQ-658)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › guides host-native CreateComparisonReport timeouts through retained observations (VHS-REQ-630.4)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › falls back to retained runtime notes for an unclassified failure
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › points a succeeded run at the retained report and dashboard surfaces
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › points an unrun trusted-workspace state at report generation
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › resolves a preflight block into a preflight next action
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › surfaces selected host runtime tool facts
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor next-action taxonomy and fact surfaces › reports a container-derived LabVIEW version label for container providers (VHS-REQ-657.6)
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › falls back to the requested LabVIEW version when a container image is unparseable
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › reports LabVIEW=unset when a container provider has neither a parseable image nor a requested version
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › normalizes docker-only blocked-reason aliases in the summary blocked-reason line
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › guides a missing Docker CLI toward a native Docker install on Linux
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › guides an unreachable Docker daemon toward Docker Desktop on Windows
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › guides an unreachable Docker daemon toward the daemon on Linux
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › guides an unsupported container engine toward switching engines
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › guides a missing but non-failed container image toward a plain pull with the image label
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › falls back to the generic engine guidance when all container facts are healthy
- `tests/unit/comparisonRuntimeDoctor.test.ts` › comparisonRuntimeDoctor container-provider label and recovery branches › reads windows-container fallback fact fields when the primary fields are absent
- `tests/unit/comparisonReportPacket.test.ts`
- `tests/unit/comparisonReportRuntimeExecution.test.ts`
- `tests/unit/comparisonReportAction.test.ts`
