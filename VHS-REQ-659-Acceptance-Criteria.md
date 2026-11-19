# VHS-REQ-659 Acceptance Criteria

<!-- page-kind: note -->

- `buildLabviewCliPrintToSingleFileHtmlPlan` produces a `LabVIEWCLI`
  `-OperationName PrintToSingleFileHtml` command that passes the input VI via
  `-VI`, the output document via `-OutputPath`, and the vendored operation
  root via `-AdditionalOperationDirectory`, defaulting to `-LogToConsole
  TRUE`, `-c`, and `-o`; it emits `-LabVIEWPath`, `-PortNumber`, and
  `-Headless` only when those inputs are provided, and never emits the two-VI
  `CreateComparisonReport` flags (`-VI1`/`-VI2`/`-ReportPath`).
- `rewriteViPreviewArgsForLinuxContainerWorkspace` maps `-VI` and
  `-OutputPath` to workspace-relative container paths, repoints
  `-AdditionalOperationDirectory` at the mounted operation root, replaces the
  host `-LabVIEWPath` with the in-container executable exactly once, and keeps
  `-Headless` present exactly once.
- `buildLinuxContainerViPreviewCommandPlan` assembles a shell-less
  `docker run --rm` plan that bind-mounts the host workspace directory at the
  container workspace root and the vendored operation directory read-only at
  the operation root, and delivers the LabVIEWCLI invocation as a single
  `bash -lc` script.
- `buildWindowsContainerViPreviewCommandPlan` assembles the Windows-container
  plan: the host PowerShell (`resolveWindowsPowerShellHostExecutable`) runs
  `docker run ... powershell -EncodedCommand <inner>`, bind-mounting the host
  workspace and the vendored operation directory at the Windows container
  roots. The inner PowerShell hardens the `LabVIEWCLI.ini` connect timeouts,
  optionally pre-launches LabVIEW, and runs the CLI exactly once (single-cycle
  timed loop, no cold-launch `-350000`/`-350051` retry), mirroring the
  Windows-container comparison recipe. `mapComparisonRuntimeSelectionToViPreview`
  resolves the
  Windows runtime (image, in-container LabVIEW path, and host PowerShell from
  the injected process platform), and `executeViPreview` blocks with
  `windows-powershell-host-unavailable` when no host PowerShell resolves.
- The container script enables VI Server in the per-version LabVIEW config
  with a widened connect window and runs the CLI exactly once (single-cycle
  timed loop, no in-script `-350000` retry), with fail-soft config mutation,
  matching the comparison runtime recipe ([[VHS-REQ-148]] / [[VHS-REQ-156]] / [[VHS-REQ-657]]).
- `executeViPreview` selects the host-native or Linux-container plan from the
  resolved runtime selection (blocking with `labview-cli-selection-incomplete`
  or `container-image-unavailable` when the selection is incomplete), runs it
  through an injected command runner, and classifies the result as `rendered`
  (zero exit with the output document present), `failed` (a nonzero exit is
  `labview-cli-connection-failed` for the cold-launch `-350000` signature,
  `labview-preview-operation-load-failed` for the operation-class load
  error 1125 — the selected LabVIEW is likely too old — otherwise
  `command-exited-nonzero`; a zero exit that leaves no document is
  `preview-output-not-produced`), or `blocked`.
- VI Preview is opt-in and Docker-only: the `viHistorySuite.preview.enabled`
  setting defaults to `false`, so a freshly installed extension renders nothing
  until the user turns it on. The Runtime & Report Settings panel offers the
  toggle only when Docker is the effective runtime (`applyViPreviewEnabledSelection`
  writes the flag; `isViPreviewEnabled` reads it). When off, the custom editor
  shows an enable prompt (no render), the history-panel per-revision **Preview**
  button is hidden, and the `previewRevision` command reports that the feature
  is off. Enabling it (via the panel or a settings edit) immediately starts
  background caching through the warm Docker session; disabling it, or switching
  off the Docker runtime, cancels in-progress caching (`reconcilePreviewWarming`
  in `extension.ts` over the warmer's `startWarming`/`cancelWarming`).
- Opening a `.vi`, `.vit`, `.vim`, or `.ctl` file activates the
  `viHistorySuite.viPreview` read-only custom editor (registered at `default`
  priority). When VI Preview is enabled and the resolved runtime is a container
  (Docker) provider it renders the file through
  `mapComparisonRuntimeSelectionToViPreview` and displays the produced
  document; when the resolved runtime is host-native it shows a "requires
  Docker" prompt and does not render (Docker-only feature). In an untrusted
  workspace the editor shows a disabled-preview message and never launches an
  external process. For a non-`file` document URI (for example the base side of
  a Source Control diff, served under the `git` scheme) the editor materializes
  the base revision's VI together with its project dependency tree —
  `resolveViPreviewRenderSource` runs `materializeRevisionViTree` at the ref
  resolved by `parseGitPreviewRef` — and renders that, so the committed revision
  renders with its subVIs resolved rather than the on-disk working-tree file;
  when the ref or repository cannot be resolved it falls back to materializing
  the single committed blob so behavior is never worse than reading the lone
  blob.
- `buildViPreviewWebviewHtml` injects a strict Content-Security-Policy
  (`script-src 'none'`, `img-src data:`, inline styles only) into the rendered
  LabVIEW document, and renders themed loading and error states carrying the
  same policy with all interpolated text escaped.
- `renderViPreviewForFile` stages the opened VI together with its LabVIEW
  source dependencies (covering
  `.vi`/`.vit`/`.vim`/`.ctl`/`.lvlib`/`.lvclass`/`.lvproj`/`.llb`) so subVI and
  type-definition references resolve at load time. It prefers the enclosing
  LabVIEW project (`.lvproj`) tree (`planViPreviewStagingWithProjectRoot` /
  `selectViPreviewStagingRoot`, resolved from the on-disk VI by walking up to
  the nearest project directory) so dependencies in sibling directories
  resolve, stepping the staging root down to the VI's containing-directory tree
  and then to single-file staging when a tree exceeds the file-count or
  total-size guard.
- When a render cache is available, `renderViPreviewForFile` serves an
  unchanged VI (keyed by `computeViPreviewCacheKey` over the target VI plus a
  content digest of each staged file, so the key is portable across machines
  and VIs sharing a staged tree never collide) from the cache without staging
  or launching LabVIEW, and populates the cache after a fresh render; cache
  read and write failures are non-fatal.
- After VI Preview is enabled (or the first successful preview opens), a
  background warmer renders the
  remaining workspace VIs serially through a single warm session, populating
  the render cache. Progress is surfaced only as a monotonically increasing
  status-bar percentage (`formatWarmStatusLabel` over `warmViPreviewCache`); if
  every render fails the indicator becomes a warning (`VI previews could not be
  cached (0/N)`, warn-colored and lingering longer) instead of a misleading
  success check. Warming runs at most once per cycle; `cancelWarming` stops an
  in-progress cycle (on disable, a runtime switch off Docker, or disposal) and
  allows a later restart. The
  `viHistorySuite.preview.backgroundWarming` setting governs when it runs
  (`shouldWarmViPreviewProvider`): `docker-only` (default) warms only the
  container providers, so a host-native runtime does not warm and never
  occupies the user's host LabVIEW; `always` also warms the host-native
  runtime; `off` disables background warming entirely.
- The warm container session (`buildLinuxContainerSessionStartArgs` /
  `buildLinuxContainerSessionHardenScript` /
  `buildLinuxContainerExecViPreviewCommandPlan`, orchestrated by
  `startViPreviewSession`) keeps LabVIEW resident across renders: it starts one
  detached container with the workspace bind-mounted once, hardens VI Server on
  start, and renders each VI in a per-render subdirectory via `docker exec`, so
  only the first render pays the cold launch and later renders connect in
  seconds. The session container and scratch are removed on disposal.
- A single shared session manager (`createViPreviewSessionManager`) owns one
  warm session used by both the interactive editor and the background warmer:
  renders are serialized (one resident LabVIEW), interactive renders are
  prioritized over background warm renders (`selectNextRender`), and the warm
  session is reused for the lifetime of the manager and disposed only on
  explicit `dispose()` (no idle-teardown timer).
- The history panel exposes a per-revision **Preview** button (shown when the
  comparison/runtime surface is available) whose `previewRevision` message
  materializes that revision's VI together with its project source tree
  (`materializeRevisionViTree` lists the whole tree via `git ls-tree -r -l` and
  reuses `planViPreviewStagingWithProjectRoot`, so cross-directory dependencies
  in the enclosing project resolve, stepping down to the containing-directory
  tree and then single-file staging when the guard trips or the listing fails)
  into a scratch directory, then
  opens it in the `viHistorySuite.viPreview` editor via `vscode.openWith` so
  the revision preview reuses the same warm session and render cache. The VI
  blob is fatal if unreadable, missing sibling blobs are skipped, and the
  scratch directory is retired after a delay.
- The preview may be presented as an interactive block diagram: the extension
  recovers a position-aware frames model from the flat `PrintToSingleFileHtml`
  export and renders it the way the LabVIEW editor shows a diagram — the root
  diagram painted once with every Case / Event / Stacked-Sequence structure
  composited in place, each carrying a `◀ n/N ▶` case selector that pages its
  cases without the diagram jumping, and nested structures paging inside the
  owning case. `buildFramesModelFromFlatExport` extracts the Block Diagram
  section's inline images (`extractBlockDiagramFrames`), decodes each PNG's
  pixel size from its IHDR (`decodePngSize`), treats the first image as the
  root diagram, and groups the remaining images by identical pixel size into
  structures (a structure's cases share its fixed border size — the only
  structural signal the flat export exposes), laying each group out stacked
  below the diagram since the flat export carries no coordinates.
- `normalizeViPreviewFrames` normalizes the frames wire model (tolerant of the
  `Image`/`Base64 Image`, `Position` Width/Height-or-Right/Bottom,
  `Children`/`Child Indices`, and `Label` field variants), dropping
  out-of-range, self-referential, and duplicate child indices so a malformed
  export can never drive infinite paint recursion; `findFramesRoot` resolves
  the unreferenced frame as the root and `groupFramesIntoStructures` groups
  same-rectangle children into one structure. Child rectangles are
  parent-relative by contract, so the viewer places each child at its own
  `left`/`top` within the parent without subtracting the parent offset.
- `buildViPreviewFramesViewerHtml` builds the interactive viewer webview
  document under a strict nonce-based Content-Security-Policy (only the single
  nonce'd script runs, `img-src data:`, inline styles only, all remote origins
  forbidden); the frames model is embedded in a JSON island with `<` and the
  U+2028/U+2029 line terminators escaped so a hostile label or image cannot
  break out of the script tag. The viewer supports drag-to-pan, Ctrl/Cmd+scroll
  and double-click zoom, a Fit control, and arrow-key paging of the
  last-touched structure.
- `selectViPreviewDocument` chooses the presentation for a rendered document:
  `document` mode returns the strict script-free flat webview, while
  `interactive` mode builds the frames viewer from the flat export and falls
  back to `document` mode when no nonce is supplied or no block-diagram frames
  extract (for example a `.ctl` with no diagram), so an interactive request can
  never produce an empty pane; the returned mode reflects what was actually
  used. The custom editor requests `interactive` mode (enabling webview scripts
  with a per-load nonce) when the `viHistorySuite.preview.blockDiagramInteractive`
  setting is on, and `document` mode otherwise.
- VI previews are GENERATED on Docker and DISPLAYED from the render cache, so a
  live render is Docker-only while serving a cached document (which launches no
  external process) works on any runtime. On a host-native runtime the custom
  editor performs a cache-only peek (`renderViPreviewForFile` with `cacheOnly`,
  which returns `preview-cache-miss` rather than staging or launching LabVIEW):
  a hit is displayed, and a miss shows guidance to generate the cache on Docker
  and reopen on Host. The `viHistorySuite.preview.allowHostNativeRender` setting
  (default off) lets a Docker-less LabVIEW environment — for example the Vagrant
  LabVIEW VM — render previews live on host-native so it can both generate the
  cache and visualize previews for troubleshooting without Docker.
- The preview render cache is inspectable read-only without re-rendering:
  `classifyPreviewCacheDocument` flags a cached document as `empty`,
  `error-marker`, or `no-rendered-content` and reports its inline-image count
  and interactive-viewer presence; `listPreviewCacheEntries`,
  `summarizePreviewCache`, `getPreviewCacheEntry` (metadata plus a file-path
  pointer by default, raw HTML only on request, rejecting keys with path
  separators), and `searchPreviewCache` (by `error`/`interactive`/`image`/`empty`
  marker) operate over an injected filesystem boundary so an agent (over the MCP
  surface) or an operator can reason about a downloaded/local cache without
  launching LabVIEW.
