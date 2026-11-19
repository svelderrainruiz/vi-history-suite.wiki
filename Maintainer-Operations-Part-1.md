# Maintainer Operations (part 1 of 3)

This repository uses a governed GitHub-first branch model. The model is
lightweight GitFlow-style branch governance: `main` is the
Marketplace and release baseline. `develop` is the integration branch for
completed work. Hosted CI is the public merge gate; maintainer-only validation
is retained release evidence, not a public pull request gate.

For configuration-management evidence, feature branches branch from and back
into `develop`; release branches branch from `develop` and promote to `main`;
hotfix branches branch from `main` and back-sync to `develop`.
In GitFlow terms, GitFlow feature branches flow from and back into `develop`,
GitFlow release branches come from `develop`, and each released `main`
baseline is back-synced into `develop` for status accounting.
Feature branches from `develop` target `develop`. Feature branches merge back
into `develop`. Release branches from `develop` merge into `main` and merge
into `develop` after publication. Delete release branch after both merges complete.
Hotfix branches from `main` merge into `main` and merge into `develop`.

The compact CM proof map lives in Configuration Management Plan ([[CM-Plan]]).
Use it as the standards-audit entry point for baselines, change control, status
accounting, coverage-risk closeout evidence, user-information re-review
triggers, and the current documentation-workbench support status.


## Branch Model

| Branch | Role | Promotion Rule |
| --- | --- | --- |
| `main` | Released Marketplace baseline | Accepts `release/vX.Y.Z` or `hotfix/vX.Y.Z` pull requests only |
| `develop` | Integration branch | Accepts `feature/<issue#>-*`, `release/vX.Y.Z`, `hotfix/vX.Y.Z`, and `main` back-sync pull requests (the back-sync PR uses `head=main` directly — a `chore/*`/`backsync/*` head is rejected) |
| `feature/<issue#>-*` | Normal development (MUST reference an issue) | Branch from and merge back to `develop` |
| `fix/*` | Focused fix | Branch from a `feature/*` branch and merge back into that `feature/*` branch only — never directly into `develop` or `main` |
| `release/vX.Y.Z` | Frozen release candidate | Branch from `develop`, stabilize, then merge to `main` |
| `hotfix/vX.Y.Z` | Urgent production fix | Branch from `main`, merge to `main`, then back-sync to `develop` |

Bootstrap sequence:

1. Merge the governance update to the current stable `main`.
2. Create `develop` from that updated `main`.
3. Protect `main` and `develop` with the required `Build, Test, Package` check.
4. Add the protected `marketplace-release` environment with required approval
   and the `VSCE_PAT` secret.


## Release Flow

1. Start release work from `develop` by creating `release/vX.Y.Z`.
2. Update `package.json`, `package-lock.json`, `CHANGELOG.md`, requirements,
   and release evidence references for version `X.Y.Z`.
3. Confirm hosted CI passes on the release branch.
4. Optionally dispatch the Windows/LabVIEW maintainer workflow on
   `release/vX.Y.Z` for installed-user confidence evidence.
5. **Mandatory local Vagrant release attestation ([[VHS-REQ-666]]).** Run the
   Vagrant Windows/LabVIEW validation locally and record the release-gating
   attestation for `X.Y.Z`:

   ```bash
   npm run vagrant:validate:release
   npm run release:readiness:gate   # must print Verdict: READY
   ```

   Commit the updated `docs/requirements/runtime-validation-ledger.json` on the
   release branch. The `Marketplace Release` workflow fails closed (before
   publish) unless this attestation's `lastValidatedVersion` equals `X.Y.Z`;
   the gate reads the committed ledger, so no hypervisor runs in hosted CI and
   the workflow never invokes Vagrant.
6. Open a pull request from `release/vX.Y.Z` to `main`.
7. Merge only after CI, review, and release evidence (including the attestation
   from step 5) are complete.
8. Tag the merged `main` commit as `vX.Y.Z`.
9. Manually dispatch the `Marketplace Release` workflow on that exact tag
   (an authorized agent is responsible for dispatching and approving it; a
   maintainer may also do so).
10. Verify the Marketplace version and links with:

   ```powershell
   node scripts/runPinnedVsce.js show svelderrainruiz.vi-history-suite --json
   ```

11. Back-sync `main` to `develop` after release publication. Open the
    back-sync pull request **directly with `head=main`** — do not create an
    intermediate `chore/*` or `backsync/*` branch:

    ```shell
    gh pr create --base develop --head main \
      --title "Back-sync main into develop after vX.Y.Z" \
      --body "Reconcile develop with the released main baseline."
    ```

    Per the [Branch Model](#branch-model) table, the `Branch Governance` gate's
    `base=develop` allow-list only permits `head` values of `main`,
    `feature/<issue#>-*`, `release/vX.Y.Z`, `hotfix/vX.Y.Z`, or `dependabot/*`
    (enforced by the `Branch Governance` step in `.github/workflows/ci.yml`). A
    `chore/*` head is blocked in ~4 seconds, so reaching for a dedicated
    back-sync branch fails the gate and wastes a CI cycle.

Hotfixes use the same release evidence and tag-only Marketplace publication
path (manual maintainer dispatch on the exact tag), but branch from `main` as `hotfix/vX.Y.Z` and back-sync to `develop`
after publication using the same `head=main` back-sync mechanic described in
step 10.

The Marketplace extension identity remains `svelderrainruiz.vi-history-suite`.
Source, support, and release links point to
`https://github.com/LabVIEW-Community-CI-CD/vi-history-suite` and
`https://github.com/LabVIEW-Community-CI-CD/vi-history-suite.git`.
Support issues use
`https://github.com/LabVIEW-Community-CI-CD/vi-history-suite/issues`.

Do not attach normal release VSIX files to GitHub Releases unless a future
release plan makes GitHub a second install channel. The Marketplace is the
install channel.

The narrow exception is an immutable, unique diagnostic prerelease created only
when a reporter needs a public VSIX download for retesting. It is not a normal
release, is not marked latest, is never reused or edited, and must not be
described as Marketplace publication.


## Marketplace Release Workflow

The `.github/workflows/marketplace-release.yml` workflow is the only hosted
Marketplace publishing path.

It must:

- run from a manual `workflow_dispatch` on an exact `vX.Y.Z` tag ref, with no automatic push/tag trigger; an authorized agent is responsible for dispatching and approving it (a maintainer may also do so)
- fail closed unless `package.json` version equals the tag without `v`
- fail closed unless the tagged commit is reachable from `origin/main`
- select the Marketplace channel from the tag's minor-version parity
  (VS Code convention: an **odd** minor is a **pre-release**, an **even** minor
  is **stable**) — for example `v1.35.0` publishes to the pre-release channel
  and `v1.34.2` to the stable channel; the optional `channel` dispatch input
  (`stable` / `prerelease`, empty = derive) must agree with the parity-derived
  channel or the run fails closed, so a stable tag can never be mis-published to
  the pre-release channel (or vice versa)
- run `npm ci`, `npm run check`, `npm test`, and `npm run package`
- pre-check the live Marketplace listing for the target version and skip
  `Publish To Marketplace` when the version is already published, so reruns
  of a previously failed verifier step never re-attempt publish
- publish the located VSIX with `node scripts/runPinnedVsce.js publish --packagePath`
  (adding `--pre-release` on the pre-release channel)
- verify the live Marketplace listing with bounded `vsce show` retry through
  `node scripts/verifyMarketplaceListing.js` (20 attempts at 30s = 10 minutes)
- retain release evidence that names required validation surfaces
  (traceability audit, docs link check, tests, package, Marketplace listing, and
  closeout expectation)
- upload retained release artifacts even when listing verification times out
  (`Upload Release Evidence` runs with `if: always()`), including:
  `release-evidence/marketplace-show.json`,
  `release-evidence/marketplace-listing-verification.json`,
  `release-evidence/marketplace-prepublish-show.json`,
  `release-evidence/marketplace-prepublish-check.json`,
  `release-evidence/release-evidence-contract.json`, `coverage/**`, and the VSIX

If `Verify Marketplace Listing` times out because Marketplace propagation
exceeds the 10-minute window, the published listing is still live; rerun the
failed step with `gh run rerun <run-id> --failed` (the pre-publish check now
recognizes the already-published version and skips publish, so the rerun
will only re-execute the verifier and evidence upload). Manual confirmation
remains:

```shell
node scripts/verifyMarketplaceListing.js svelderrainruiz.vi-history-suite \
  <version> --out release-evidence/marketplace-show.json \
  --report-out release-evidence/marketplace-listing-verification.json \
  --attempts 20 --delay-ms 30000
```

The workflow uses the protected GitHub environment `marketplace-release`.
Configure that environment with required approval and `VSCE_PAT`.


## Token Handling

Marketplace publishing tokens are controlled maintainer secrets.

- Do not commit tokens.
- Do not store tokens in this repository.
- Store `VSCE_PAT` only in the protected `marketplace-release` environment.
- Require approval before the environment is released to the workflow.
- Rotate or revoke temporary Marketplace tokens after publication when used.

GitHub secret scanning and push protection are enabled for this repository.


## Non-Interactive Closeout Authentication

Standards closeout evidence relies on authenticated Git source and Docker
registry access in non-interactive environments.

Recommended preflight before `npm run closeout:evidence`:

```bash
export GIT_TERMINAL_PROMPT=0
export GIT_ASKPASS=/absolute/path/to/askpass-helper.sh
printf '%s' "$RSR_PAT" | docker login registry.gitlab.com -u oauth2 --password-stdin
```

Operational guidance:

- Use `GIT_ASKPASS` and `GIT_TERMINAL_PROMPT=0` so `git ls-remote` provenance
  checks never block on interactive prompts.
- If Docker emits `error getting credentials`, `credential helper`,
  `credsStore`, or `credHelpers`, fix the Docker credential-helper
  configuration first, then retry.
- If Docker emits `unauthorized`, `access forbidden`, or `denied`, refresh the
  token and rerun `docker login registry.gitlab.com`.
- If Docker emits `manifest unknown` or repository-not-found errors, verify the
  published image exists before rerunning closeout evidence.


## Non-Interactive Terminal Sessions (Windows `gh`/`git`)

On Windows, the VS Code integrated PowerShell terminal can hang after `gh` or
`git` commands that open a pager or the alternate screen buffer. The prompt
shows a bare `^C` and subsequent commands produce no output until a new
terminal is opened; the stuck session does not recover on its own. This is
developer-environment friction, not a product defect, but it interrupts
otherwise clean maintainer and agent release workflows.

Preflight for non-interactive maintainer/agent sessions:

```powershell
$env:GH_PAGER = 'cat'
git config core.pager cat
```

Operational guidance:

- Set `GH_PAGER=cat` (and `git config core.pager cat`) before `gh`/`git`
  calls; this eliminates most pager-driven hangs.
- Avoid `gh ... --watch` in the integrated terminal — its alternate-screen
  rendering is a frequent trigger. Poll a single
  `gh run view <id> --json status,conclusion` (or `gh pr checks <id> --json`)
  read instead.
- Keep `jq` filters free of `[...]` array constructors when passed through
  PowerShell single-quoted arguments: PowerShell parses the brackets and
  throws `Missing type name after '['`, and bracket-heavy one-liners correlate
  with the subsequent hangs. Prefer simple `tostring` string concatenation.
- If a session still gets stuck behind a `^C`, open a fresh terminal rather
  than trying to recover the current one, and re-verify any in-flight step
  (`git log`, `gh pr view`, `gh issue list`) independently — irreversible
  steps (merges, tag pushes, Marketplace approval) must be confirmed after the
  fact regardless.


## Validation Surfaces

| Surface | Role | Release Claim |
| --- | --- | --- |
| Hosted GitHub CI | Required public merge gate on Ubuntu | Required before `develop` and `main` merges |
| Branch governance in CI | Source-target branch policy | Required before `main` and `develop` pull requests merge |
| Marketplace Release workflow | Manual-dispatch, tag-only Marketplace publication | Required for Marketplace publication |
| Codespaces/devcontainer | Primary source-evaluation path | Human/source confidence |
| Diagnostic test VSIX workflow | Reporter retest package from a trusted ref | Diagnostic evidence only |
| Maintainer Windows/LabVIEW runner | Trusted installed-user validation | Maintainer evidence only |
| Maintainer Linux/LabVIEW runner | Trusted installed-user validation | Maintainer evidence only |
| Vagrant | Mandatory local release-validation attestation surface (human-run) | Required for Marketplace release readiness evidence ([[VHS-REQ-666]]), not a hosted PR merge gate |


## Activation-Time Runtime Auto-Detect

The extension performs a filesystem-only runtime probe on every activation
([[VHS-REQ-616]] and [[VHS-REQ-617]]):

- Windows scans `${ProgramFiles}\National Instruments\LabVIEW <year>[ Q1|Q3]`
  and the `Program Files (x86)` mirror; Linux scans
  `/usr/local/natinst/LabVIEW-<year>-64`; macOS hosts are treated as
  Docker-only. The probe walks `PATH` for a `docker` binary and never spawns
  child processes.
- Activation seeds `viHistorySuite.runtimeProvider`,
  `viHistorySuite.labviewVersion`, and `viHistorySuite.labviewBitness` when
  unset and repairs them when the persisted combination is not satisfiable
  by the current detection. Persisted satisfiable values are preserved
  verbatim.
- The `vihs` launcher is auto-materialized on activation
  (`labviewViHistory.prepareLocalRuntimeSettingsCli` remains as the manual
  refresh entry point) and self-heals on `MODULE_NOT_FOUND` after upgrades.
- A `VI History runtime` status bar item reflects detection outcome and a
  first-run information notice fires once per user when no runtime is
  detected (`vihs.firstRunNoRuntimeNoticeShown` globalState flag). Re-detect
  on focus events is throttled to 5 seconds.

These probes are intentionally lightweight; richer registry, daemon, or
process probes belong to `comparisonRuntimeLocator` and the `vihs --validate`
CLI surface.

---

Generated from [docs/maintainer-operations.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/maintainer-operations.md) on `develop`. Edit the source in the repository, not this page.

