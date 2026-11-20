# VHS-REQ-599: Optional Vagrant Helper

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

Vagrant shall remain an optional, human-run local validation helper
that hosted CI never requires and that is never wired into
`.github/workflows`. The mandatory local release attestation the Vagrant lane
produces is governed separately by [[VHS-REQ-666]]; Vagrant itself imposes no
hosted-CI hypervisor dependency.

## Acceptance Criteria

- Vagrant documentation states its CI-independent role and its
  release-attestation relationship to [[VHS-REQ-666]].
- `npm run vagrant:validate` remains available.
- Hosted CI does not require a Vagrant or hypervisor install.
- Vagrant provisioning scripts prepare the guest environment without CI
  dependency.

## Agent Work Scope

- Change Vagrant docs, package scripts, and optional helper files together.

## Implementation References

- `docs/vagrant.md`
- `vagrant/Vagrantfile`
- `vagrant/provision/bootstrap.ps1`
- `vagrant/provision/prepare-cold-labview.ps1`
- `package.json`

## Verification References

- `tests/unit/packageManifest.test.ts`
- `manual:vagrant-validate-when-installed`

## Evidence Files

- None: reason code generic-evidence-only, see docs/testing/wiki-stub-reasons.json.

## Change Guidance

- Keep Vagrant useful for humans and free of any hosted-CI hypervisor
  dependency; the release gate it feeds ([[VHS-REQ-666]]) is enforced by reading a
  committed ledger, never by invoking Vagrant inside `.github/workflows`.

## TestID

[[TEST-599]]
