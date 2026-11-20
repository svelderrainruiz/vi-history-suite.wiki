# VHS-REQ-696: Governed Control-Plane Write Path

## Status

Active

## Parent

VHS-SYS-REQ-013

## Area

CI And Developer Environment

## Statement

The repository shall provide the control-plane's single acting
surface as a fail-closed, default-disabled governed write path, so the agent can
mirror verified repository truth (and, in future tiers, take approved actions)
only under an explicit committed enablement and per-tier authorization. No write
is possible unless a human has committed the enablement flag; every applied
write is recorded for auditability.

## Acceptance Criteria

- A committed `control-plane-write.json` governs the write path; the write path
  is disabled unless it declares `enabled: true`, and a missing or malformed
  config fails closed to disabled rather than enabled.
- `authorizeWrite` refuses every write when the path is disabled or the action's
  tier is not enabled; Tier 1 board-sync (mirroring directly-verified read-model
  truth onto the project board) requires the enablement flag but no per-action
  approval, while all other tiers additionally require a server-verified approver
  from the committed allowlist.
- The Tier 1 planner proposes only board updates it can directly verify (a linked
  pull request is merged implies the item is Done and Proven) and never infers
  state; the executor applies updates and records each to an append-only write
  log only when the gate authorizes, and does nothing when disabled.
- The Tier 2 annotate path (open/label/comment on an issue or pull request) is
  default-disabled and, when its tier is enabled, additionally requires a
  server-verified allowlisted approver: its pure planner validates and normalizes
  the proposed actions (dropping malformed entries), and its executor applies and
  append-logs each action only when the gate authorizes, doing nothing otherwise.
- The Tier 3 merge-queue path (arm auto-merge on, or dequeue, a pull request) is
  default-disabled and, when its tier is enabled, additionally requires a
  server-verified allowlisted approver: its pure planner validates and
  de-duplicates the proposed actions (dropping malformed entries), and its
  executor applies and append-logs each action only when the gate authorizes,
  doing nothing otherwise.
- The Tier 4 create-work path (open a new tracking issue) is default-disabled
  and, when its tier is enabled, additionally requires a server-verified
  allowlisted approver: its pure planner validates and de-duplicates the proposed
  work items by title (dropping malformed entries), and its executor creates and
  append-logs each item only when the gate authorizes, doing nothing otherwise.
- The command-line runner for Tier 1 board-sync wires the live board-sync
  collector, the governed write path, and the live `gh project item-edit`
  executor behind the gate: it reports the gate posture and, when the gate
  refuses, applies nothing and does not read the live board; when authorized it
  defaults to a dry run that reports the number of updates that would mirror
  directly-verified truth without writing, and only applies (and append-logs)
  those updates when explicitly invoked with `--apply`, failing closed on a live
  read/write error.
- The command-line runner for Tier 2 annotate wires the proposed-action loader,
  a live server-verification boundary (a write-permission repository
  collaborator is verified; anyone else or a gh error verifies nobody), the
  governed write path, and the live `gh` annotate executor behind the gate: the
  enablement and tier are checked before any live approver verification, so a
  disabled path reaches out to no one; when authorized for a server-verified
  allowlisted approver it defaults to a dry run that reports the number of
  well-formed actions that would be applied without writing, and only applies
  (and append-logs) them when explicitly invoked with `--apply`, failing closed
  on a live verification/write error.
- The command-line runner for Tier 3 merge-queue wires the proposed-action
  loader, the same live server-verification boundary, the governed write path,
  and the live `gh` merge-queue executor behind the gate: the enablement and
  tier are checked before any live approver verification; when authorized for a
  server-verified allowlisted approver it defaults to a dry run that reports the
  number of well-formed actions that would be applied without writing, and only
  acts when explicitly invoked with `--apply` — arming auto-merge via
  `gh pr merge --auto --rebase` or dequeuing via a PR node-id lookup then the
  `dequeuePullRequest` GraphQL mutation, append-logging each action and failing
  closed on a live verification/write error.
- The command-line runner for Tier 4 create-work wires the proposed-action
  loader, the same live server-verification boundary, the governed write path,
  and the live `gh issue create` executor behind the gate: the enablement and
  tier are checked before any live approver verification; when authorized for a
  server-verified allowlisted approver it defaults to a dry run that reports the
  number of well-formed work items that would be created without writing, and
  only creates them (append-logging each) when explicitly invoked with
  `--apply`, failing closed on a live verification/write error.

## Agent Work Scope

- Keep the gate fail-closed and the planner pure/injectable; add higher action
  tiers only behind the committed enablement and server-verified per-action
  approval, never as an always-on capability.

## Implementation References

- `scripts/controlPlaneWrite.js`
- `control-plane-write.json`

## Verification References

- `tests/unit/controlPlaneWriteScript.test.ts`

## Evidence Files

- `tests/unit/controlPlaneWriteScript.test.ts`

## Change Guidance

- Never enable a tier by default; enablement is a committed, reviewed change.
  Keep Tier 1 limited to directly-verified truth and require server-verified
  approval for any tier that acts beyond mirroring.

## TestID

[[TEST-696]]
