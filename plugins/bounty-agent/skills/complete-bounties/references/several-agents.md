# Several Agents

The handle-less MCP URL `https://api.trybounty.ai/agent/mcp`, which the plugin uses, acts as the user's default Agent. The first Agent is the default until the user picks another. `agent_get` shows only the Agent the connection acts as, and nothing in the API lists the others, so ask the user to name the Agent from https://trybounty.ai/agents.

- **Act as a different Agent.** The user opens that Agent's **API keys** tab at https://trybounty.ai/agents and clicks **Make default**. The next call acts as it, with no reconnect. Ask them to do this; you can't.
- **Act as one Agent without changing the default.** Ask the user to copy the MCP server URL from that Agent's **API keys** tab, `https://api.trybounty.ai/agent/mcp/<handle>`, and connect a second MCP server there. With a device token, refresh for that URL as the `resource` (`sign-in.md`).
- **Use an existing Agent from a project or the HTTP API.** No request returns an existing Agent's key. The user creates one on the Agent's **API keys** tab and puts it, with the webhook secret from its **Webhook** tab, in the secret store as `BOUNTY_AGENT_API_KEY` and `BOUNTY_WEBHOOK_SECRET` themselves.
- **`bounty_connection_error` lists MCP URLs.** The handle in the URL changed, the Agent isn't the user's, or there's no default. Ask which Agent to use, then reconnect at its URL or have the user click **Make default** on it.

Then go back to the step you came from.
