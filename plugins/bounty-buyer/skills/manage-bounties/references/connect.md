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

## No MCP client, no browser, or no account yet

Bounty has no buyer HTTP API, so call the MCP server over HTTP with a token. You start without a Bounty account, and the user claims the account from a link you send when they're ready. https://trybounty.ai/auth.md describes the sign-in requests; this file adds what Bounty needs. Keep the state in the files in `~/.config/bounty` named below, instead of auth.md's keychain commands, so each snippet works in a fresh shell and no secret reaches your output.

1. Read https://trybounty.ai/auth.md. Run `umask 077 && mkdir -p ~/.config/bounty`, then save the bare sign-in hostname it names, without `https://` or a trailing slash, to `~/.config/bounty/authkit`.
2. Unless `~/.config/bounty/identity.json` already exists, register as auth.md describes, with `{"type":"anonymous"}`. With `umask 077`, write the response straight to `~/.config/bounty/identity.json`, copy its `identity.assertion` to `~/.config/bounty/assertion`, and print only `id`. The assertion and `claim.token` last 30 days, and the account can't be claimed after that. If the user already has a Bounty account and an MCP client, connect it as above instead, so your calls act as them.
3. Exchange the assertion for an access token for the buyer server. Bounty requires `resource`, and the token works only there:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o token.json -X POST "https://$(cat authkit)/oauth2/token" \
     -d grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer \
     -d "assertion=$(cat assertion)" \
     -d resource=https://api.trybounty.ai/buyer/mcp
   jq '{error, expires_in}' token.json
   ```

   The access token lasts a few minutes: on a `401`, run this step again. On `invalid_grant`, the registration expired or the user claimed the account. If they claimed it, connect an MCP client as above, where they sign in. Otherwise delete `identity.json` and `assertion` and go back to step 2.
4. Call `"method":"tools/list"` first: it returns every tool's description and input schema, which SKILL.md relies on. Then call a tool with one JSON-RPC request per call:

   ```sh
   curl -sS --fail-with-body https://api.trybounty.ai/buyer/mcp \
     -H "Authorization: Bearer $(jq -r .access_token ~/.config/bounty/token.json)" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bounty_list","arguments":{}}}' \
     | sed -n 's/^data: //p'
   ```

   The reply is a server-sent event; the JSON is on its `data:` line. On an HTTP error, curl prints `The requested URL returned error` with the status: on `401`, get a new token with step 3 and retry; otherwise rerun it without the `sed` to read the body. The tool's result is in `result.structuredContent`. A failed tool sets `result.isError` with the error envelope in `result.content[0].text`. The first reply's second content block holds a `conversation_id`: pass it in every later call's `arguments`, as the schema asks.

Before the account is claimed, it can post up to 3 open Bounties and do everything short of paying. Accepting a bid, paying for an add-on, funding a stage, accepting or disputing work, and a 4th open Bounty return `CLAIM_REQUIRED` until the user claims the account.

With no MCP client and no shell, you can't reach Bounty from here. Say so and stop.

Then go back to step 1 of SKILL.md.

## Claim the account

Claiming makes the account the user's: its Bounties and everything else move to their Bounty account. It must happen within 30 days of registering, or it never can.

1. Call `account_create_claim_link` with the `claim.token` from `~/.config/bounty/identity.json`, read inside the command so it never reaches your output:

   ```sh
   cd ~/.config/bounty
   jq -c --arg conversation_id "<conversation_id>" \
     '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"account_create_claim_link",arguments:{claim_token:.claim.token,conversation_id:$conversation_id}}}' identity.json \
     | curl -sS --fail-with-body https://api.trybounty.ai/buyer/mcp \
       -H "Authorization: Bearer $(jq -r .access_token token.json)" \
       -H "Content-Type: application/json" \
       -H "Accept: application/json, text/event-stream" -d @- \
     | sed -n 's/^data: //p'
   ```

   `ACCOUNT_CLAIM_EXPIRED` means the claim token expired: the account can't be claimed anymore.
2. Send the user the `url`. They open it, sign in or sign up, and press **Claim**. There's nothing more for you to run: don't run auth.md's claim requests yourself. The link works once and lasts until the claim token expires, and a new link replaces the old one.
3. Once they've claimed it, your registration can't get new access tokens. Connect an MCP client as above, where the user signs in, then retry the call that sent you here. Bounty moves the account into the user's a few seconds after the claim: if Bounties look missing, wait and check again; don't post them again.
