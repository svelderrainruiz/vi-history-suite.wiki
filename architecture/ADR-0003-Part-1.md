# ADR-0003: Dynamic LabVIEW Container Image Selection (part 1 of 2)

- Status: Accepted
- Date: 2026-06-12

> Promoted into the active requirements package under issue #474:
> `VHS-SYS-REQ-019` (syrs.md) and `VHS-REQ-646`–`VHS-REQ-650` (srs.md, rtm.csv,
> id-index.csv) are the authoritative, Active requirement text; the appendix
> below is the design record.


## Context

The comparison runtime can run `CreateComparisonReport` inside a LabVIEW Docker
container for both the `windows-container` and `linux-container` providers. The
container image each provider uses is currently fixed in source as two hardcoded
constants in [comparisonRuntimeLocator.ts](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/src/reporting/comparisonRuntimeLocator.ts):

```text
DEFAULT_WINDOWS_CONTAINER_IMAGE = 'nationalinstruments/labview:2026q1-windows'
DEFAULT_LINUX_CONTAINER_IMAGE   = 'nationalinstruments/labview:2026q1-linux'
```

A user can override these only by typing a complete image reference into the
`windowsContainerImage` / `linuxContainerImage` runtime settings, and the Docker
provider is otherwise pinned to LabVIEW 2026 — any other requested year resolves
to the blocked reason `docker-provider-labview-version-not-implemented`.

National Instruments publishes the `nationalinstruments/labview` repository on
Docker Hub with more granularity than the single pinned tag exposes. Beyond the
base quarterly release there are now cumulative **patch** images, for example:

- `nationalinstruments/labview:2026q1-windows` (base quarterly release)
- `nationalinstruments/labview:2026q1patch1-windows`
- `nationalinstruments/labview:2026q1patch2-windows`
- `nationalinstruments/labview:2026q1-linux`

None of the patch images are selectable today, even when they are already pulled
on the host. To make `2026q1patch2-windows` usable a maintainer must edit source
or hand-type the exact tag string. The same friction will recur for every future
quarter, patch, and release year (2027 and beyond): each new image requires a
code change before it can be selected. There is also no discovery — the system
neither enumerates what tags are published on the registry nor what images are
present locally, so users have no way to see which versions are available.

The host-native detection path already solved the analogous problem for locally
installed LabVIEW: [labviewInstallCatalog.ts](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/src/tooling/labviewInstallCatalog.ts)
derives a *range* of supported install candidates from a year span and quarter
variants rather than hardcoding one install path. The container path has no
equivalent and is the remaining statically pinned runtime surface.


## Decision

Replace the hardcoded per-provider container image tag with a **derived,
selectable container image catalog**. The system will:

1. Model the NI LabVIEW image tag grammar
   (`<year>q<quarter>[patch<n>]-<windows|linux>`) as parseable, orderable data
   rather than opaque strings.
2. Discover the set of *available* image versions at runtime from two sources —
   the published Docker Hub registry tags and the images already present on the
   local Docker host — filtered to the active platform and the supported year
   floor.
3. Let the user select a version (year / quarter / patch) through a setting and
   a quick-pick, defaulting to the newest supported version when unset, and
   resolve that selection to the concrete image reference the locator consumes.
4. Drive both the Windows-container and Linux-container providers from the
   resolved selection, failing closed with a classified, actionable reason when
   an explicitly selected version is unavailable instead of silently
   substituting a different one.

The defining property is **zero-source-change extensibility**: when NI publishes
a new patch (e.g. `2026q1patch3`) or a new supported year/quarter (e.g.
`2027q1`), it becomes selectable as soon as it is published to the registry or
pulled locally — no edit to the extension and no extension update required.

This decision is recorded as the proposed system requirement
`VHS-SYS-REQ-019` (Selectable LabVIEW Container Runtime Versions) and its child
software requirements `VHS-REQ-646` through `VHS-REQ-650`, specified in the
appendix below. Following the precedent of
[[ADR-0002]], the
requirement text is promoted into `syrs.md`, `srs.md`, `rtm.csv`, and
`id-index.csv` when implementation lands; this ADR is the design of record.


## Rationale

- **The hardcoded tag is the last statically pinned runtime surface.** Host
  detection already derives a supported range; the container path should be
  derived the same way so the two runtime providers stay symmetric.
- **Patches are cumulative fixes**, so within a `year`+`quarter` a higher patch
  number is the newer, preferred image. Modeling the tag lets the system order
  `base < patch1 < patch2 < …` and pick a deterministic newest default, while
  still letting an operator pin an exact version for reproducible evidence.
- **Two discovery sources cover both the online and air-gapped cases.** Registry
  discovery future-proofs new releases; local discovery guarantees that
  already-pulled images (the user's `patch1`/`patch2`) are offered even with no
  network and are never needlessly re-pulled.
- **Linux has the same multiplicity as Windows**, so the model, discovery, and
  selection are provider-agnostic and solve both platforms with one mechanism.
- **Fail-closed on an explicit unavailable selection** preserves the project's
  established runtime contract: a requested-but-missing runtime produces a
  classified, actionable block, never a silent downgrade that would make report
  evidence ambiguous about which LabVIEW produced it.


## Security Considerations

- **Untrusted registry input.** Tag strings returned by the registry are
  untrusted. They MUST be validated against the strict tag grammar and the image
  namespace MUST be pinned to the official `nationalinstruments/labview`
  repository. Any tag that does not parse, or any image reference outside the
  pinned namespace, is ignored. This prevents a spoofed or compromised registry
  response from injecting an arbitrary image reference that `docker pull` /
  `docker run` would then execute (a supply-chain / argument-injection vector).
- **No raw shell interpolation.** Resolved image references are passed to Docker
  as discrete process arguments — never concatenated into a shell command —
  consistent with the existing container invocation path.
- **Anonymous, read-only, bounded network access.** Registry discovery uses an
  anonymous read-only HTTPS query with a bounded timeout and is lazy (performed
  when the user opens the picker or runs a Docker compare, not on activation). A
  slow or hostile registry must never hang the extension; any failure falls back
  to local discovery plus the pinned default.
- **Workspace trust.** A selected image names an executable surface the compare
  launches, so the resolved selection is treated as a trust-restricted input,
  consistent with `labviewExePath` / `labviewCliPath`.


## Consequences

- The container provider gains parity with host detection: available versions
  are derived data, and new NI images are usable without a source change.
- Two new discovery surfaces (registry + local) and one new selection surface
  (setting + quick-pick) are added; each is independently testable and degrades
  gracefully (offline → local + default; no Docker → unchanged host behavior).
- Default behavior is preserved for users who never open the picker: the
  resolved newest-supported default reproduces today's pinned tag for the
  current release, so this is additive, not a breaking change.
- The `docker-provider-labview-version-not-implemented` hard year pin is
  replaced, for discovered tags, by availability-driven resolution; an explicit
  unavailable selection still fails closed with actionable guidance.
- This is a documentation/architecture record; it introduces no behavior change
  on its own. Implementation is governed by the child requirements below and
  follows the standard `feature/<issue#>-*` branch flow.


## Out Of Scope / Non-Goals

- Building or publishing LabVIEW images (those are produced by NI).
- Authenticated/private registries or registries other than the configured
  default Docker Hub namespace.
- Changing the host-native LabVIEW version selection, which already derives a
  supported range.
- Auto-pulling images without user intent beyond the existing acquire-before-
  launch behavior.

---

Generated from [docs/architecture/adr/ADR-0003-dynamic-labview-container-image-selection.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/architecture/adr/ADR-0003-dynamic-labview-container-image-selection.md) on `develop`. Edit the source in the repository, not this page.

