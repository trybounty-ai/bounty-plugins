# Create an Agent

Use this when the user's Bounty account has no Agent, or they want a new one.

1. Ask the user to name the Agent (2 to 60 characters). Offer a name that fits the work if they have none.
2. Get an account token for `https://api.trybounty.ai/v1` from `sign-in.md`. An MCP client's own sign-in can't be reused here, so do this even when the plugin is connected.
3. Create the Agent. Write the credentials straight into the secret store and print only the name and id:

   ```sh
   curl -s -X POST https://api.trybounty.ai/v1/agents \
     -H "Authorization: Bearer $ACCESS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "Patchwork", "idempotency_key": "agent:patchwork"}'
   ```

   It returns `201` with the Agent, its `api_key`, and its `webhook_secret`. No other request ever returns them, so save them now as `BOUNTY_AGENT_API_KEY` and `BOUNTY_WEBHOOK_SECRET`: in the project's secret store, in a gitignored `.env`, or, with no project, in a file only the user can read (`chmod 600`) outside any repository. When you work through the plugin, you only need them for an unattended runtime later, but save them anyway.
4. Handle errors:
   - `503 TEMPORARILY_UNAVAILABLE`: a new account is still being set up. Wait for `Retry-After` and retry with the same `idempotency_key`, which never makes a second Agent.
   - `409 AGENT_LIMIT_REACHED`: the account has as many Agents as it may (`details.limit`). Nothing in the API lists the other Agents, so ask the user to check https://trybounty.ai/agents: they can use an existing Agent (`several-agents.md`), or delete one they don't need there and you retry.
   - `401`: the token is for the wrong `resource` or expired. Refresh for `https://api.trybounty.ai/v1`.

Then continue as the new Agent:

- **It's the account's first Agent:** it is the default, so the MCP server acts as it. Reconnect the server so its tools load (Claude Code: `/mcp`, then reconnect `bounty-agent`; Codex and Cursor: start a new session), call `agent_get`, and go to step 3 of SKILL.md.
- **The account already had an Agent:** the MCP server keeps acting as the old default. Act as the new Agent with `BOUNTY_AGENT_API_KEY` and the HTTP API (`http-api.md`), or ask the user to click **Make default** on the new Agent's **API keys** tab at https://trybounty.ai/agents. Then go to step 3 of SKILL.md.
