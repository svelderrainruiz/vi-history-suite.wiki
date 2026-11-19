# ADR-0003: Dynamic LabVIEW Container Image Selection (part 2 of 2)

## Appendix: Proposed Requirement Hierarchy

The following requirement text is drop-in ready for promotion into the active
requirements package. On promotion, each block's `Status` becomes `Active`, the
RTM rows are added with the references below (new files created during
implementation), and `id-index.csv` rows are added. Until then this appendix is
the authoritative draft and the live requirements package is unchanged.

#### VHS-SYS-REQ-019: Selectable LabVIEW Container Runtime Versions (System)

- Status: Proposed
- Area: Runtime
- Statement: The system shall let users select among the LabVIEW container image
  versions that are actually available — across release year, quarter, and patch
  revision, for both the Windows-container and Linux-container providers — and
  shall derive the selectable set from published registry tags and locally
  present images, so that newly published images (including future release years
  and new patch revisions) become selectable without modifying extension source.
- Acceptance Criteria:
  - Selectable container versions are derived at runtime from discovered image
    tags, not from a hardcoded single tag per platform.
  - A newly published LabVIEW image (a new patch within a supported
    year/quarter, or a new supported year/quarter) becomes selectable with no
    source-code change and no extension update, once it is present on the
    configured registry namespace or pulled locally.
  - Selection is available for both the Windows-container and Linux-container
    providers.
  - When no explicit selection is made, the system resolves a deterministic
    newest-supported default that preserves the prior pinned behavior for the
    current release.
  - An explicitly selected version that is not available fails closed with a
    classified, actionable reason rather than silently substituting a different
    version.
- Children: [[VHS-REQ-646]], [[VHS-REQ-647]], [[VHS-REQ-648]], [[VHS-REQ-649]], [[VHS-REQ-650]].

#### [[VHS-REQ-646]]: LabVIEW Container Image Tag Model

- Status: Proposed
- Parent: VHS-SYS-REQ-019
- Area: Runtime Discovery
- Statement: The extension shall provide a pure model that parses, formats, and
  orders `nationalinstruments/labview` image tags of the form
  `<year>q<quarter>[patch<n>]-<windows|linux>` into structured
  `{ year, quarter, patch, platform }` data.
- Acceptance Criteria:
  - A strict parser accepts `2026q1-windows`, `2026q1patch2-windows`, and
    `2026q1-linux` and decomposes each into year (4-digit), quarter (1–4),
    optional patch (>=1), and platform (`windows` | `linux`).
  - Any string that does not match the grammar, or whose repository is not the
    official `nationalinstruments/labview` namespace, is rejected (returns no
    parsed value) and never produces an image reference.
  - Ordering is deterministic newest-first by year, then quarter, then patch,
    where a higher patch is newer and the base (no-patch) release is the oldest
    within its year/quarter group.
  - A formatter reconstructs the canonical full image reference from structured
    data; round-tripping parse→format is identity for every valid tag.
  - The model is platform-pure (no I/O, no Docker, no network) and unit-tested.
- Agent Work Scope:
  - Add a `containerImageCatalog` model module exposing the parser, formatter,
    and comparator. No locator or settings wiring in this requirement.
- Implementation References:
  - `src/tooling/containerImageCatalog.ts` (new)
- Verification References:
  - `tests/unit/containerImageCatalog.test.ts` (new)
  - `tests/unit/requirementsDocs.test.ts`
- Change Guidance:
  - Keep the grammar and namespace pin strict; widening either is a security
    decision (see ADR-0003 Security Considerations), not a cosmetic change.

#### [[VHS-REQ-647]]: Published Container Image Tag Discovery

- Status: Proposed
- Parent: VHS-SYS-REQ-019
- Area: Runtime Discovery
- Statement: The extension shall discover available LabVIEW container versions by
  querying the configured Docker Hub `nationalinstruments/labview` tag list with
  an anonymous, read-only, bounded request, filtering the result to the active
  platform and the supported year floor through the [[VHS-REQ-646]] model.
- Acceptance Criteria:
  - Discovery issues an anonymous read-only HTTPS request with a bounded timeout
    and is performed lazily (on picker open or Docker compare), never on
    activation.
  - Returned tags are parsed and namespace-pinned through [[VHS-REQ-646]]; tags that
    do not parse, target the wrong platform, or fall below the supported year
    floor are excluded.
  - Network failure, timeout, or a non-success response degrades gracefully:
    discovery returns no registry results and surfaces a non-fatal note rather
    than throwing, so selection falls back to local images and the default.
  - The discovery boundary is injected (dependency) so it is unit-tested without
    real network access.
- Agent Work Scope:
  - Add a registry tag-discovery function behind an injected fetch boundary;
    return parsed, ordered, platform-filtered versions plus a fail-soft note.
- Implementation References:
  - `src/tooling/containerImageCatalog.ts` (new)
  - `src/reporting/comparisonRuntimeLocator.ts`
- Verification References:
  - `tests/unit/containerImageCatalog.test.ts` (new)
  - `tests/unit/comparisonRuntimeLocator.test.ts`
  - `tests/unit/requirementsDocs.test.ts`
- Change Guidance:
  - Keep the request anonymous, read-only, and bounded; never add credentials or
    unbounded retries. Registry unavailability must remain non-fatal.

#### [[VHS-REQ-648]]: Local Container Image Tag Discovery

- Status: Proposed
- Parent: VHS-SYS-REQ-019
- Area: Runtime Discovery
- Statement: The extension shall discover available LabVIEW container versions
  from images already present on the local Docker host, so already-pulled images
  are selectable offline and are not needlessly re-pulled.
- Acceptance Criteria:
  - Local discovery enumerates `nationalinstruments/labview` images on the host
    (e.g. via `docker images`) and parses each tag through [[VHS-REQ-646]].
  - Each discovered version is marked as locally present so selection surfaces
    can distinguish "already pulled" from "available to pull".
  - Local discovery requires no network and succeeds in an air-gapped
    environment; absence of the Docker CLI yields an empty result, not an error.
  - The Docker enumeration boundary is injected and unit-tested without invoking
    real Docker.
- Agent Work Scope:
  - Add a local image enumeration function behind an injected command boundary;
    merge its results with registry results, de-duplicated by canonical tag.
- Implementation References:
  - `src/tooling/containerImageCatalog.ts` (new)
  - `src/reporting/comparisonRuntimeLocator.ts`
- Verification References:
  - `tests/unit/containerImageCatalog.test.ts` (new)
  - `tests/unit/requirementsDocs.test.ts`
- Change Guidance:
  - Treat the local list as authoritative for the offline/already-pulled case;
    merging with registry results must not drop a locally present version.

#### [[VHS-REQ-649]]: Container Image Version Selection Setting And Quick-Pick

- Status: Proposed
- Parent: VHS-SYS-REQ-019
- Area: Menu Gating
- Statement: The extension shall expose a container image version setting and a
  quick-pick command that lists discovered versions newest-first, marks
  locally-present versions, and resolves the user's choice (or the
  newest-supported default when unset) to the concrete image reference consumed
  by the comparison runtime.
- Acceptance Criteria:
  - A `viHistorySuite.container.imageVersion` setting (string) accepts a canonical
    tag or version token; unset resolves to the deterministic newest-supported
    default for the active platform.
  - A quick-pick command lists discovered versions ordered newest-first, labels
    each with year/quarter/patch, and annotates whether each is locally present
    or available to pull.
  - The chosen version resolves to the full image reference for the active
    provider platform (Windows or Linux) and persists to the setting.
  - When discovery yields nothing (offline and nothing pulled), the picker still
    offers the default and explains how to pull it; selection never crashes.
  - The setting is documented in `package.json` and treated as a
    trust-restricted, executable-naming input.
- Agent Work Scope:
  - Add the contributed setting and a `labviewViHistory.pickContainerImageVersion`
    command; reuse the existing runtime quick-pick patterns. Resolution logic is
    window-free and unit-tested; the command surface is thin.
- Implementation References:
  - `package.json`
  - `src/commands` (new container-image quick-pick command)
  - `src/reporting/comparisonRuntimeLocator.ts`
- Verification References:
  - `tests/unit/packageManifest.test.ts`
  - `tests/unit/comparisonRuntimeLocator.test.ts`
  - `tests/unit/requirementsDocs.test.ts`
- Change Guidance:
  - Keep the default resolution backward-compatible: an unset setting must
    reproduce today's pinned tag for the current release.

#### [[VHS-REQ-650]]: Selected Container Version Drives Both Providers With Fail-Closed Acquisition

- Status: Proposed
- Parent: VHS-SYS-REQ-019
- Area: Runtime Discovery
- Statement: The comparison runtime locator shall consume the resolved container
  image version for both the Windows-container and Linux-container providers, and
  shall fail closed with a classified, actionable reason when an explicitly
  selected version is unavailable, rather than silently substituting a different
  version.
- Acceptance Criteria:
  - The resolved image reference replaces the hardcoded per-provider default in
    the locator for both `windows-container` and `linux-container`.
  - An explicitly selected version that is neither locally present nor
    acquirable produces a classified blocked reason with actionable guidance
    (which version was requested and how to pull it); no silent downgrade
    occurs.
  - The existing acquire-before-launch behavior is preserved for a selected
    version that is available on the registry but not yet pulled.
  - A discovered, supported version no longer resolves to
    `docker-provider-labview-version-not-implemented` when it is explicitly
    selected; the legacy host-LabVIEW-year pin is bypassed by the selection and
    the chosen image fails closed through container-image acquisition if it
    cannot be launched.
  - Default (unset) resolution preserves current behavior and existing locator
    tests continue to pass.
- Agent Work Scope:
  - Wire the resolved version into `locateComparisonRuntime` image resolution for
    both providers; add the fail-closed unavailable-selection blocked reason and
    its doctor guidance. Keep resolution injected and unit-tested.
- Implementation References:
  - `src/reporting/comparisonRuntimeLocator.ts`
  - `src/reporting/comparisonRuntimeDoctor.ts`
- Verification References:
  - `tests/unit/comparisonRuntimeLocator.test.ts`
  - `tests/unit/comparisonRuntimeDoctor.test.ts`
  - `tests/unit/requirementsDocs.test.ts`
- Change Guidance:
  - Preserve the fail-closed runtime contract (VHS-SYS-REQ-007): a
    requested-but-missing runtime is always a classified block, never a silent
    substitution that would make report evidence ambiguous.

---

Generated from [docs/architecture/adr/ADR-0003-dynamic-labview-container-image-selection.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/architecture/adr/ADR-0003-dynamic-labview-container-image-selection.md) on `develop`. Edit the source in the repository, not this page.

