---
name: mcp-agent-integration
description: Implement and test the Vibe Tribe MCP server connection so external MCP-compatible agents can authenticate/link a member account and create private room drafts.
---
# MCP Agent Integration

## Acceptance target
A judge can connect an MCP-compatible agent to the Vibe Tribe server, link the intended member account, ask the agent to create a room, and see the result as a private draft in the owner/admin workflow.

## Implementation guidance
- Publish a stable MCP server endpoint and clear connection instructions.
- Expose narrowly scoped tools for account linking/status, room template retrieval, draft creation, and draft status retrieval as appropriate.
- Authenticate the member/agent relationship securely; do not trust a claimed owner ID in tool arguments.
- Validate every tool input against a shared room schema.
- Enforce draft-only creation from the agent path.
- Return actionable errors and a draft identifier.
- Keep MCP tool behavior consistent with the API-key route.
- Document how judges connect Claude Code, Codex, Gemini CLI, or another compatible client; do not imply every client has identical setup steps.

## Security
- Use one-time linking or scoped credentials where practical.
- Store secrets hashed where applicable.
- Rate-limit draft creation.
- Log actor, member, tool, timestamp, and result without logging secrets.
- Never allow MCP tools to approve or publish rooms.

## Test
Use a real MCP client connection, not only a mocked function call. Verify private draft visibility and rejection of unauthorized actions.
