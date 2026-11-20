# VHS-REQ-647: Published Container Image Tag Discovery

## Status

Active

## Parent

VHS-SYS-REQ-019

## Area

Runtime Discovery

## Statement

The extension shall discover available LabVIEW container versions by
querying the Docker Hub `nationalinstruments/labview` tag list with an
anonymous, read-only, bounded request, filtering the result to the active
platform and the supported year floor through the [[VHS-REQ-646]] model.

## Acceptance Criteria

- Discovery uses an anonymous read-only HTTPS request with a bounded timeout
  and bounded paging, performed lazily (on picker open), never on activation.
- Returned tags are parsed and namespace-pinned through [[VHS-REQ-646]]; tags that
  do not parse, target a different platform, or fall below the supported year
  floor are excluded, and results are ordered newest-first.
- Network failure, timeout, or a non-success response degrades gracefully to an
  empty result plus a non-fatal note rather than throwing, so selection falls
  back to local images and the default.
- The fetch boundary is injected so discovery is unit-tested without real
  network access.

## Agent Work Scope

- Add the registry tag-discovery function behind an injected fetch boundary and
  the default bounded HTTPS fetcher; return parsed, ordered, platform-filtered
  versions plus a fail-soft note.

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

- Keep the request anonymous, read-only, and bounded; never add credentials or
  unbounded retries, and keep registry unavailability non-fatal.

## TestID

[[TEST-647]]
