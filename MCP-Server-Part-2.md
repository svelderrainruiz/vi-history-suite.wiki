# Copilot agent-mode MCP server (part 2 of 3)

## Tools

The server exposes 19 tools plus 7 guided prompts and 12 schema resources. Sixteen
tools operate without running a comparison (Git, supplied data, a local
preview-cache directory, or read-only runtime/environment probes); three invoke a
real LabVIEW comparison and therefore need a comparison runtime (host LabVIEW or a
Docker LabVIEW image) and may take minutes.

| Tool | What it does | Runtime | Required input |
| --- | --- | --- | --- |
| `summarize_vi_comparison` | Concise "what changed" narrative for a comparison report. | None | `reportHtml` |
| `get_vi_semantic_comparison` | Full `vi-history-suite/vi-semantic-comparison@v1` model (changed surfaces, attributes, detail sections, totals, narrative). | None | `reportHtml` |
| `get_vi_preview_comparison_correlation` | `vi-history-suite/vi-preview-comparison-correlation@v1` model correlating a comparison report with its base/head previews (per-surface change kinds, coordinate-bearing per-object changes in diagram space, preview availability, narrative). Caller may supply optional `previews`. | None | `reportHtml` |
| `get_vi_preview_region_correlation` | `vi-history-suite/vi-preview-region-correlation@v2` model placing each changed object as a pixel region on the base/head preview rasters from the comparison report (diagram-space-only without an injected locator; never a fabricated overlay). | None | `reportHtml` |
| `compare_vi_revisions` | Runs a LabVIEW comparison between two Git revisions and returns the comparison model. | Comparison runtime | `repositoryRoot`, `relativePath`, `baseHash`, `selectedHash` |
| `summarize_vi_history` | Walks a VI's recent revisions, compares adjacent pairs, and returns a `vi-history-suite/vi-semantic-history@v1` evolution timeline. | Comparison runtime | `repositoryRoot`, `relativePath` |
| `index_repository_vis` | Surveys tracked VIs and returns a `vi-history-suite/vi-repository-index@v1` index (revision count and latest change, activity-ranked). | None (pure Git) | `repositoryRoot` |
| `build_vi_pr_review` | Reviews a pull request: compares every VI changed between two revisions and returns a `vi-history-suite/vi-semantic-pr-review@v1` review (per-VI summary plus an aggregate narrative). The Markdown form is a sticky PR-comment body. | Comparison runtime | `repositoryRoot`, `baseHash`, `selectedHash` |
| `get_vi_semantic_schema` | Returns the published JSON Schema(s) for the semantic models — the open VI-diff standard. | None | none (`schema` optional) |
| `validate_vi_semantic_document` | Validates a self-describing document against its published schema; returns `{ valid, errors }`. | None | `document` |
| `list_preview_cache` | Lists the entries in a VI-preview render cache directory (per-entry cache key, size, inline image count, interactive-viewer flag, and health flags). | None (read-only fs) | `cacheDirectory` |
| `summarize_preview_cache` | Summarizes a preview cache directory: entry/byte counts, healthy vs flagged, interactive count, and the flagged entries. | None (read-only fs) | `cacheDirectory` |
| `diagnose_preview_cache` | Returns a `vi-history-suite/preview-cache-diagnostics@v1` snapshot (counts, byte totals, health rollup) so an agent can answer "is the preview cache healthy?" in one call. | None (read-only fs) | `cacheDirectory` |
| `search_preview_cache` | Finds cache entries by content marker (`error`, `interactive`, `image`, `empty`, or `fallback`); returns metadata only. | None (read-only fs) | `cacheDirectory`, `marker` |
| `get_preview_cache_entry` | Fetches one cache entry by key; returns metadata plus a file-path pointer by default, or the raw HTML when `includeHtml` is true. | None (read-only fs) | `cacheDirectory`, `key` |
| `get_runtime_health` | Resolves the comparison runtime **without running a comparison** and returns a `vi-history-suite/runtime-health@v1` snapshot (selected provider/engine/container image, or the `blockedReason` when none is available) so an agent can answer "can I compare here, and if not why?" before spending minutes on a real run. | Runtime resolution (never renders) | none (`platform`, `settings` optional) |
| `get_preview_diagnostics` | Returns a `vi-history-suite/preview-diagnostics@v1` environment snapshot (resolved preview runtime, Docker availability + OS type + LabVIEW images, optional cache statistics) so an agent can answer "is preview generation possible here, and is the cache populated?" in one call. | Runtime + Docker probe (never renders) | none (`cacheDirectory`, `processPlatform`, `settings` optional) |
| `list_changed_vis` | Lists the VI source files (`.vi`/`.vit`/`.vim`/`.ctl`) changed between two Git revisions — a cheap `vi-history-suite/changed-vis@v1` listing (no comparison runtime) so an agent can scope a review before running the minutes-long `build_vi_pr_review`. | None (pure Git) | `repositoryRoot`, `baseHash`, `selectedHash` |
| `get_vi_generated_code` | Retrieves the stored lvkit-generated Python for one VI revision — a `vi-history-suite/lvkit-vi-scan@v1` envelope (the LabVIEW-free Python projection + module inventory), addressed by repo-relative path + content signature; returns the stored scan on a cache hit or a not-found result. Never runs lvkit. | None (read-only fs) | `viPath`, `contentSignature` |

### Tool annotations

Every tool advertises MCP [`ToolAnnotations`](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#tool)
behavioral hints so an agent host can reason about a call before making it. All
vi-history-suite tools are non-mutating, so each carries `readOnlyHint: true`
and `destructiveHint: false`. `openWorldHint` is `true` only for the tools that
reach an external system (Git, a LabVIEW comparison runtime, or the preview-cache
filesystem) — the same set that requires the async server entrypoint — and
`false` for the pure, in-process tools (`summarize_vi_comparison`,
`get_vi_semantic_comparison`, `get_vi_preview_comparison_correlation`,
`get_vi_preview_region_correlation`, `get_vi_semantic_schema`,
`validate_vi_semantic_document`). Hints are advisory, not a security boundary;
they let hosts auto-approve read-only calls and warn before open-world effects.

### Error handling

The server distinguishes two failure classes so an agent can react correctly:

- **Argument-shape problems** (a missing or wrong-typed field, a bad enum value)
  return a JSON-RPC `-32602` (Invalid params) error whose `data.issues` lists the
  offending fields as `{ field, expected, received }`, e.g.
  `{ "field": "relativePath", "expected": "a non-empty string", "received": "undefined" }`.
  A host can correct the call programmatically instead of parsing a message.
- **Tool-execution failures** (a comparison that failed, an absent cache entry, a
  tool invoked without its injected dependency) stay in the result envelope as
  `{ content: [...], isError: true }` per the MCP spec, so the message reaches the
  model.

### Prompts

The server advertises the `prompts` capability and exposes guided, host-surfaced
workflows (VS Code shows them alongside slash commands). Each prompt orchestrates
multiple tools — a prompt is never a 1:1 wrapper over a single tool.

| Prompt | What it drives | Arguments |
| --- | --- | --- |
| `review_pull_request` | Scope with `list_changed_vis`, then `build_vi_pr_review` (Markdown), with a `get_runtime_health` fallback. | `repositoryRoot`, `baseHash`, `selectedHash`, `maxVis?` |
| `explain_vi_history` | Narrate `summarize_vi_history`, with a `get_runtime_health` fallback. | `repositoryRoot`, `relativePath`, `maxRevisions?` |
| `check_compare_readiness` | Combine `get_runtime_health` + `get_preview_diagnostics` into a readiness verdict. | `platform?` |
| `survey_repository_vis` | Map tracked VIs by activity, then narrate the most-active (or chosen) VI's history (chains `index_repository_vis` + `summarize_vi_history`). | `repositoryRoot`, `maxVis?`, `relativePath?` |
| `inspect_vi_change` | Deep-dive one VI's change between two revisions: gate on runtime health, then run and narrate the full semantic comparison (chains `get_runtime_health` + `compare_vi_revisions`). | `repositoryRoot`, `relativePath`, `baseHash`, `selectedHash` |
| `audit_preview_cache` | Health-check a VI-preview render cache directory and surface flagged entries (chains `diagnose_preview_cache` + `search_preview_cache`, correlated with `get_preview_diagnostics`). | `cacheDirectory`, `platform?` |
| `diagnose_runtime_cache` | Diagnose whether the active preview runtime is populating a healthy render cache — distinguishing a cold cache from a broken runtime or an error-poisoned cache (chains `get_preview_diagnostics` + `get_runtime_health` + `diagnose_preview_cache` + `search_preview_cache`). | `cacheDirectory`, `platform?` |

`prompts/get` validates required arguments through the same `-32602` contract as
tools (a missing required argument returns `data.issues` naming the field).

### Resources

The server advertises the `resources` capability and exposes the published
semantic JSON Schemas — the open, versioned VI-diff standard — as addressable,
read-only context under the `vi-history-suite://schema/` URI scheme. The `@vN`
version stays in the URI, so a future schema `v2` is a new, distinct resource
rather than a silently-repointed "latest".

| Resource URI | Contents | mimeType |
| --- | --- | --- |
| `vi-history-suite://schema/vi-semantic-comparison@v1` | Comparison model schema | `application/schema+json` |
| `vi-history-suite://schema/vi-semantic-history@v1` | History model schema | `application/schema+json` |
| `vi-history-suite://schema/vi-repository-index@v1` | Repository-index schema | `application/schema+json` |
| `vi-history-suite://schema/vi-preview-comparison-correlation@v1` | Preview⇄comparison correlation schema | `application/schema+json` |
| `vi-history-suite://schema/vi-preview-comparison-correlations@v1` | Preview⇄comparison correlations bundle schema | `application/schema+json` |
| `vi-history-suite://schema/vi-preview-region-correlation@v2` | Preview pixel-region correlation schema | `application/schema+json` |
| `vi-history-suite://schema/vi-preview-region-correlations@v2` | Preview pixel-region correlations bundle schema | `application/schema+json` |
| `vi-history-suite://schema/vi-latent-corpus-sample@v1` | Latent-structure research corpus sample schema | `application/schema+json` |
| `vi-history-suite://schema/vi-latent-corpus-samples@v1` | Latent-structure research corpus samples bundle schema | `application/schema+json` |
| `vi-history-suite://schema/vi-preview-region-correlation@v1` | Preview pixel-region correlation schema (v1, legacy) | `application/schema+json` |
| `vi-history-suite://schema/vi-preview-region-correlations@v1` | Preview pixel-region correlations bundle schema (v1, legacy) | `application/schema+json` |
| `vi-history-suite://schema/index` | All published schemas | `application/json` |

`resources/read` of an unknown URI returns a `-32602` naming the `uri` field.

The server also advertises one **resource template** (via `resources/templates/list`)
for fs-backed preview-cache entries:

| URI template | Contents | mimeType |
| --- | --- | --- |
| `vi-history-suite://preview-cache/{cacheKey}{?cacheDirectory}` | A single rendered VI-preview document (HTML) | `text/html` |

A concrete URI names the cache key in the path and the cache directory in a
`cacheDirectory` query parameter, e.g.
`vi-history-suite://preview-cache/<sha256>?cacheDirectory=%2Fpath%2Fto%2Fcache`.
Reading one requires the async server entrypoint (it reads the cache filesystem
through the injected inspector). A malformed URI returns `-32602`; a missing
entry returns `-32602` (`preview-cache resource not found`).

### Argument completions

The server advertises the `completions` capability and answers
`completion/complete` for the arguments that have a known value set, filtered by
the partial value the host has typed:

| Ref | Argument | Completions |
| --- | --- | --- |
| `ref/prompt` `check_compare_readiness` | `platform` | `win32`, `linux`, `darwin` |
| `ref/resource` (schema template) | `uri` | the published schema ids (`vi-semantic-comparison@v1`, …) |

Any other ref or free-form argument completes to an empty list (never an error),
so a host can safely request completions for any argument.

### Output format

`summarize_vi_comparison`, `get_vi_semantic_comparison`, `compare_vi_revisions`,
`summarize_vi_history`, and `build_vi_pr_review` accept an optional `format` of
`json` (default) or `markdown`. The Markdown form produces review-ready blocks
suitable for PR comments and CI summaries.

### Runtime and revision inputs

- `compare_vi_revisions`, `summarize_vi_history`, and `build_vi_pr_review` accept
  an optional `runtime` object (`provider` `host` or `docker`, `labviewVersion`,
  `bitness`, `containerImageVersion`, `cliConnectTimeoutSeconds`) to steer
  provider selection.
- `summarize_vi_history` walks `maxRevisions` recent revisions (default 3,
  bounded to 20; N revisions yields N-1 comparisons).
- `index_repository_vis` details up to `maxVis` VIs (default 100, bounded to 500).
- `build_vi_pr_review` compares up to `maxVis` changed VIs (default 50, bounded
  to 200), path-sorted.

---

Generated from [docs/mcp-server.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/mcp-server.md) on `develop`. Edit the source in the repository, not this page.

