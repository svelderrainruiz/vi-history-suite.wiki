# TEST-689: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/runViSemanticMcpServer.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-689.

- `tests/unit/runViSemanticMcpServer.test.ts` › runViSemanticMcpServer stdio framing (VHS-REQ-689) › dispatches newline-delimited lines to the handler and writes responses, skipping blanks (VHS-REQ-689.1)
- `tests/unit/runViSemanticMcpServer.test.ts` › runViSemanticMcpServer stdio framing (VHS-REQ-689) › answers malformed JSON with a JSON-RPC parse error and never calls the handler (VHS-REQ-689.2)
- `tests/unit/runViSemanticMcpServer.test.ts` › runViSemanticMcpServer stdio framing (VHS-REQ-689) › flushes a trailing unterminated line when the stream ends (VHS-REQ-689.3)
