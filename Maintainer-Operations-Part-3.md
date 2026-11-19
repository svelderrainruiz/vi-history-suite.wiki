# Maintainer Operations (part 3 of 3)

## Evidence

Maintainer evidence should be small and repeatable:

- trusted-ref decision line (`allowed`/`blocked`) with evaluated ref facts
- workflow run URL
- commit ref and SHA
- release baseline tag and SHA
- runner name and runner labels
- Node/npm versions
- VS Code path
- LabVIEW/LabVIEWCLI paths and LabVIEWCLI detection result
- VSIX evidence path recorded in `runner-evidence/windows-labview-maintainer-summary.txt`
- packaged VSIX artifact from that run (`vi-history-suite-*.vsix`)
- Marketplace release workflow URL and tag ref for publication evidence
- `release-evidence/marketplace-show.json` from post-publish verification
- `release-evidence/marketplace-listing-verification.json` with bounded retry
  attempt outcomes (`--attempts`, `--delay-ms`, and total bounded window)
- `release-evidence/release-evidence-contract.json` naming required validation
  surfaces and retained artifacts for release closeout
- retained `coverage/**` output from the Marketplace release test run
- closeout evidence generated with `npm run closeout:evidence`, including
  mandatory quick-triage, `release-gate`, and `26514-review` standards-review
  output from host Python or the Docker assurance workbench fallback

What this evidence proves:

- a trusted maintainer workflow run executed on the maintainer runner label
- the run captured factual host/tooling context and trusted-ref gating outcome
- the run produced or explicitly failed to produce the expected VSIX evidence
- a protected environment approved tag-only Marketplace publication triggered by manual maintainer dispatch
- the live Marketplace listing contained the released version after publication
- optional diagnostic prerelease evidence is unique per workflow run attempt
  and not an edited or clobbered prior release
- a bounded Marketplace listing retry window distinguished propagation lag from
  a publication or listing verification failure

What this evidence does **not** prove:

- diagnostic VSIX publication is Marketplace publication
- self-hosted validation is a public PR gate
- untrusted refs were ever allowed to execute maintainer validation
- a diagnostic prerelease is a stable latest-download endpoint

Do not claim Vagrant evidence unless the Vagrant issue is run on a
Vagrant-capable host and recorded separately.


## Local Standards Issue Triage

For newly filed issues, maintainers can run the local standards-review triage
helper before selecting a requirement, branch, and validation lane:

```shell
npm run issue:standards-triage -- --issue <issue-number>
```

The helper captures `gh issue view` metadata, creates a Docker-visible tracked
worktree snapshot, and runs the `repo-standards-review` workbench image against
that snapshot with:

- `requirements_quality_check.py --requirements-spec-scope system --json`
- `repo_evidence_scan.py --profile quick-triage --include-snippets`
- `run_assurance.py --profile quick-triage --output gate-scorecard`

Artifacts are retained under
`assurance-issue-triage-evidence/issue-<issue-number>/`, which is ignored by the
repo. The default image is
`registry.gitlab.com/svelderrainruiz/repo-standards-review/assurance-workbench:main`;
the helper pulls that published image after a local inspect miss. Use
`--image repo-standards-review-assurance-workbench:local` only when testing a
locally built workbench that is already present in the local Docker image cache.
The output is advisory triage evidence, not a hosted CI gate or issue-closeout
substitute.


## Local Multi-Standard Audit

For a repo-wide assurance pass after standards-related changes, maintainers can
run the local multi-standard audit helper:

```shell
npm run standards:audit
```

The helper creates a Docker-visible tracked worktree snapshot, prepares the
published standards workbench image with the same default-image pull behavior as
issue triage, and writes retained artifacts under
`assurance-multi-standards-evidence/<run-id>/`. The audit runs direct 29148 and
26514 checks plus the multi-profile workbench set:

- `requirements_quality_check.py --requirements-spec-scope system --json`
- `external_user_information_check.py --json`
- `quick-triage`
- `release-gate`
- `26514-review`
- `due-diligence`
- `compliance-uplift`
- `portfolio-review` with `portfolio-table` output

Use the generated `audit-summary.md` and `audit-summary.json` to prioritize
follow-up issues. Direct requirements or user-information findings are the first
fix candidates; profile gate failures are cross-standard candidates that should
be reviewed with the saved profile evidence. The command is local advisory
evidence, not a hosted CI gate or release substitute.

Human review should start with `audit-summary.md`; automation and later triage
should consume `audit-summary.json`. Schema version `1` retains the stable
machine-consumer contract: direct-check status and checked paths, snapshot
metadata, exact command provenance, per-profile score-file provenance, coverage
rationale rows, evidence rows, gate-strength rows, high-confidence gate-basis
rows, and lower-confidence or missing-proof gate-detail rows. Each grouped
standards row must keep its retained `standards`, `profiles`, and `scoreFiles`
arrays even when the Markdown rendering groups or compacts the same evidence.


## Local Assurance State

After retaining a multi-standard audit packet, maintainers can normalize it into
a planning-ready local assurance state:

```shell
npm run assurance:state -- --audit-run-id <standards-audit-run-id>
```

The helper writes `assurance-state.json` and `assurance-state.md` under
`assurance-state-evidence/<run-id>/`, which is ignored by the repo. The MVP reads
the retained `audit-summary.json`, preserves the audit source path, standards,
profiles, score files, checked paths, snapshot metadata, command provenance,
confidence, basis, and optional issue/PR/merge metadata, then classifies each
normalized signal as `green`, `candidate`, `known`, `resolved`, or
`needs-review`. Use `--issue-link`, `--pr-link`, `--merge-sha`, and
`--requirement` when connecting the local state packet to a triage, PR, or
post-merge closeout loop. The state packet is advisory planning evidence; it
does not replace hosted CI, requirements health, traceability, DoD, package, or
PR-gate validation.

When post-merge review sweeps find Codex, CodeQL, or maintainer findings that
belong in the planning packet, pass repeatable `--review-finding` JSON values:

```shell
npm run assurance:state -- --audit-run-id <standards-audit-run-id> \
  --review-finding '{"state":"resolved","url":"https://github.com/org/repo/pull/1#discussion_r1","title":"Fixed post-merge review finding","source":"chatgpt-codex-connector","basis":"Fixed by PR #2."}'
```

Each review finding becomes a classified `post-merge-review` signal and retains
the supplied URL, title, source, and basis in the JSON and Markdown outputs.


## External Marketplace Verification

The Marketplace extension identity `svelderrainruiz.vi-history-suite` is tested
statically through `tests/unit/packageManifest.test.ts` and
`tests/unit/publicDocSourceLinks.test.ts`, but the live Marketplace listing
itself requires verification after publication.

Manual verification steps:

1. Run the `vsce show` command or the bounded verification helper:

   ```powershell
   node scripts/runPinnedVsce.js show svelderrainruiz.vi-history-suite --json
   node scripts/verifyMarketplaceListing.js svelderrainruiz.vi-history-suite 1.4.2 --out release-evidence/marketplace-show.json --report-out release-evidence/marketplace-listing-verification.json --attempts 6 --delay-ms 30000
   ```

2. Confirm the returned URLs use the organization repository as their base:

   ```text
   repository.url = https://github.com/LabVIEW-Community-CI-CD/vi-history-suite.git
   bugs.url = https://github.com/LabVIEW-Community-CI-CD/vi-history-suite/issues
   ```

3. Visit the Marketplace listing page and confirm the source repository link
   leads to the organization repository, not the old personal repository.

This external evidence reference is documented in RTM as
`external:vscode-marketplace-svelderrainruiz.vi-history-suite` for [[VHS-REQ-600]].


## Post-Publish Reconciliation Checklist

After any Marketplace publish, use this checklist to verify that the live
listing reflects the expected source, support, and identity metadata. This
checklist is verification-only and does not require Marketplace credentials.

### Checklist

- [ ] **Extension Identity**: Confirm the Marketplace listing shows
      `svelderrainruiz.vi-history-suite` as the extension identifier.
- [ ] **Published Version**: Confirm the Marketplace version matches the
      released tag (e.g., `1.4.1` for `v1.4.1`).
- [ ] **Source URL**: Confirm the Marketplace "Repository" link points to
      `https://github.com/LabVIEW-Community-CI-CD/vi-history-suite`.
- [ ] **Support URL**: Confirm the Marketplace "Issues" or "Support" link
      points to
      `https://github.com/LabVIEW-Community-CI-CD/vi-history-suite/issues`.
- [ ] **Repository URL**: Confirm the `vsce show` output shows the organization
      repository URL, not the old personal repository.
- [ ] **Installed Bundled Docs**: After installing the published version in
      VS Code, confirm the bundled `README.md` and `CHANGELOG.md` display the
      organization repository links, not the old personal repository.

### Verification Commands

Run these commands to gather evidence without Marketplace credentials:

```powershell
# Show live Marketplace metadata (no credentials required)
node scripts/runPinnedVsce.js show svelderrainruiz.vi-history-suite --json

# Confirm local package.json matches expectations
npm run check
npx vitest run tests/unit/packageManifest.test.ts tests/unit/publicDocSourceLinks.test.ts
```

### Reporting Stale Links

If the Marketplace listing shows stale source or support links after a publish:

1. File an issue using the First-Time Onboarding Feedback template at
   `https://github.com/LabVIEW-Community-CI-CD/vi-history-suite/issues/12`.
2. Include the `vsce show` JSON output and a screenshot of the Marketplace page.
3. Do not attempt to fix the listing without coordinating with the maintainer
   who owns the Marketplace publisher credentials.

---

Generated from [docs/maintainer-operations.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/maintainer-operations.md) on `develop`. Edit the source in the repository, not this page.

