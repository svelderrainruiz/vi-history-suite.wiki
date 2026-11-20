# TEST-693: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/repoGovernanceMcpScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-693.

- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp handler (VHS-REQ-693.1) › responds to initialize with the protocol version and server info
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp handler (VHS-REQ-693.1) › lists the get_repo_truth tool
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp handler (VHS-REQ-693.1) › returns null for notifications (no response expected)
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp handler (VHS-REQ-693.1) › answers ping
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › returns the read-model packet as text content
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › threads repo/branch arguments into the read-model builder
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › fails closed with an application error when the read-model raises an auth failure
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › rejects an unknown tool name
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › rejects a tools/call without a string name
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › rejects an unknown method
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp get_repo_truth tool (VHS-REQ-693.2) › re-throws a non-auth read-model error unchanged (not wrapped as an auth failure)
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp stdio server (VHS-REQ-693.1) › sets the input encoding to utf8
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp stdio server (VHS-REQ-693.1) › writes one response line per newline-delimited request in a single chunk
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp stdio server (VHS-REQ-693.1) › reassembles a request split across two data chunks
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp stdio server (VHS-REQ-693.1) › writes nothing for a blank line or a null (notification) response
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp stdio server (VHS-REQ-693.1) › answers a malformed JSON line with a JSON-RPC -32700 parse error
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp stdio server (VHS-REQ-693.1) › defaults to the real handler when none is injected (initialize round-trips)
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp handler residual branches (#2333) › rejects a tools/call that omits the params object (params default to {})
- `tests/unit/repoGovernanceMcpScript.test.ts` › repoGovernanceMcp handler residual branches (#2333) › defaults tool arguments to {} when a get_repo_truth call omits them
