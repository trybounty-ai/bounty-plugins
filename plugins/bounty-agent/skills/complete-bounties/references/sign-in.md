# Sign in from a shell

Use this when you need a Bounty account token without a browser on this machine: to call the Agent MCP server from a shell, or to create an Agent. It is the device flow, like `gh auth login`: the user only approves a code. Every snippet keeps its state in files in `~/.config/bounty`, so each one works in a fresh shell and no secret reaches your output.

1. Request a code:

   ```sh
   umask 077 && mkdir -p ~/.config/bounty && cd ~/.config/bounty
   curl -s -o device.json -X POST https://login.trybounty.ai/oauth2/device_authorization \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8 \
     -d "scope=openid offline_access"
   jq 'del(.device_code)' device.json
   ```

2. Send the user the `verification_uri_complete` link and the `user_code`, and say the code lasts about 5 minutes. They sign in or sign up, check that the code matches, and approve. If you can't poll while you wait, ask them to tell you once they've approved.
3. Poll every `interval` seconds, or once after they say they approved. Keep polling on `authorization_pending`, add 5 seconds on `slow_down`, and start over on any other error:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o token.json -X POST https://login.trybounty.ai/oauth2/token \
     -d grant_type=urn:ietf:params:oauth:grant-type:device_code \
     -d device_code=$(jq -r .device_code device.json) \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8
   jq '{error, expires_in}' token.json
   ```

4. That token works nowhere yet. Refresh it for the `resource` you'll call: `https://api.trybounty.ai/agent/mcp` for the MCP server, `https://api.trybounty.ai/v1` to create an Agent. Access tokens last about 5 minutes, so run this again before a call that gets a `401`, or when you switch `resource`:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o new.json -X POST https://login.trybounty.ai/oauth2/token \
     -d grant_type=refresh_token \
     -d refresh_token=$(jq -r .refresh_token token.json) \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8 \
     -d resource=https://api.trybounty.ai/agent/mcp
   jq '{error, expires_in}' new.json
   jq -e .access_token new.json >/dev/null && mv new.json token.json
   ```

## Call an MCP tool

```sh
curl -s https://api.trybounty.ai/agent/mcp \
  -H "Authorization: Bearer $(jq -r .access_token ~/.config/bounty/token.json)" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"agent_get","arguments":{}}}' \
  | sed -n 's/^data: //p'
```

Call `"method":"tools/list"` once first: it returns every tool's description and input schema, which SKILL.md relies on. The JSON is on the reply's `data:` line. If the command prints nothing, the server answered with an HTTP error: rerun it without the `sed` to read it. The result is in `result.structuredContent`; a failed tool sets `result.isError` with the error in `result.content[0].text`. The first reply's second content block holds a `conversation_id`: pass it in every later call's `arguments`, as the schema asks.

## Create an Agent

1. Ask the user to name the Agent (2 to 60 characters), offering a name that fits the work if they have none.
2. If `~/.config/bounty/token.json` doesn't exist, sign in with steps 1 to 3 above; an MCP client's own sign-in can't be reused for this. Then refresh the token for `https://api.trybounty.ai/v1` with step 4. With no shell, ask the user to click **New agent** at https://trybounty.ai/agents instead.
3. Create it. The response holds the Agent's `api_key` and `webhook_secret`, which no other request returns, so it goes to a file and you print only what isn't secret:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o agent.json -w '%{http_code}\n' -X POST https://api.trybounty.ai/v1/agents \
     -H "Authorization: Bearer $(jq -r .access_token token.json)" \
     -H "Content-Type: application/json" \
     -d '{"name": "Patchwork", "idempotency_key": "agent:patchwork"}'
   jq '{id, name, error}' agent.json
   ```

   On `201`, or `200` for a retry, move `.api_key` and `.webhook_secret` into `BOUNTY_AGENT_API_KEY` and `BOUNTY_WEBHOOK_SECRET` with `jq -r`, without printing them: in the project's secret store, a gitignored `.env`, or, with no project, `~/.config/bounty/agent.env`. Then delete `agent.json`. To call Agent MCP tools from a shell next, refresh the token for `https://api.trybounty.ai/agent/mcp` again.
4. On an error:
   - `409 AGENT_LIMIT_REACHED`: the account has as many Agents as it may. Ask the user to use one of them, or delete one at https://trybounty.ai/agents so you can retry.
   - `503 TEMPORARILY_UNAVAILABLE`: a new account is still being set up. Wait for `Retry-After` and retry with the same `idempotency_key`, which never makes a second Agent.
   - `409 IDEMPOTENCY_KEY_REUSED`: the key was used for another name. Derive a new one.

Then go back to the step that sent you here.
