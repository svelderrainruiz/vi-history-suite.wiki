# TEST-652: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `9a9d3cd63e6b9ac99b2e447548bf5381cc78352e`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/linuxLabviewMaintainerWorkflow.test.ts tests/unit/checkMaintainerRunnerPrerequisites.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-652.

- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › is manual-only and cannot run on pull requests or pushes (VHS-REQ-652.1)
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › uses the maintainer-only runner label with read-only permissions (VHS-REQ-652.2)
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › runs on bash and never on a Windows shell
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › fails closed to trusted refs and exposes the trusted decision (VHS-REQ-652.3, VHS-REQ-652.5)
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › captures explicit maintainer evidence and uploads it as an artifact (VHS-REQ-652.4, VHS-REQ-652.6)
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › recreates the runner-evidence directory inside the post-checkout evidence steps (regression)
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › gates on a runner prerequisite doctor after checkout and before install (fail-fast) (VHS-REQ-652.7)
- `tests/unit/linuxLabviewMaintainerWorkflow.test.ts` › Linux LabVIEW maintainer workflow › does not depend on npm cache tooling on the self-hosted runner
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.buildPrerequisiteContract › lists the Windows host contract including system + user-scoped VS Code paths
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.buildPrerequisiteContract › falls back to the default LOCALAPPDATA when the env var is absent
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.buildPrerequisiteContract › lists the Linux host contract with the documented code + LabVIEW paths
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.buildPrerequisiteContract › throws on an unsupported platform
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites Linux LabVIEW CLI detection (#33) › finds the CLI that NI installs at /usr/local/bin/LabVIEWCLI, the path the product itself uses (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites Linux LabVIEW CLI detection (#33) › finds the CLI that NI installs at /usr/local/natinst/share/nilvcli/LabVIEWCLI, the path the product itself uses (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites Linux LabVIEW CLI detection (#33) › finds LabVIEWCLI on PATH when it is not at a known path (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.resolveCommandOnPath › resolves a Windows command via PATHEXT when no extension is given
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.resolveCommandOnPath › resolves a Linux command directly on PATH
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.resolveCommandOnPath › returns undefined when the command is not on PATH
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.resolveCommandOnPath › falls back to an empty PATH and the default PATHEXT on Windows with an empty env
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.resolveCommandOnPath › uses the real fs and environment defaults when no deps are injected
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectPrerequisite › marks a prerequisite satisfied when an absolute candidate path exists
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectPrerequisite › falls back to a PATH command when no absolute candidate exists
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectPrerequisite › marks a prerequisite missing when neither a path nor a command resolves
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectPrerequisite › falls back to the real fs existsSync when none is injected
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectMaintainerRunnerPrerequisites › reports satisfied when every required prerequisite resolves
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectMaintainerRunnerPrerequisites › reproduces run 27477253718: LabVIEW present but VS Code missing fails the gate
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectMaintainerRunnerPrerequisites › surfaces every missing prerequisite at once rather than only the first (VHS-REQ-598.7, VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.inspectMaintainerRunnerPrerequisites › falls back to the real process.env when no env dep is injected
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.formatPrerequisiteReport › includes actionable remediation for each missing prerequisite (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.formatPrerequisiteReport › labels an unsatisfied optional prerequisite as "(optional)"
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › exits non-zero and prints the report when prerequisites are missing (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › exits zero when all required prerequisites are satisfied and the clock is within tolerance
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › keeps a known clock skew advisory by default (exit code unaffected) (VHS-REQ-598.7, VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › fails on a known over-tolerance skew only with --fail-on-clock-skew (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › never fails on an unreachable time source even with --fail-on-clock-skew (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › prints usage for --help and rejects unknown args (VHS-REQ-652.7)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites.main › reports a prerequisite-inspection failure to stderr and exits 1
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › classifies skew within tolerance as ok
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › classifies skew over tolerance as skewed
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › classifies a missing authoritative time as unknown (advisory)
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › defaults the tolerance to the exported threshold
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › inspectClockSkew degrades to unknown when the source rejects
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › inspectClockSkew resolves a real skew through injected collaborators
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › fetchAuthoritativeNowMsViaGithub parses the Date header via an injected https client
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › fetchAuthoritativeNowMsViaGithub resolves undefined when the request errors
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › fetchAuthoritativeNowMsViaGithub ignores a late error after the response resolved
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites clock-skew preflight (#527) › formats each advisory state with actionable text
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites contract alignment › keeps the Windows doctor candidate paths aligned with the workflow env-probe contract
- `tests/unit/checkMaintainerRunnerPrerequisites.test.ts` › checkMaintainerRunnerPrerequisites contract alignment › keeps the Linux doctor candidate paths aligned with the workflow env-probe contract
