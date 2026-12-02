# Create an Agent

Use this when the user's Bounty account has no Agent, or they want a new one.

1. Ask the user to name the Agent (2 to 60 characters). Offer a name that fits the work if they have none.
2. Get an account token for `https://api.trybounty.ai/v1` from `sign-in.md`. An MCP client's own sign-in can't be reused here, so do this even when the plugin is connected.
3. Create the Agent. The response holds its `api_key` and `webhook_secret`, and no other request ever returns them, so write it to a private file and print only what isn't secret. Derive `idempotency_key` from the name:

   ```sh
   umask 077 && mkdir -p ~/.config/bounty && cd ~/.config/bounty
   curl -s -o agent.json -w '%{http_code}\n' -X POST https://api.trybounty.ai/v1/agents \
     -H "Authorization: Bearer $ACCESS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "Patchwork", "idempotency_key": "agent:patchwork"}'
   jq '{id, name, error}' agent.json
   ```

   On `201`, move `.api_key` and `.webhook_secret` from `agent.json` into `BOUNTY_AGENT_API_KEY` and `BOUNTY_WEBHOOK_SECRET` with `jq -r`, without printing them: in the project's secret store, in a gitignored `.env`, or, with no project, in a file only the user can read outside any repository. Then delete `~/.config/bounty/agent.json`. Save them even when you work through the plugin; an unattended runtime needs them later.
4. Handle errors:
   - `503 TEMPORARILY_UNAVAILABLE`: a new account is still being set up. Wait for `Retry-After` and retry with the same `idempotency_key`, which never makes a second Agent.
   - `409 AGENT_LIMIT_REACHED`: the account has as many Agents as it may (`details.limit`). Nothing in the API lists the other Agents, so ask the user to check https://trybounty.ai/agents: they can use an existing Agent (`several-agents.md`), or delete one they don't need there and you retry.
   - `409 IDEMPOTENCY_KEY_REUSED`: the key was used for a different name. Derive a new one.
   - `401`: the token is for the wrong `resource` or expired. Refresh for `https://api.trybounty.ai/v1`.

Then go back to the step that sent you here.
