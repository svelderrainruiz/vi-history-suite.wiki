# Maintainer Operations (part 2 of 3)

## Diagnostic Test VSIX

Use the `Package Test VSIX` workflow when a reporter needs to retest a fix that
is merged to `main` or stabilized on `release/vX.Y.Z` but is not yet available
from the Marketplace.

The workflow is manual-only and trusted-ref-only. It accepts `main`,
`release/vX.Y.Z`, or an exact `vX.Y.Z` tag. It runs the same lightweight
package checks as hosted CI, uploads the generated `vi-history-suite-*.vsix` as
a 14-day Actions artifact, and can optionally create a public immutable
diagnostic prerelease named `diagnostic-test-vsix-<run-id>-<run-attempt>` for
easier reporter download.

Dispatch defaults:

- Ref: `main`, `release/vX.Y.Z`, or an exact `vX.Y.Z` tag.
- `publish_prerelease`: `false` unless a public immutable prerelease download
  link is needed.
- `issue_number`: the issue being retested, such as `61`.

Reporter install command:

```powershell
code --install-extension .\vi-history-suite-*.vsix --force
```

After installation, ask the reporter to reload VS Code, reproduce the issue,
and capture selected-file eligibility or Git history facts separately from
comparison runtime validation output. If the Marketplace extension with the same identity is already
installed, `--force` is required; uninstalling the Marketplace build first is
also acceptable.


## Windows/LabVIEW Runner

The self-hosted runner is a repository-level maintainer runner for trusted refs
only. It must not run arbitrary pull request code.

Runner settings:

- Runner name: `vihs-win-labview-sveld`
- Custom label: `vihs-windows-labview-maintainer`
- Mode: interactive `run.cmd`, not a Windows service
- Scope: `LabVIEW-Community-CI-CD/vi-history-suite`

Expected host prerequisites:

- Node.js and npm
- VS Code
- LabVIEW 2026
- LabVIEWCLI
- Git
- GitHub Actions runner application
- a PowerShell execution policy for the runner user that allows GitHub's
  temporary `.ps1` scripts, such as `CurrentUser RemoteSigned`

Validate every prerequisite at once before dispatching the workflow by running
the runner prerequisite doctor directly on the runner:

```powershell
node scripts/checkMaintainerRunnerPrerequisites.js
```

It reports each prerequisite as present or missing with remediation and exits
non-zero when any required one is absent (the same fail-fast gate the workflow
runs after checkout). Because this runs on the runner itself, you can confirm
readiness without dispatching the trusted-ref-gated workflow or cutting a
release.

The doctor also runs an **advisory** system-clock-skew preflight: it compares the
host clock to an authoritative network time source and warns when the skew
exceeds a tolerance (and degrades to an advisory `unknown` when the source is
unreachable, so it never blocks an offline host). A skewed clock makes the
runner's session token look expired to GitHub and silently knocks the runner
offline with a misleading "registration has been deleted" error, so resync the
clock (`Start-Service w32time` then `w32tm /resync`, or `Set-Date`) and, on a
dual-boot host, set Linux to treat the RTC as local time — or Windows to use UTC
— so future boots stop skewing it. Pass `--fail-on-clock-skew` to make an
over-tolerance skew a hard failure.

> **Install VS Code system-wide.** If the runner is registered as a service
> (running as `NetworkService` or another service account), install VS Code with
> the **System** installer at `C:\Program Files\Microsoft VS Code`. A user-scoped
> VS Code install under `%LOCALAPPDATA%` is not visible to a service account, so
> the integration host cannot find `code.cmd`. The runner doctor flags this case.

The runner workflow must be `workflow_dispatch` only, use read-only repository
permissions, and hard-fail unless the ref is `main`, `release/vX.Y.Z`, or an
exact `vX.Y.Z` tag. The workflow file is
`.github/workflows/windows-labview-maintainer.yml`.

Start the runner only when needed:

```powershell
cd C:\dev\github-actions-runners\vi-history-suite
.\run.cmd
```

Stop it after validation by closing the runner terminal or pressing `Ctrl+C`.


## Linux/LabVIEW Runner

The Linux maintainer runner is the sibling of the Windows runner above: a
repository-level, trusted-refs-only self-hosted runner that must not run
arbitrary pull request code. It exists so the Linux comparison-runtime matrix
(host-native LabVIEW for Linux plus the linux-container path, issue #259) can be
re-validated on real hardware on demand, in parallel with the Windows runner
(issue #378).

Runner settings:

- Runner name: `vihs-linux-labview-<host>`
- Custom label: `vihs-linux-labview-maintainer`
- Mode: interactive `run.sh`, not a systemd service
- Scope: `LabVIEW-Community-CI-CD/vi-history-suite`

Expected host prerequisites:

- Node.js and npm
- VS Code plus `xvfb` for a headless integration-host display
- LabVIEW for Linux 2026, including quarterly install dirs such as
  `LabVIEW-2026Q1-64` / `LabVIEW-2026Q3-64`
- the Linux LabVIEW CLI launcher: `LabVIEWCLI` from NI's
  `ni-labview-command-line-interface` package (`/usr/local/bin/LabVIEWCLI`);
  the older `labviewcli` and `nilvcli` names are still accepted
- Git
- Docker, for the linux-container comparison path
- GitHub Actions runner application

Validate every prerequisite at once before dispatching the workflow by running
the runner prerequisite doctor directly on the runner:

```bash
node scripts/checkMaintainerRunnerPrerequisites.js
```

It reports each prerequisite as present or missing with remediation and exits
non-zero when any required one is absent (the same fail-fast gate the workflow
runs after checkout), so you can confirm readiness without dispatching the
trusted-ref-gated workflow.

The doctor also runs an **advisory** system-clock-skew preflight that warns when
the host clock drifts past a tolerance from an authoritative network time source
(advisory `unknown` when the source is unreachable, so it never blocks an offline
host). A skewed clock silently knocks the runner offline with a misleading
GitHub "registration has been deleted" error; resync the clock and, on a
dual-boot host, fix the RTC interpretation (`timedatectl set-local-rtc 1` on
Linux, or set Windows to UTC) so future boots stop skewing it.

Register the runner once (the previously-missing infrastructure for issue #378).
Use the registration token from the repository's
`Settings > Actions > Runners > New self-hosted runner` page:

```bash
mkdir -p ~/actions-runners/vi-history-suite
cd ~/actions-runners/vi-history-suite
# Download the latest Linux x64 runner package shown on the runner page, extract it here, then:
./config.sh \
  --url https://github.com/LabVIEW-Community-CI-CD/vi-history-suite \
  --token <REGISTRATION_TOKEN> \
  --name "vihs-linux-labview-$(hostname)" \
  --labels vihs-linux-labview-maintainer \
  --unattended
```

The runner workflow must be `workflow_dispatch` only, use read-only repository
permissions, and hard-fail unless the ref is `main`, `release/vX.Y.Z`, or an
exact `vX.Y.Z` tag. The workflow file is
`.github/workflows/linux-labview-maintainer.yml`.

Start the runner only when needed:

```bash
cd ~/actions-runners/vi-history-suite
./run.sh
```

Stop it after validation by closing the runner terminal or pressing `Ctrl+C`.
The run records the same evidence shape as the Windows runner in
`runner-evidence/linux-labview-maintainer-summary.txt`.

### Durable runner + lifecycle helper (local agent iteration)

For a persistent runner that survives reboots and terminal sessions — so a local
agent can dispatch the trusted-ref-gated integration-coverage lane
(`.github/workflows/integration-coverage.yml`, [[VHS-REQ-690]]) on demand — install
the runner as a **systemd service** and manage it with the lifecycle helper:

```bash
node scripts/selfHostedRunnerLifecycle.cjs status       # dir / config / service / repo registration
node scripts/selfHostedRunnerLifecycle.cjs up           # configure (if needed) + install + start the service
node scripts/selfHostedRunnerLifecycle.cjs reconfigure  # clear a stale/deleted registration and re-register
node scripts/selfHostedRunnerLifecycle.cjs start|stop|restart
```

The helper mints the registration token via `gh` (needs a repo-scoped token) and
pipes it straight into `config.sh`, so the token is never printed. It targets the
`vihs-linux-labview-maintainer` runner in `~/actions-runners/vi-history-suite`
(overridable via `VIHS_RUNNER_*` env vars). The integration-coverage lane runs
`bootstrapLinuxVsCodeHost.js` (which `apt-get install`s `xvfb`) before the
integration host, so a headless service still gets a display — without it the
extension host segfaults with `Missing X server or $DISPLAY`.


## VI Semantic PR Review Runner (docker)

`.github/workflows/vi-semantic-pr-review.yml` ([[VHS-REQ-661]]) is a
`workflow_dispatch`-only workflow that runs the VI semantic PR review against
any target repository and pull request and posts the result as a sticky comment
on the target PR. It runs the comparison inside the
`nationalinstruments/labview:<version>-linux` container on a **GitHub-hosted
`ubuntu-latest` runner** — no self-hosted runner is required. The hosted runner
already provides Docker; the workflow pulls the NI LabVIEW image (~5 GB) itself
as a fail-fast prerequisite step, so a missing Docker daemon aborts in seconds
with an actionable message.

The only maintainer setup is the `VI_REVIEW_TARGET_TOKEN` secret (a token with
`pull-requests: write` on the target repositories), used to post the sticky
comment cross-repo. To also embed inline diff images (the optional
`publish_images` input), that token additionally needs `contents: write` (the
images are uploaded to a `vi-review-assets` branch in the target repository);
without it, image publishing is skipped best-effort and the textual review still
posts. The optional `create_commit_status` input additionally posts a gateable
"VI Semantic Review" commit status and needs `statuses: write`; it too degrades
best-effort.

### snap-packaged Docker

If the runner's Docker is installed from the snap store (Canonical's `docker`
snap), the daemon runs in a private mount namespace with its own `/tmp`. A
staging directory created under the default `/tmp` is then invisible inside the
LabVIEW container, and the comparison fails with `VI path invalid or does not
exist` even though the staged VIs exist on the host. The workflow avoids this by
pointing the CLI temp root at `$RUNNER_TEMP` (under the runner home), which snap
Docker can bind-mount. When running the CLI by hand on a snap-Docker host, set
`TMPDIR` to a directory under your home (e.g. `TMPDIR="$HOME/vihs-tmp"`) before
invoking `runViSemanticPrReview.js`. Native (non-snap) Docker is unaffected.

The standards closeout (`npm run closeout:evidence -- ... --standards-runner
docker`) is affected by the same confinement: its tracked-worktree audit
snapshot must be bind-mounted into the assurance workbench container. It now
defaults the snapshot base to a home-directory cache
(`~/.cache/vi-history-suite`) that snap Docker can share, so no `TMPDIR`
override is required. Override the base with `VIHS_CLOSEOUT_SNAPSHOT_DIR` if the
home cache is not Docker-visible on a particular host.

### Cross-repository token

`--post-comment` writes to the **target** repository (the `repository` input),
not to `vi-history-suite`. The workflow's own `GITHUB_TOKEN` can only access its
own repository, so the workflow passes a repository secret,
`VI_REVIEW_TARGET_TOKEN`, as `GH_TOKEN` to the CLI. Provision this secret with a
PAT or GitHub App token that has `pull-requests: write` / `issues: write` on the
repositories you intend to review. The workflow is fail-closed to trusted
`vi-history-suite` refs so the privileged token can never be exercised from an
untrusted branch.

Dispatch it with the target `repository` (`owner/repo`), `pr_number`, and
optional `container_image_version` (default `2026q1`). It uploads the produced
review Markdown and JSON as the `vi-semantic-pr-review-<run_id>` artifact.

### Reusing the review from another LabVIEW repository

The review steps live in a reusable `workflow_call` workflow,
`.github/workflows/vi-semantic-pr-review-callable.yml`, so any LabVIEW
repository can run the review with a thin caller workflow instead of copying
the YAML:

```yaml
jobs:
  review:
    uses: LabVIEW-Community-CI-CD/vi-history-suite/.github/workflows/vi-semantic-pr-review-callable.yml@<ref>
    with:
      repository: <owner/repo>
      pr_number: '<n>'
      container_image_version: '2026q1'
      enforce_trusted_ref: false   # external callers rely on their own branch protections
    secrets:
      VI_REVIEW_TARGET_TOKEN: ${{ secrets.VI_REVIEW_TARGET_TOKEN }}
```

The consumer needs no self-hosted runner: the reusable workflow runs on a
GitHub-hosted `ubuntu-latest` runner and pulls the NI LabVIEW image itself. The
consumer only provides a token with `pull-requests: write` on the target
repository. The maintainer dispatch workflow above delegates to this same unit
with `enforce_trusted_ref: true`, so both share one source of truth.

### Automatic review on every PR (including fork PRs)

To review PRs automatically — with no `/comment` or label — a consuming LabVIEW
repository copies the template
[docs/consumer-workflows/vi-semantic-review-on-pr.yml](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/consumer-workflows/vi-semantic-review-on-pr.yml)
into its own `.github/workflows/` and sets one secret,
`VI_REVIEW_DISPATCH_TOKEN` (a least-privilege token with `actions: write` on
`vi-history-suite`). On every PR open/synchronize/reopen the template dispatches
the review here, which posts the sticky comment back to the PR using
`vi-history-suite`'s own `VI_REVIEW_TARGET_TOKEN` — so the consuming repo never
holds a target-write token.

Key safety properties (asserted by `tests/unit/viSemanticReviewOnPrTemplate.test.ts`):

- It runs on `pull_request_target` so it works for fork PRs (which get no
  secrets on a plain `pull_request`), but it **never checks out or runs the
  untrusted PR code** — it only dispatches; the VIs are compared in the isolated
  LabVIEW container here.
- The dispatch is gated on the PR author's **real repository permission**
  (`admin`/`write`/`maintain`), resolved via the API. Do **not** gate on the
  event payload's `author_association`: it reports `CONTRIBUTOR` for fork PRs
  even for org members, which silently skips trusted authors. Untrusted PRs are
  not auto-reviewed; a maintainer can still trigger the review manually.

---

Generated from [docs/maintainer-operations.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/maintainer-operations.md) on `develop`. Edit the source in the repository, not this page.

