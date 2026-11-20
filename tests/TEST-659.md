# TEST-659: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/viPreviewEditor.test.ts tests/unit/viPreviewCache.test.ts tests/unit/viPreviewRuntimeAdapter.test.ts tests/unit/viPreviewWebview.test.ts tests/unit/viPreviewRenderSource.test.ts tests/unit/viPreviewFramesViewer.test.ts tests/unit/viPreviewSessionManager.test.ts tests/unit/viPreviewSessionRuntime.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-659.

- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › registers the read-only VI Preview custom editor provider
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › shows an untrusted-workspace message and never resolves or launches a runtime
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › shows the opt-in enable prompt and never renders when VI Preview is off (VHS-REQ-659.7)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › guides to Docker when host-native has no cached preview (VHS-REQ-659.7)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › displays a cached preview on host-native without launching LabVIEW (VHS-REQ-659.7)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › does not peek the cache for a materialized (non-file) source on host-native (VHS-REQ-659.7)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › renders live on host-native when allowHostNativeRender is on (Vagrant; VHS-REQ-659.7)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › renders through the shared warm session for a Docker runtime and starts warming (VHS-REQ-659.12)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › fires onPreviewScanReady with the runtime label and content signature after a live render (VHS-REQ-717, #2363)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › does not fire onPreviewScanReady on a host-native cached display (VHS-REQ-717)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › does not fire onPreviewScanReady on a cached live-render hit (VHS-REQ-717)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › enables webview scripts only when the interactive viewer is returned (VHS-REQ-659.19)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › keeps scripts disabled when interactive mode falls back to the document (VHS-REQ-659.19)
- `tests/unit/viPreviewEditor.test.ts` › VI Preview custom editor (VHS-REQ-659.8) › materializes a non-file (git) base URI and renders the committed bytes, not the working file (VHS-REQ-659.8)
- `tests/unit/viPreviewCache.test.ts` › computeViPreviewCacheKey › is a 64-char hex digest that is order-independent
- `tests/unit/viPreviewCache.test.ts` › computeViPreviewCacheKey › changes when a file content digest changes and normalizes separators
- `tests/unit/viPreviewCache.test.ts` › computeViPreviewCacheKey › is content-addressed: identical content yields the same key regardless of path timestamps (portable)
- `tests/unit/viPreviewCache.test.ts` › computeViPreviewCacheKey › distinguishes different target VIs that share the same staged file set (VHS-REQ-659.11, #646)
- `tests/unit/viPreviewCache.test.ts` › createFileViPreviewCache › returns undefined on a read miss and for malformed keys
- `tests/unit/viPreviewCache.test.ts` › createFileViPreviewCache › writes under <key>.html and reads it back
- `tests/unit/viPreviewCache.test.ts` › createFileViPreviewCache › evicts the oldest entries beyond maxEntries on write
- `tests/unit/viPreviewCache.test.ts` › createFileViPreviewCache › disables eviction when maxEntries is 0 (whole-workspace warm retains all)
- `tests/unit/viPreviewCache.test.ts` › createFileViPreviewCache › skips the write and never touches the filesystem for a malformed key
- `tests/unit/viPreviewRuntimeAdapter.test.ts` › mapComparisonRuntimeSelectionToViPreview › maps a host-native selection to a host-native preview runtime
- `tests/unit/viPreviewRuntimeAdapter.test.ts` › mapComparisonRuntimeSelectionToViPreview › maps a linux-container selection and resolves the image-derived LabVIEW path
- `tests/unit/viPreviewRuntimeAdapter.test.ts` › mapComparisonRuntimeSelectionToViPreview › maps a windows-container selection to a ready runtime with the host PowerShell (VHS-REQ-659.4)
- `tests/unit/viPreviewRuntimeAdapter.test.ts` › mapComparisonRuntimeSelectionToViPreview › leaves the windows PowerShell host unresolved when no platform is supplied (VHS-REQ-659.4)
- `tests/unit/viPreviewRuntimeAdapter.test.ts` › mapComparisonRuntimeSelectionToViPreview › blocks an unavailable runtime and preserves the blocked reason
- `tests/unit/viPreviewWebview.test.ts` › injectPreviewCsp › inserts the CSP meta into an uppercase LabVIEW <HEAD>
- `tests/unit/viPreviewWebview.test.ts` › injectPreviewCsp › prepends the CSP meta when no head element is present
- `tests/unit/viPreviewWebview.test.ts` › injectPreviewNotice › inserts a script-free banner immediately after an uppercase <BODY> (#2096)
- `tests/unit/viPreviewWebview.test.ts` › injectPreviewNotice › escapes notice text and prepends when no body element is present (#2096)
- `tests/unit/viPreviewWebview.test.ts` › buildViPreviewWebviewHtml › returns the CSP-hardened LabVIEW document for the rendered state (VHS-REQ-659.9)
- `tests/unit/viPreviewWebview.test.ts` › buildViPreviewWebviewHtml › injects a notice banner into the rendered document when provided (#2096)
- `tests/unit/viPreviewWebview.test.ts` › buildViPreviewWebviewHtml › omits the notice banner when none is provided (#2096)
- `tests/unit/viPreviewWebview.test.ts` › buildViPreviewWebviewHtml › renders a themed loading document with a CSP and optional detail (VHS-REQ-659.9)
- `tests/unit/viPreviewWebview.test.ts` › buildViPreviewWebviewHtml › escapes error messages in the error document (VHS-REQ-659.9)
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource (VHS-REQ-659.8) › renders a file URI in place without reading bytes or creating a temp copy
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource (VHS-REQ-659.8) › materializes a non-file (git) base URI to a temp copy that preserves the basename
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource (VHS-REQ-659.8) › cleanup removes the materialized temp directory for a non-file URI
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource (VHS-REQ-659.8) › cleanup never throws when temp removal fails (leftover reclaimed by the OS)
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource (VHS-REQ-659.8) › falls back to a default VI filename when a non-file URI has no basename
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource dependency-tree base render (VHS-REQ-659.8) › renders the materialized dependency tree and skips single-blob materialization
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource dependency-tree base render (VHS-REQ-659.8) › falls back to single-blob materialization when the tree cannot be resolved (undefined)
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource dependency-tree base render (VHS-REQ-659.8) › falls back to single-blob materialization when tree materialization throws
- `tests/unit/viPreviewRenderSource.test.ts` › resolveViPreviewRenderSource dependency-tree base render (VHS-REQ-659.8) › never invokes tree materialization for a file URI
- `tests/unit/viPreviewRenderSource.test.ts` › parseGitPreviewRef (VHS-REQ-659.8) › extracts an explicit commit ref from the git URI query
- `tests/unit/viPreviewRenderSource.test.ts` › parseGitPreviewRef (VHS-REQ-659.8) › normalizes the working-tree base refs (empty, "~", "HEAD", whitespace) to HEAD
- `tests/unit/viPreviewRenderSource.test.ts` › parseGitPreviewRef (VHS-REQ-659.8) › returns undefined for a non-git scheme
- `tests/unit/viPreviewRenderSource.test.ts` › parseGitPreviewRef (VHS-REQ-659.8) › returns undefined when the query is empty or unparseable
- `tests/unit/viPreviewRenderSource.test.ts` › parseGitPreviewRef (VHS-REQ-659.8) › returns undefined when the ref is missing or not a string
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › emits a nonce-scoped CSP that forbids remote origins and non-nonce scripts (VHS-REQ-659.18)
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › paints the diagram stage on a fixed white surface in all themes (VHS-REQ-659)
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › sizes the stage and Fit target to the content bounds so stacked case frames are not clipped (VHS-REQ-659)
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › counter-scales the case-stepper selectors against zoom so they stay clickable at fit-zoom (VHS-REQ-659)
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › embeds the frames JSON island with the resolved root and case labels (VHS-REQ-659.11)
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › escapes < in the JSON island so an image or label cannot close the script tag early (VHS-REQ-659.11)
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › renders an empty-state message container for a model with no frames
- `tests/unit/viPreviewFramesViewer.test.ts` › buildViPreviewFramesViewerHtml › places child structures parent-relative without subtracting the parent offset (VHS-REQ-659.11)
- `tests/unit/viPreviewSessionManager.test.ts` › selectNextRender › returns undefined for an empty queue
- `tests/unit/viPreviewSessionManager.test.ts` › selectNextRender › prioritizes the first interactive request over queued warm requests
- `tests/unit/viPreviewSessionManager.test.ts` › selectNextRender › falls back to FIFO among warm requests when none are interactive
- `tests/unit/viPreviewSessionManager.test.ts` › createViPreviewSessionManager (VHS-REQ-659.14) › serializes renders and prioritizes a queued interactive render over warm renders
- `tests/unit/viPreviewSessionManager.test.ts` › createViPreviewSessionManager (VHS-REQ-659.14) › reuses one session indefinitely (no idle teardown) and disposes only on dispose()
- `tests/unit/viPreviewSessionRuntime.test.ts` › toViPreviewSessionRuntime › maps linux-container with an image on any host
- `tests/unit/viPreviewSessionRuntime.test.ts` › toViPreviewSessionRuntime › returns undefined for linux-container without an image
- `tests/unit/viPreviewSessionRuntime.test.ts` › toViPreviewSessionRuntime › maps windows-container with an image only on a Windows host
- `tests/unit/viPreviewSessionRuntime.test.ts` › toViPreviewSessionRuntime › maps host-native only on a Windows host with a resolved LabVIEWCLI
- `tests/unit/viPreviewSessionRuntime.test.ts` › toViPreviewSessionRuntime › returns undefined for host-native without a LabVIEWCLI path
- `tests/unit/viPreviewSessionRuntime.test.ts` › viPreviewSessionKey › keys container sessions by provider and image
- `tests/unit/viPreviewSessionRuntime.test.ts` › viPreviewSessionKey › keys host-native sessions by the LabVIEWCLI path, resolved install, and port
- `tests/unit/viPreviewSessionRuntime.test.ts` › viPreviewSessionKey › changes the host key when the resolved install or port changes
- `tests/unit/viPreviewSessionRuntime.test.ts` › selectLaunchedLabviewPid › claims the single new instance when none was running at start
- `tests/unit/viPreviewSessionRuntime.test.ts` › selectLaunchedLabviewPid › owns nothing when a LabVIEW was already running at start (reused)
- `tests/unit/viPreviewSessionRuntime.test.ts` › selectLaunchedLabviewPid › owns nothing when the launch is ambiguous (zero or several new instances)
- `tests/unit/viPreviewSessionRuntime.test.ts` › viPreviewSessionRuntime edge branches (VHS-REQ-659) › returns undefined for an unrecognized provider (fail-safe default)
- `tests/unit/viPreviewSessionRuntime.test.ts` › viPreviewSessionRuntime edge branches (VHS-REQ-659) › keys a host-native session with empty segments when optional fields are absent
- `tests/unit/viPreviewSessionRuntime.test.ts` › viPreviewSessionRuntime edge branches (VHS-REQ-659) › keys a container session with an empty image segment when no image is set
