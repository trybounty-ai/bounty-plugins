# Connect the Bounty buyer server

Use this when you have no Bounty buyer tools.

1. If the client takes plugins, install the Bounty Buyer plugin. It adds the MCP server and this skill.
   - Codex: `codex plugin marketplace add trybounty-ai/bounty-plugins`, then `codex plugin add bounty-buyer@bounty`.
   - Claude Code: `/plugin marketplace add trybounty-ai/bounty-plugins`, then `/plugin install bounty-buyer@bounty`.
2. Otherwise, add the MCP server `https://api.trybounty.ai/buyer/mcp` (Streamable HTTP, no API key).
   - Codex: `codex mcp add bounty-buyer --url https://api.trybounty.ai/buyer/mcp`, then `codex mcp login bounty-buyer`.
   - Claude Code: `claude mcp add --transport http bounty-buyer https://api.trybounty.ai/buyer/mcp`, then `/mcp`.
   - Cursor: add `{ "mcpServers": { "bounty-buyer": { "url": "https://api.trybounty.ai/buyer/mcp" } } }` to `~/.cursor/mcp.json`, then **Connect** in MCP settings.
3. Tell the user a browser opens to sign in, and most clients need a new session before the tools appear.

## No MCP client or no browser

Bounty has no buyer HTTP API, so call the MCP server over HTTP with a device sign-in, where the user only approves a code. The public Bounty CLI client ID is `client_01M8QQHWBXZTR3Q7G6CF52VAT8`.

1. Request a code:

   ```sh
   umask 077 && mkdir -p ~/.config/bounty && cd ~/.config/bounty
   curl -s -o device.json -X POST https://login.trybounty.ai/oauth2/device_authorization \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8 \
     -d "scope=openid offline_access"
   jq 'del(.device_code)' device.json
   ```

2. Send the user the `verification_uri_complete` link and the `user_code`, with the checklist if it's your first message, and say the code lasts about 5 minutes. They sign in or sign up, check that the code matches, and approve. If you can't poll while you wait for their reply, ask them to tell you once they've approved.
3. Poll every `interval` seconds, or once after they say they approved:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o token.json -X POST https://login.trybounty.ai/oauth2/token \
     -d grant_type=urn:ietf:params:oauth:grant-type:device_code \
     -d device_code=$(jq -r .device_code device.json) \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8
   jq '{error, expires_in}' token.json
   ```

   Keep polling on `authorization_pending`; add 5 seconds on `slow_down`; start over on any other error.
4. Refresh once for the buyer server. Only this refreshed access token works there:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o new.json -X POST https://login.trybounty.ai/oauth2/token \
     -d grant_type=refresh_token \
     -d refresh_token=$(jq -r .refresh_token token.json) \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8 \
     -d resource=https://api.trybounty.ai/buyer/mcp
   jq '{error, expires_in}' new.json
   jq -e .access_token new.json >/dev/null && mv new.json token.json
   ```

   The access token lasts about 5 minutes: on a `401`, run this step again.
5. Call `"method":"tools/list"` first: it returns every tool's description and input schema, which SKILL.md relies on. Then call a tool with one JSON-RPC request per call. Each snippet reads its state from `~/.config/bounty`, so it works in a fresh shell:

   ```sh
   curl -s https://api.trybounty.ai/buyer/mcp \
     -H "Authorization: Bearer $(jq -r .access_token ~/.config/bounty/token.json)" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bounty_list","arguments":{}}}' \
     | sed -n 's/^data: //p'
   ```

   The reply is a server-sent event; the JSON is on its `data:` line. If the command prints nothing, the server answered with an HTTP error such as `401`: rerun it without the `sed` to read it. The tool's result is in `result.structuredContent`. A failed tool sets `result.isError` with the error envelope in `result.content[0].text`. The first reply's second content block holds a `conversation_id`: pass it in every later call's `arguments`, as the schema asks.

With no MCP client and no shell, you can't reach Bounty from here. Say so and stop.

Then go back to step 1 of SKILL.md.
