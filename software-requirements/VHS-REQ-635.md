# VHS-REQ-635: Selected-File On-Demand Eligibility

## Status

Active

## Parent

VHS-SYS-REQ-018

## Area

Git History Eligibility

## Statement

The `labviewViHistory.open` command shall evaluate eligibility for
the selected URI on demand without waiting for or requiring a repository-wide
VI eligibility index before opening that file's history or returning a factual
ineligibility message.

## Acceptance Criteria

- The command path evaluates the requested URI's repository root, content
  signature, Git tracking, and minimum two modifying commits for that file.
- Opening history for one selected file does not enumerate every tracked VI in
  the repository or show repository-wide `Indexing LabVIEW VIs` progress as a
  prerequisite to the selected file result.
- Ineligible selected files produce factual, actionable messages for unknown
  LabVIEW format, no Git history, one commit, or other failed eligibility
  facts.
- Manifest menu visibility remains a hint; selected-file eligibility remains
  the command-time source of truth.
- Selected-file eligibility is independent of repository-wide indexing and
  does not depend on a repository-wide scan; the separate LabVIEW CLI and VI
  Server pre-panel prerequisite gates ([[VHS-REQ-627]], [[VHS-REQ-631]]) are unchanged
  and out of scope for this requirement.

## Agent Work Scope

- Change command open flow, selected-file history model, Git helper calls,
  manifest/menu assumptions, requirements, and verification together when the
  selected-file eligibility contract changes. Do not reintroduce
  repository-wide VI scans as a prerequisite for opening one selected file.

## Implementation References

- `src/extension.ts`
- `src/commands/openViHistoryCommand.ts`
- `src/services/viHistoryModel.ts`
- `src/services/viHistoryService.ts`
- `src/git/gitCli.ts`
- `package.json`

## Verification References

- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/viHistoryService.test.ts`
- `tests/unit/gitCli.test.ts`
- `tests/unit/packageManifest.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/extensionActivationLazySideEffects.test.ts`
- `tests/unit/openViHistoryCommand.test.ts`
- `tests/unit/viHistoryModel.test.ts`
- `tests/unit/viHistoryService.test.ts`
- `tests/unit/gitCli.test.ts`

## Change Guidance

- Prefer selected-file Git and signature checks over background repository
  inventory. If future features need repository-wide inventory, keep them
  optional and outside the blocking open-history path.

## TestID

[[TEST-635]]
