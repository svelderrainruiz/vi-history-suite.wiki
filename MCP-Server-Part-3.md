# Copilot agent-mode MCP server (part 3 of 3)

## Reviewing a pull request

`build_vi_pr_review` turns the "Binary file not shown" of a LabVIEW pull request
into a real "what changed" review. An AI reviewer (Copilot agent mode or any
MCP-capable agent) can drive it end to end:

1. Resolve the pull request's base (merge-base) and head commits.
2. Call `build_vi_pr_review` with `repositoryRoot`, `baseHash`, `selectedHash`,
   and `format: "markdown"` to get a sticky-ready review body. The body opens
   with a hidden marker (`<!-- vi-history-suite:vi-semantic-pr-review -->`).
3. Post the body as a pull-request comment. On later runs, update the comment
   that already carries the marker instead of adding a new one, so the review
   stays a single living summary.

The bundled CLI runs the whole recipe — including the sticky upsert — in one
command:

```bash
node out/cli/runViSemanticPrReview.js \
  --repository-root . --base <mergeBase> --head <headSha> \
  --runtime-provider docker \
  --post-comment --pr <number> --repo <owner/repo>
```

Posting needs a GitHub token in `GH_TOKEN` (or `GITHUB_TOKEN`) with permission to
comment on the pull request. Omit `--post-comment` to print the review or write
it to `--out <dir>` (as `vi-semantic-pr-review.md` and `.json`).

When preview correlation is enabled (see below) and at least one reviewed VI
carries a correlation, `--out <dir>` also writes a dedicated, first-class
`vi-preview-comparison-correlations.json` — a
`vi-history-suite/vi-preview-comparison-correlations@v1` bundle collecting just
the per-VI preview⇄comparison correlation models. A Copilot cloud agent can load
this artifact (or call the `get_vi_preview_comparison_correlation` tool) to
cross-reference *what changed* (the comparison) with *where/how it looks* (the
previews) without parsing the whole review. The bundle is omitted when no VI
carries a correlation (e.g. no preview provider was wired).

`--out <dir>` likewise writes a `vi-preview-region-correlations.json`
(`vi-history-suite/vi-preview-region-correlations@v2`) — the per-VI pixel-region
correlations derived from each VI's comparison report (diagram-space object
coordinates; no fabricated pixel origin) — when at least one changed VI carries a
coordinate-bearing object, and removes a stale one when this run has none.

When a changed VI cannot be compared, the review surfaces the reason (e.g.
`failed (command-exited-nonzero)`) in the summary table and a per-VI detail
block, so a reviewer sees an actionable signal in the comment itself. Add
`--fail-on-incomplete` to make the CLI exit non-zero when any VI was not
compared; the sticky comment and artifacts are still produced (the default
stays exit 0 so a partial review still posts).

Add `--announce-start` (with `--post-comment`) to upsert a "review in progress"
sticky comment before the comparison runs, so a reviewer sees the review was
triggered during the multi-minute container run; the final review replaces it in
place via the shared marker.

You can also split compute from posting so the sticky comment is posted from a
previously produced artifact without re-running the (expensive, container-backed)
comparison. Compute on the runner with `--out`, then post the `.json` from
anywhere with only a `GH_TOKEN`:

```bash
# 1. Compute (on the LabVIEW runner) — writes vi-semantic-pr-review.json
node out/cli/runViSemanticPrReview.js \
  --repository-root . --base <mergeBase> --head <headSha> \
  --runtime-provider docker --out review-out

# 2. Post (anywhere) — no LabVIEW/docker needed
node out/cli/runViSemanticPrReview.js \
  --from-file review-out/vi-semantic-pr-review.json \
  --post-comment --pr <number> --repo <owner/repo>
```

`--from-file` is mutually exclusive with `--repository-root`/`--base`/`--head`,
and a file that is missing, not JSON, or not a
`vi-history-suite/vi-semantic-pr-review@v1` review is rejected before any GitHub
write.


## The open VI-diff standard

The three models are published as versioned Draft-07 JSON Schemas so that other
tools can consume or validate the output independently of this extension:

| Schema id | Produced by |
| --- | --- |
| `vi-history-suite/vi-semantic-comparison@v1` | `get_vi_semantic_comparison`, `compare_vi_revisions` |
| `vi-history-suite/vi-semantic-history@v1` | `summarize_vi_history` |
| `vi-history-suite/vi-repository-index@v1` | `index_repository_vis` |

Fetch a schema with `get_vi_semantic_schema` and validate any self-describing
document (one carrying a `schema` field) with `validate_vi_semantic_document`.


## Implementation

The server is dependency-free (no MCP SDK) and its request handler is pure; only
the three comparison tools reach a LabVIEW runtime, through the same reporting
primitives the extension's Compare command uses.

- Request handler: `src/semantic/viSemanticComparisonMcp.ts`
- Comparison, history, index, and PR-review orchestrators: `src/semantic/compareViRevisions.ts`, `src/semantic/viSemanticHistory.ts`, `src/semantic/viRepositoryIndex.ts`, `src/semantic/viSemanticPrReview.ts`
- PR-review CLI and sticky-comment planner: `src/cli/runViSemanticPrReview.ts`, `src/semantic/stickyPrComment.ts`
- Published schemas and validator: `src/semantic/viSemanticSchemas.ts`
- Stdio entrypoint: `src/cli/runViSemanticMcpServer.ts`
- VS Code registration: `src/mcp/viSemanticMcpServerProvider.ts`

See also the architecture overview ([[Architecture-Packet]]).

---

Generated from [docs/mcp-server.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/mcp-server.md) on `develop`. Edit the source in the repository, not this page.

