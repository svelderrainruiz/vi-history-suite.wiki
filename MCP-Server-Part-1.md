# Copilot agent-mode MCP server (part 1 of 3)

VI History Suite ships a [Model Context Protocol](https://modelcontextprotocol.io)
(MCP) server that exposes LabVIEW VI comparison, history, and repository analysis
to AI agents. When the extension activates it registers the server with VS Code,
so Copilot **agent mode** discovers the tools automatically — there is nothing to
configure.


## How it runs

- **Registration** — during activation the extension registers an MCP server
  definition provider (id `viHistorySuiteSemantic`) through
  `vscode.lm.registerMcpServerDefinitionProvider`. This requires VS Code `1.101`
  or later; on older hosts registration is skipped.
- **Transport** — VS Code launches the bundled stdio entrypoint
  (`out/cli/runViSemanticMcpServer.js`) with the editor's own Node runtime and
  exchanges newline-delimited JSON-RPC 2.0 messages with it.
- **Pinned build (optional)** — when `viHistorySuite.devTools.version` pins a
  dev-tools release and that version has been installed and integrity-verified
  (see Pinning a dev-tools version ([[Devtools-Release]])),
  the server launches from the pinned build instead; otherwise it falls back to
  the bundled entrypoint above.
- **Discovery** — in an agent-mode chat the tools become available automatically;
  refer to them by name or in plain language (for example, "index the VIs in this
  repository").

---

Generated from [docs/mcp-server.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/mcp-server.md) on `develop`. Edit the source in the repository, not this page.

