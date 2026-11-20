# VHS-REQ-648: Local Container Image Tag Discovery

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Runtime Discovery

## Statement

The extension shall discover available LabVIEW container versions
from images already present on the local Docker host, merge them with published
results into one availability catalog, and keep already-pulled images
selectable offline without needless re-pulls.

## Acceptance Criteria

- Local discovery enumerates `nationalinstruments/labview` images on the host
  and parses each reference through [[VHS-REQ-646]].
- The merged catalog marks each version's local presence and registry
  publication so selection surfaces can distinguish already-pulled from
  available-to-pull, and a locally present version is retained even when the
  registry list omitted it.
- Local discovery requires no network and succeeds in an air-gapped
  environment; absence of the Docker CLI yields an empty result, not an error.
- The default `docker images` lister distinguishes three Docker states so a
  present image is never mislabeled: the CLI absent (spawn error) resolves to
  an empty list (nothing pulled), the CLI present but the daemon unreachable
  (non-zero exit) rejects, and success (exit 0) resolves the parsed list. On a
  lister rejection, local discovery sets `localPresenceUnknown` and returns an
  empty version list with a note, so consumers can report local presence as
  *unknown* rather than empty; a resolved empty list does not set the flag.
- The Docker enumeration boundary is injected and unit-tested without invoking
  real Docker.

## Agent Work Scope

- Add the local enumeration function behind an injected command boundary, the
  default `docker images` lister, and the merge function (de-duplicated by
  canonical tag, newest-first).

## Implementation References

- `src/tooling/containerImageCatalog.ts`
- `src/commands/pickContainerImageVersionCommand.ts`

## Verification References

- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/pickContainerImageVersionCommand.test.ts`
- `tests/unit/requirementsDocs.test.ts`

## Evidence Files

- `tests/unit/containerImageCatalog.test.ts`
- `tests/unit/pickContainerImageVersionCommand.test.ts`

## Change Guidance

- Treat the local list as authoritative for the offline/already-pulled case;
  merging with registry results must not drop a locally present version.

## TestID

[[TEST-648]]
