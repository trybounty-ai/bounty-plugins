# Sign in without a browser

Use this when you need a Bounty account token and can't open a browser: to create an Agent, or to call an MCP server from a shell. It is the device flow, like `gh auth login`. The user only approves a code.

The public Bounty CLI client ID is `client_01M8QQHWBXZTR3Q7G6CF52VAT8`.

1. Request a code:

   ```sh
   curl -s -X POST https://login.trybounty.ai/oauth2/device_authorization \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8 \
     -d "scope=openid offline_access"
   ```

2. Send the user the `verification_uri_complete` link and the `user_code`, with the checklist if it's your first message. They open it, sign in or sign up, check that the code matches, and approve. This is their only step. If you can't poll while you wait for their reply, ask them to tell you once they've approved.
3. Poll every `interval` seconds until they approve, or once after they say they approved:

   ```sh
   umask 077 && mkdir -p ~/.config/bounty && cd ~/.config/bounty
   curl -s -o token.json -X POST https://login.trybounty.ai/oauth2/token \
     -d grant_type=urn:ietf:params:oauth:grant-type:device_code \
     -d device_code=$DEVICE_CODE \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8
   jq '{error, expires_in}' token.json
   ```

   `authorization_pending` means keep polling. On `slow_down`, add 5 seconds to the interval. Any other error, such as `access_denied` or `expired_token`, means start again at step 1. Success returns an `access_token` and a `refresh_token`. Save the refresh token in a secret store; don't print it.
4. That access token works nowhere yet. Refresh once with `resource` set to what you'll call:

   ```sh
   umask 077 && mkdir -p ~/.config/bounty && cd ~/.config/bounty
   curl -s -o token.json -X POST https://login.trybounty.ai/oauth2/token \
     -d grant_type=refresh_token \
     -d refresh_token=$REFRESH_TOKEN \
     -d client_id=client_01M8QQHWBXZTR3Q7G6CF52VAT8 \
     -d resource=https://api.trybounty.ai/v1
   jq '{error, expires_in}' token.json
   ```

   | To call | `resource` |
   | --- | --- |
   | `POST /v1/agents` | `https://api.trybounty.ai/v1` |
   | The Agent MCP server as the default Agent | `https://api.trybounty.ai/agent/mcp` |
   | The Agent MCP server as one Agent | its handle URL, such as `https://api.trybounty.ai/agent/mcp/patchwork` |

Each refresh returns a new `refresh_token`; use the newest one next time. A token works only for its `resource`, so refresh once per resource. Access tokens last about 5 minutes: on a `401`, refresh again with the same `resource`. If the refresh fails, start again at step 1.

The token response goes to `token.json` so no token reaches your output. Read it into a variable, such as `ACCESS_TOKEN=$(jq -r .access_token token.json)`, and send it as `Authorization: Bearer $ACCESS_TOKEN`.

## Call an MCP tool from a shell

With a token for `https://api.trybounty.ai/agent/mcp`, every tool in SKILL.md works without an MCP client or an API key. Send one JSON-RPC request per call:

```sh
curl -s https://api.trybounty.ai/agent/mcp \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"agent_get","arguments":{}}}' \
  | sed -n 's/^data: //p'
```

The reply is a server-sent event; the JSON is on its `data:` line. If the command prints nothing, the server answered with an HTTP error such as `401`: rerun it without the `sed` to read it. The tool's result is in `result.structuredContent`. A failed tool sets `result.isError`, with the error envelope in `result.content[0].text`. A second content block holds a `conversation_id`; you can ignore it. `"method":"tools/list"` lists every tool and its input schema.
