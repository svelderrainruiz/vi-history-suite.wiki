# VHS-REQ-666: Mandatory Local Vagrant Release Attestation

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

Kicking off a marketplace release shall require a fresh local
Vagrant Windows/LabVIEW validation attestation for the exact release version.
The maintainer runs the Vagrant lane locally and records a release-gating
attestation into the committed runtime-validation ledger; the
release-readiness check exposes an opt-in gate that fails closed unless that
attestation matches the release version, and the marketplace-release workflow
runs that gate before publishing. Enforcement reads the committed ledger, so
hosted CI needs no hypervisor and the workflow YAML never names the Vagrant
helper ([[VHS-REQ-599]] alignment).

## Acceptance Criteria

- `scripts/checkReleaseReadiness.js --require-release-attestation` appends a
  gating `release-attestation` check that passes only when a `releaseGating`
  track in the runtime-validation ledger has `lastValidatedVersion` equal to
  the release version; an absent or stale gating track fails the check and, in
  `--strict` mode, exits nonzero.
- Without `--require-release-attestation` the readiness verdict is unchanged
  (the three advisory checks plus the display-only runtime line), preserving
  the [[VHS-REQ-615]].13 contract.
- The marketplace-release workflow runs the attestation gate
  (`--strict --require-release-attestation`) before the publish step, reading
  the committed runtime-validation ledger, and the workflow YAML contains no
  Vagrant reference.
- `npm run vagrant:validate:release` runs the Vagrant lane and, on a passing
  in-guest comparison, records the release-gating attestation into the ledger
  via `scripts/recordRuntimeValidation.js`.
- Under `--require-release-attestation` the readiness gate also appends a
  CI-safe `box-manifest-integrity` check that fails closed unless the
  committed `vagrant/box-manifest.json` is present, matches the
  `vi-history-suite/vagrant-box-manifest@v1` schema, has a 64-hex `sha256`, a
  positive-integer `sizeBytes`, and a non-empty `recordedForVersion`. The
  check does not require `recordedForVersion` to equal the release version
  (the box is identified by its `sha256` and is regenerated only when
  rebuilt, while the release version bumps every release; attestation
  freshness is enforced separately by the `release-attestation` check). The
  check reads only the committed manifest (never the box
  artifact), so it needs no hypervisor in hosted CI; byte-level box hashing
  stays in `scripts/verifyVagrantBox.cjs --verify` as a maintainer-local step.
- Under `--require-release-attestation` the readiness gate also appends a
  `box-provenance-binding` check that fails closed when a release-gating track
  records a structured `boxSha256` that does not equal the committed box
  manifest's `sha256`. A gating track with no recorded `boxSha256` soft-passes
  so pre-binding attestations are not forced to re-record;
  `scripts/recordRuntimeValidation.js --box-sha256` records the structured
  binding, and the Vagrant release/proof drivers pass the committed box
  manifest `sha256` automatically.

## Agent Work Scope

- Change the readiness gate, the release workflow gate step, the ledger
  release-gating track, and the maintainer/vagrant docs together; keep the
  gate enforced by reading the committed ledger and never invoke Vagrant from
  `.github/workflows`.

## Implementation References

- `scripts/checkReleaseReadiness.js`
- `.github/workflows/marketplace-release.yml`
- `docs/requirements/runtime-validation-ledger.json`
- `vagrant/box-manifest.json`
- `package.json`
- `docs/vagrant.md`
- `docs/maintainer-operations.md`

## Verification References

- `tests/unit/releaseReadinessScript.test.ts`
- `tests/unit/marketplaceReleaseWorkflow.test.ts`
- `tests/unit/packageManifest.test.ts`
- `manual:vagrant-validate-release`

## Evidence Files

- `tests/unit/marketplaceReleaseWorkflow.test.ts`
- 1 further cited test file(s) are omitted by the page-margin cap, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep the mandatory attestation enforced through the committed ledger and the
  readiness gate; never satisfy it by naming or invoking Vagrant inside
  `.github/workflows`, and never make the gate default-on for local advisory
  readiness runs.

## TestID

[[TEST-666]]
