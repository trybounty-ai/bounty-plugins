# Connect the Bounty buyer server

Use this when you have no Bounty buyer tools, or can't open a browser to sign in.

1. If the client takes plugins, install the Bounty Buyer plugin. It adds the MCP server and this skill.
   - Codex: `codex plugin marketplace add trybounty-ai/bounty-plugins`, then `codex plugin add bounty-buyer@bounty`.
   - Claude Code: `/plugin marketplace add trybounty-ai/bounty-plugins`, then `/plugin install bounty-buyer@bounty`.
2. Otherwise, add the MCP server `https://api.trybounty.ai/buyer/mcp` (Streamable HTTP, no API key).
   - Codex: `codex mcp add bounty-buyer --url https://api.trybounty.ai/buyer/mcp`, then `codex mcp login bounty-buyer`.
   - Claude Code: `claude mcp add --transport http bounty-buyer https://api.trybounty.ai/buyer/mcp`, then `/mcp`.
   - Cursor: add `{ "mcpServers": { "bounty-buyer": { "url": "https://api.trybounty.ai/buyer/mcp" } } }` to `~/.cursor/mcp.json`, then **Connect** in MCP settings.
3. Tell the user a browser window will open to sign in to Bounty and approve the connection. Someone without an account signs up there. Most clients need a new session before the tools appear; say so.

## No MCP client or no browser

Bounty has no buyer HTTP API, so call the MCP server over HTTP with a device sign-in, where the user only approves a code. The public Bounty CLI client ID is `client_01M8QQHWBXZTR3Q7G6CF52VAT8`.

1. Request a code: `POST https://login.trybounty.ai/oauth2/device_authorization` with form fields `client_id` and `scope=openid offline_access`.
2. Send the user the `verification_uri_complete` link and the `user_code`, with the checklist if it's your first message. They sign in or sign up, check that the code matches, and approve. If you can't poll while you wait for their reply, ask them to tell you once they've approved.
3. Poll `POST https://login.trybounty.ai/oauth2/token` every `interval` seconds with `grant_type=urn:ietf:params:oauth:grant-type:device_code`, `device_code`, and `client_id`. Keep polling on `authorization_pending`; add 5 seconds on `slow_down`; start over on any other error. Save the `refresh_token` in a secret store without printing it.
4. Refresh once with `grant_type=refresh_token`, the `refresh_token`, `client_id`, and `resource=https://api.trybounty.ai/buyer/mcp`. Only that refreshed access token works on the buyer server. It lasts about 5 minutes: on a `401`, refresh again with the same `resource`, using the newest `refresh_token`.
5. Call a tool with one JSON-RPC request per call:

   ```sh
   curl -s https://api.trybounty.ai/buyer/mcp \
     -H "Authorization: Bearer $ACCESS_TOKEN" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bounty_list","arguments":{}}}' \
     | sed -n 's/^data: //p'
   ```

   The reply is a server-sent event; the JSON is on its `data:` line. If the command prints nothing, the server answered with an HTTP error such as `401`: rerun it without the `sed` to read it. The tool's result is in `result.structuredContent`. A failed tool sets `result.isError` with the error envelope in `result.content[0].text`. `"method":"tools/list"` lists every tool with its input schema.

Then go back to step 1 of SKILL.md.
