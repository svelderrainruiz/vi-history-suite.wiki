# VHS-REQ-691: Agent Operating Control-Plane Capability

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

The repository shall provide an agent operating control-plane that
exposes live repository ground-truth to agents through read-only,
schema-versioned read-models, so an agent's behavior is driven by verifiable
current state rather than potentially stale documentation. The control-plane's
read surfaces require live GitHub authorization and fail closed when it is
absent rather than degrading to assumed defaults; any acting (write) surface is
governed and default-disabled, tracked separately under its own requirement.

## Acceptance Criteria

- The control-plane exposes repository ground-truth as a self-describing,
  read-only packet carrying a top-level `$schema` and `schemaVersion`, so a
  consumer can identify and validate the contract without out-of-band
  knowledge.
- Control-plane read surfaces fail closed when live GitHub authorization is
  missing — exiting nonzero with an actionable message and emitting no packet —
  rather than falling back to documented defaults.

## Agent Work Scope

- Grow the control-plane read-first: add read-model domains and surfaces behind
  the stable schema before designing any acting surface; keep all write actions
  under the governed, default-disabled write-path requirement.

## Implementation References

- `scripts/readRepoTruth.js`
- `package.json`

## Verification References

- `tests/unit/readRepoTruthScript.test.ts`

## Evidence Files

- `tests/unit/readRepoTruthScript.test.ts`

## Change Guidance

- Keep read surfaces read-only and fail-closed-on-auth; introduce acting
  surfaces only under [[VHS-REQ-696]] and never enable them by default.

## TestID

[[TEST-691]]
