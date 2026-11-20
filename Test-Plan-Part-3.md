# Test Plan (part 3 of 3)

| Requirement | Test Evidence | Code Path | Test Path | Coverage / Rationale |
| --- | --- | --- | --- | --- |
| [[VHS-REQ-622]] | [[TEST-622]] | scripts/runWindowsRuntimeMatrix.js; scripts/windows-runtime-matrix/Invoke-RuntimeMatrixSteadyState.ps1; scripts/windows-runtime-matrix/Close-LabviewProcesses.ps1; .github/workflows/windows-runtime-matrix.yml | tests/unit/runWindowsRuntimeMatrixScript.test.ts; tests/unit/requirementsDocs.test.ts; tests/unit/windowsRuntimeMatrixWorkflow.test.ts | Maintainer-driven Windows harness drives `vihs --validate --proof-out` against a real running LabVIEW 2026 in both steady-state bitness directions (x64-host/x86-selected and x86-host/x64-selected); asserts `runtimeBlockedReason='windows-host-bitness-conflict'` and observed `LabVIEW.exe` `ExecutablePath` bitness root match on the emitted proof JSON; aggregates per-scenario outcomes into `assurance-closeout-evidence/manual-vhs-req-621.json` under schema `vi-history-suite/runtime-matrix-evidence@v1`. Race-condition reclassification (`labview-host-bitness-conflict`) is delegated to the existing unit-test contract at `tests/unit/comparisonReportRuntimeExecution.test.ts`. The dispatch-only `windows-runtime-matrix.yml` workflow runs on `vihs-windows-labview-maintainer` self-hosted runner under a trusted-ref allow-list and uploads matrix evidence + proofs as a build artifact. The Node driver module exposes a `runRuntimeMatrix(deps)` entry whose `spawnSync`, `getCimProcesses`, `closeLabview`, `now`, and `cwd` collaborators are injectable; the default CLI binding refuses non-Windows hosts unless `VIHS_FAKE_WINDOWS=1`. |
| [[VHS-REQ-623]] | [[TEST-623]] | src/reporting/comparisonReportRuntimeExecution.ts; src/reporting/comparisonReportPacket.ts; src/tooling/localRuntimeSettingsCli.ts | tests/unit/comparisonReportRuntimeExecution.test.ts; tests/unit/localRuntimeSettingsCli.test.ts; tests/unit/runWindowsRuntimeMatrixScript.test.ts; tests/unit/requirementsDocs.test.ts | Windows host-native `labview-cli` runs read the `LabVIEW.ini` adjacent to the selected LabVIEW executable before launching LabVIEWCLI and block execution with `blockedReason='windows-vi-server-tcp-disabled'` when `server.tcp.enabled=False` is explicitly set, paralleling the Linux preflight from [[VHS-REQ-156]]. `WindowsLabviewTcpSettings.viServerTcpEnabled` is a tri-state field: `true` when the key is `True` or absent (Windows LabVIEW defaults VI Server TCP on), `false` only when the key is explicitly `False`, and `'unknown'` when the ini is not readable (preserves the prior implicit-enabled behavior). The block runs after `preflightLinuxHostRuntimeSurface` and before `preflightWindowsHostRuntimeSurface`. The `lvcompare` engine is exempt. No auto-mutation of `LabVIEW.ini`. The `vihs --validate` runtime-validation proof serializes the observed host VI Server port (`runtime.hostLabviewTcpPort`) and its `LabVIEW.ini` path (`runtime.hostLabviewIniPath`), recorded as explicit `null` when the runtime is not Windows host-native; the Windows runtime matrix harness `port-A` scenario (maintainer real-hardware, dispatch-only) derives its expected VI Server port from the selected install's own `LabVIEW.ini` (the same parse the product uses) rather than a hardcoded or operator-supplied constant, then asserts the admitted (`blockedReason=none`) run's proof reports `hostLabviewIniPath` equal to that selected install's ini and `hostLabviewTcpPort` equal to the port parsed from it, so the contract stays correct for whatever port the operator configures and proves the product read the selected install rather than the latest-used one. |


## Diagnostic Test VSIX Check

When a reporter needs to retest a fix before Marketplace publication, manually
dispatch the `Package Test VSIX` workflow from `main`, `release/vX.Y.Z`, or an
exact `vX.Y.Z` tag. It runs the lightweight package checks and uploads
`vi-history-suite-*.vsix` as a short-lived Actions artifact.

Set `publish_prerelease` only when a public immutable prerelease asset is needed
for reporter download. The workflow creates a unique
`diagnostic-test-vsix-<run-id>-<run-attempt>` prerelease and does not edit,
clobber, or reuse an existing GitHub Release. This is diagnostic reporter
support only, not Marketplace publication and not a required release gate.


## Devcontainer Human Check

Inside the devcontainer or Codespace:

1. Wait for `postCreateCommand` and `postStartCommand` to finish.
2. Run `npm run check`.
3. Run `npm test`.
4. Select the `Run VI History Suite` launch configuration and press `F5`.
5. Confirm an Extension Development Host window opens after compile/preLaunch
   completes.
6. Open a trusted Git repository with a tracked LabVIEW file and open
   `VI History`.

If this first-run path fails or a step is unclear, record the environment,
command, and first blocked step in the onboarding tracker:

[Onboarding tracker issue #12](https://github.com/LabVIEW-Community-CI-CD/vi-history-suite/issues/12)


## Maintainer Windows/LabVIEW Check

When the trusted self-hosted runner is available, manually dispatch the
Windows/LabVIEW maintainer workflow on `main`, `release/vX.Y.Z`, or an exact
`vX.Y.Z` tag. It runs the normal package checks plus the Windows extension-host
integration path and uploads the VSIX and environment summary as maintainer
evidence.

This runner is not used for pull requests and is not a required release gate.


## Dependency-Aware Comparison Check

`manual:dependency-harness-newest-tree-staging` ([[VHS-REQ-624]]). On a host with a
LabVIEW comparison provider available (a local Docker engine with the
`nationalinstruments/labview:<release>-linux` image is sufficient), verify that a
compared VI loads with its in-repo dependencies present rather than as an
isolated file.

1. Use the `vihs-test-harness-lvdependency` fixture, where `main.vi` depends on
   `Dependencies/dependencies.lvlib` (`data.ctl`, `dependency.vi`).
2. Select the commit window where both the VI and its dependencies changed:
   base `35b92bc` to selected `299c2a5`.
3. Generate a comparison report through the linux-container provider.
4. Confirm the staged tree under `<runDir>/container-out/staging` contains the
   renamed `left-*`/`right-*` VIs beside the materialized `Dependencies/` folder
   and the project file, and that the diagnostics manifest records
   `materializedTree` pinned to the selected revision.
5. Confirm the LabVIEW CLI reports `CreateComparisonReport operation succeeded.`
   and an HTML report is produced.

Expected scope: the report reflects the selected VI's own changes evaluated
against the selected revision's dependencies. Differences confined to shared
library members may not appear independently, matching the dependency caveat
rendered in the report packet. Retain the generated report and the
`<runDir>/diagnostics/diagnostics-manifest.json` as evidence.

This check requires a LabVIEW comparison runtime and is not a required public
PR gate; the deterministic staging contract is covered by
`tests/unit/comparisonReportRuntimeExecution.test.ts`.


## Source Control Semantic Change Hover Check

`manual:source-control-semantic-change-hover` ([[VHS-REQ-660]]). The Source Control
semantic change decoration has two states: a modified VI first shows a subtle
pending badge prompting a comparison, and once a working-tree comparison has
produced a narrative for the VI's current change the decoration upgrades to the
semantic "what changed" tooltip (served from cache). On a host with a LabVIEW
comparison provider available (a local Docker engine with the
`nationalinstruments/labview:<release>-linux` image is sufficient), verify both
states end to end:

1. Launch the Extension Development Host (`F5`, `Run VI History Suite`) and open
   a trusted Git repository that contains a tracked LabVIEW VI (for example,
   `ni/actor-framework`). Confirm a comparison runtime is configured with
   `VI History: Set Up Comparison Runtime`.
2. Make an uncommitted edit to a tracked `.vi` so it appears under Source
   Control as a working-tree change, and confirm the VI shows the pending badge
   whose tooltip prompts you to run Compare.
3. Open `VI History` on that VI, select the uncommitted working-tree entry
   paired with the most recent committed revision (HEAD), and choose `Compare`.
   Wait for the comparison to complete with differences.
4. Hover the changed VI in the Source Control view (or the Explorer) and confirm
   the decoration has upgraded to the `VI change: ...` narrative, matching the
   report's what-changed summary.
5. Confirm the decoration clears once it no longer applies: revert or commit the
   edit and confirm the badge is gone after the Source Control view refreshes.

Expected scope: the decoration reflects the HEAD-versus-working-tree change
only. A modified VI shows the pending badge before any comparison; the narrative
tooltip requires a completed working-tree comparison. Comparing the working tree
against an older revision (not HEAD), or comparing two committed revisions, does
not light the narrative decoration by design, and an untrusted workspace shows
no decoration.

This check requires a LabVIEW comparison runtime and is not a required public PR
gate; the cache, recorder, and decoration-resolution logic are covered by
`tests/unit/viSemanticNarrativeCache.test.ts` and
`tests/unit/viSemanticDecorationProvider.test.ts`.


## Marketplace Release Check

Marketplace publication is tag-only and runs only from a manual maintainer
dispatch (no automatic trigger). Create an exact `vX.Y.Z` tag on the
merged `main` commit after release evidence is complete. The `Marketplace
Release` workflow verifies the tag, package version, `origin/main`
reachability, lightweight package checks, pinned VSIX publication, bounded live
Marketplace listing retry, and retained Marketplace listing evidence.
Release evidence names required validation surfaces (traceability audit,
docs-link check, tests, package, Marketplace listing, and closeout
expectation) and retains:

- `release-evidence/marketplace-show.json`
- `release-evidence/marketplace-listing-verification.json`
- `release-evidence/release-evidence-contract.json`
- `coverage/**`
- `vi-history-suite-*.vsix`


## Closeout Evidence Check

Umbrella issue closeout requires generated evidence:

```powershell
npm run closeout:evidence -- --kind standards --issue <issue-number> --run-gates --save-dir assurance-closeout-evidence
```

The closeout command runs `npm run traceability:audit`, `npm run docs:links`,
`npm run dod:gate`, `npm run check`, `npm test`, `npm run coverage:map`, and
`npm run package` when `--run-gates` is set. It always runs standards evidence
and standards toolchain provenance against a temporary tracked-worktree
snapshot built from `git ls-files`, preserving symlink targets as text rather
than following them into generated cache roots. It tries host Python first in
`auto` mode and falls back to the published GitLab registry workbench image
when host preflight is unavailable.
For release closeout, use `--kind release`; the same packet retains quick-triage
standards evidence plus `release-gate` and `26514-review` scorecards, and any
non-PASS or missing release profile gate blocks closure.
When `--save-dir` is provided, closeout evidence writes a machine-readable
`closeout-summary.json` artifact with gate status, standards status, provenance
status, closure-decision state, and `standards.auditTarget` fields for
`mode`, `trackedFileCount`, and `generatedRootsExcluded`.
Remote provenance and registry operations run with bounded timeout windows and
one transient-network retry; auth-denied and credential-helper failures remain
fail-closed and non-retryable.
Docker mode inspects the selected image, pulls the published default when
missing, and reports the selected image plus pull/auth status in closeout
evidence; local images are used only through an explicit `--standards-image`
override. Provenance evidence verifies GitLab source authority, the private
GitHub mirror, `v0.2.19`, the local non-authoritative skill cache, and registry
image access. The DoD parser reports explicit `PASS`, `N/A`, or `FAIL` and only
lets scanner-visible evidence in `.github/workflows/ci.yml` promote DoD to
`PASS`; generated `assurance-*-evidence` outputs and unit-test fixtures are
disqualified sources. A summary is not closable until local gates, mandatory
standards evidence, standards provenance, and Definition-of-Done evidence are
clean or tied to a blocking follow-up issue.


## PR Evidence Contract

Requirement-scoped pull requests must keep a lightweight evidence surface and
name the linked issue with `Refs #...` unless the PR actually completes the
closeout contract. PR evidence must include the target requirement, validation commands,
and traceability/RTM impact; it must also include an out-of-scope statement and
closeout readiness. Keep required hosted CI checks, local gates, targeted tests,
standards provenance or closeout status, and environment blockers explicit.
Local validation evidence includes `npm run traceability:audit`,
`npm run docs:links`, `npm run check`, `npm test`, `npm run coverage:map`,
`npm run package`, and the targeted tests for the changed requirement or
implementation surface. If optional/authenticated evidence is blocked, note the
blocker and the follow-up issue.


## Optional Vagrant Check

When isolated local validation is useful and Vagrant plus a compatible
Windows/LabVIEW box are already available:

```bash
npm run vagrant:validate
cd vagrant
vagrant up
```

Vagrant evidence is useful local confidence only. It is not required for a
release.


## Wiki Canonical Test Pages

The `Wiki Canonical Test Pages` CI job turns the vitest run into execution evidence and
checks that the wiki's test pages regenerate from `docs/` with a stimulus and required
observation items. It runs `npx vitest run --reporter=json --outputFile=vitest-report.json`,
`python3 .repo-standards-review/observations.py evidence --format jest-json`, and
`python3 scripts/check_wiki_canonical.py`, which builds the wiki twice, requires identical
output, and runs `observations.py check --member-commit`. A test page is canonical only when
the test files its requirements' Verification References name ran and passed at the same
commit; otherwise it stays a stub. The extension-host suite is not part of this evidence, so a
page that names it says `Not verified here`.

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

