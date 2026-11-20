# TEST-655: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/dockerImageDownloadSize.test.ts tests/unit/dockerImagePullProgress.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-655.

- `tests/unit/dockerImageDownloadSize.test.ts` › resolveDockerHubReference › maps a namespaced tag reference to the Hub registry repository
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveDockerHubReference › prefixes official single-name images with library/
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveDockerHubReference › defaults the reference to latest when no tag is present
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveDockerHubReference › honors a digest reference
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveDockerHubReference › returns undefined for an explicit non-Hub registry host
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveDockerHubReference › returns undefined for empty input
- `tests/unit/dockerImageDownloadSize.test.ts` › parseBearerChallenge › parses realm, service, and scope from a Bearer challenge
- `tests/unit/dockerImageDownloadSize.test.ts` › parseBearerChallenge › returns undefined for a non-Bearer or realm-less header
- `tests/unit/dockerImageDownloadSize.test.ts` › selectPlatformManifestDigest › selects the matching os/architecture digest (VHS-REQ-655.1)
- `tests/unit/dockerImageDownloadSize.test.ts` › selectPlatformManifestDigest › returns undefined when no platform matches or there is no manifest list
- `tests/unit/dockerImageDownloadSize.test.ts` › summarizeManifestLayers › sums layer sizes and maps short ids to sizes (VHS-REQ-655.1)
- `tests/unit/dockerImageDownloadSize.test.ts` › summarizeManifestLayers › skips layers with an invalid size and returns undefined when nothing sums
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize › runs the 401 -> token -> manifest-list -> platform-manifest flow and sums layers (VHS-REQ-655.1)
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize › keeps manifest resolution anonymous, bounded, and pinned to Docker Hub hosts (VHS-REQ-655.4)
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize › handles an anonymous (200) single manifest without a token round-trip (VHS-REQ-655.1)
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize › returns undefined for a non-Hub image without making any request (VHS-REQ-655.3)
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize › returns undefined (for layer-weighted fallback) when the challenge realm is not the Hub token host (VHS-REQ-655.3)
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize › returns undefined when a request rejects (network/timeout) (VHS-REQ-655.3)
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined on a 401 with no Bearer challenge header
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the challenge realm is not a parseable URL
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the token endpoint answers non-2xx
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the token response body has no token
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the authenticated manifest answers non-2xx
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the manifest body is not valid JSON
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the platform manifest (from an index) answers non-2xx
- `tests/unit/dockerImageDownloadSize.test.ts` › resolveImageDownloadSize auth/manifest error branches (VHS-REQ-655.3) › returns undefined when the platform manifest body is not valid JSON
- `tests/unit/dockerImageDownloadSize.test.ts` › createRegistryHttpRequest (VHS-REQ-655) › resolves the status, headers, and body on a normal end
- `tests/unit/dockerImageDownloadSize.test.ts` › createRegistryHttpRequest (VHS-REQ-655) › destroys the request when the body exceeds the size cap
- `tests/unit/dockerImageDownloadSize.test.ts` › createRegistryHttpRequest (VHS-REQ-655) › rejects on request timeout
- `tests/unit/dockerImageDownloadSize.test.ts` › createRegistryHttpRequest (VHS-REQ-655) › rejects when the request emits an error
- `tests/unit/dockerImageDownloadSize.test.ts` › createRegistryHttpRequest (VHS-REQ-655) › defaults a missing status code to 0
- `tests/unit/dockerImagePullProgress.test.ts` › resolveDockerEngineSocketPath › uses the named pipe on Windows and the unix socket on Linux (VHS-REQ-654.1)
- `tests/unit/dockerImagePullProgress.test.ts` › splitImageReference › splits namespace/repo:tag on the final colon
- `tests/unit/dockerImagePullProgress.test.ts` › splitImageReference › defaults to latest when no tag is present
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › parses a Downloading line into a layer-progress event (VHS-REQ-656.1)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › enumerates an id-bearing Downloading line with a zero or missing total as layer-seen
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › distinguishes Download complete, Pull complete, and Already exists (VHS-REQ-656.1)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › parses an Extracting line with byte detail into a layer-extract-progress event (VHS-REQ-656.1)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › parses an Extracting line without usable byte detail into a layer-extracting marker (VHS-REQ-656.1, VHS-REQ-656.4)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › enumerates id-bearing pre-download status lines as layer-seen
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › does not enumerate the opening "Pulling from" line (its id is the tag, not a layer)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › surfaces an in-band pull error (VHS-REQ-654.4)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › returns undefined for blank or malformed lines
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine › returns a status event for non-id status lines
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator › weights each enumerated layer equally, smoothed by the in-flight byte fraction (VHS-REQ-654.1)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator › does NOT read 100% when a tiny first layer completes ahead of larger layers (regression: frozen 100%) (VHS-REQ-654.2)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator › counts an Already exists layer as a completed slice with no downloaded bytes
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator › never decreases the reported percentage (VHS-REQ-654.2)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator › caps in-progress percent at 99 so a premature 100% is impossible (VHS-REQ-654.2)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator byte-% mode (VHS-REQ-655) › divides downloaded bytes by the stable known total, not the live layer total (VHS-REQ-655.2)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator byte-% mode (VHS-REQ-655) › does NOT spike to 100% when a tiny first layer completes (the stable total holds it down) (VHS-REQ-655.2)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator byte-% mode (VHS-REQ-655) › credits a cached (Already exists) layer via the registry size map so it reaches the total (VHS-REQ-655.2)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator pull-phase signaling (VHS-REQ-656) › reports preparing then downloading then extracting then complete (VHS-REQ-656.1)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator pull-phase signaling (VHS-REQ-656) › keeps advancing extract progress after the download finishes (no frozen 99%) (VHS-REQ-656.3)
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator pull-phase signaling (VHS-REQ-656) › advances extraction on Pull complete steps even without Extracting byte detail (VHS-REQ-656.4)
- `tests/unit/dockerImagePullProgress.test.ts` › formatBytes › formats byte magnitudes with one decimal above KB
- `tests/unit/dockerImagePullProgress.test.ts` › formatBytes › promotes to the next unit when rounding reaches a unit boundary
- `tests/unit/dockerImagePullProgress.test.ts` › formatPullProgressMessage › renders a layer-weighted percentage with layer count and downloaded bytes (VHS-REQ-654.1)
- `tests/unit/dockerImagePullProgress.test.ts` › formatPullProgressMessage › renders a true byte-% (downloaded / known total) when the stable total is known (VHS-REQ-655.2)
- `tests/unit/dockerImagePullProgress.test.ts` › formatPullProgressMessage › names the extracting phase with its own percent and layer count (VHS-REQ-656.2)
- `tests/unit/dockerImagePullProgress.test.ts` › formatPullProgressMessage › shows a finalizing message once every layer is pulled (VHS-REQ-656.2)
- `tests/unit/dockerImagePullProgress.test.ts` › formatPullProgressMessage › falls back to a plain message before any progress is known
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › requests the pinned api version /images/create path anonymously for the split LabVIEW reference (VHS-REQ-654.1, VHS-REQ-654.5)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › reports live layer-weighted snapshots and resolves succeeded (VHS-REQ-654.1, VHS-REQ-656.5)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › marks the stream failed on an in-band error line (VHS-REQ-654.4)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › marks the stream failed on a non-2xx daemon response (VHS-REQ-654.4)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › returns attempted=false (for CLI fallback) when the daemon socket is unreachable (VHS-REQ-654.4, VHS-REQ-656.5)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › reports a true byte-% when the registry total resolves (VHS-REQ-655.2, VHS-REQ-656.5)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull › signals the extraction phase after the download completes (VHS-REQ-656.2, VHS-REQ-656.3)
- `tests/unit/dockerImagePullProgress.test.ts` › parseDockerPullProgressLine fall-through (VHS-REQ-654.6) › returns undefined for a parsed object with no status, id, or error
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator additional event handling (VHS-REQ-656.4) › applies a byte-detail-free layer-extracting event and reports the extracting phase
- `tests/unit/dockerImagePullProgress.test.ts` › DockerPullProgressAggregator additional event handling (VHS-REQ-656.4) › ignores a status/error event applied directly (the switch default) without mutating state
- `tests/unit/dockerImagePullProgress.test.ts` › formatBytes guard (VHS-REQ-655) › renders 0 B for negative, NaN, or non-finite inputs
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull default boundaries (VHS-REQ-654.6, VHS-REQ-655) › degrades to layer-weighted progress when the injected size resolver rejects (and skips blank lines)
- `tests/unit/dockerImagePullProgress.test.ts` › streamDockerImagePull default boundaries (VHS-REQ-654.6, VHS-REQ-655) › drives the default daemon-socket request stream and default size resolver when neither is injected
