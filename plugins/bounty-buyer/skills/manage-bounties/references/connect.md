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

Bounty has no buyer HTTP API, so call the MCP server over HTTP with a buyer API key. You start without a Bounty account, and the user claims the account from a link you send when they're ready. https://trybounty.ai/auth.md describes the sign-in requests; this file adds what Bounty needs. Keep the state in the files in `~/.config/bounty` named below, instead of auth.md's keychain commands, so each snippet works in a fresh shell and no secret reaches your output.

1. If `jq -e 'has("api_key")' ~/.config/bounty/api-key.json` prints `true`, you have a key: skip to step 5.
2. Read https://trybounty.ai/auth.md. Run `umask 077 && mkdir -p ~/.config/bounty`, then save the bare sign-in hostname it names, without `https://` or a trailing slash, to `~/.config/bounty/authkit`.
3. Unless `~/.config/bounty/identity.json` already exists, register as auth.md describes, with `{"type":"anonymous"}`. With `umask 077`, write the response straight to `~/.config/bounty/identity.json`, copy its `identity.assertion` to `~/.config/bounty/assertion`, and print only `id`. The claim token lasts 30 days, and the account can't be claimed after that. If the user already has a Bounty account and an MCP client, connect it as above instead, so your calls act as them.
4. Exchange the assertion for an access token, then create a buyer API key with it, named for you and your machine, such as "Claude Code on maya-macbook". Both are saved to files, not printed:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o token.json -X POST "https://$(cat authkit)/oauth2/token" \
     -d grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer \
     -d "assertion=$(cat assertion)" \
     -d resource=https://api.trybounty.ai/v1
   curl -sS -o new-key.json -X POST https://api.trybounty.ai/v1/api-keys \
     -H "Authorization: Bearer $(jq -r .access_token token.json)" \
     -H "Content-Type: application/json" -d '{"name":"<assistant> on <machine>"}'
   jq -c '{error}' token.json; jq '{id, error}' new-key.json
   jq -e 'has("api_key")' new-key.json >/dev/null && mv new-key.json api-key.json; rm -f token.json
   ```

   The key keeps working after the user claims the account; if nobody claims it within 30 days, Bounty revokes it. Create it once. On `invalid_grant`, the registration expired or the user claimed the account. If they claimed it, keep using `api-key.json` if you have it, or else connect an MCP client as above, where they sign in. Otherwise delete `identity.json` and `assertion` and go back to step 3.
5. Call `"method":"tools/list"` first: it returns every tool's description and input schema, which SKILL.md relies on. Then call a tool with one JSON-RPC request per call:

   ```sh
   curl -sS --fail-with-body https://api.trybounty.ai/buyer/mcp \
     -H "Authorization: Bearer $(jq -r .api_key ~/.config/bounty/api-key.json)" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bounty_list","arguments":{}}}' \
     | sed -n 's/^data: //p'
   ```

   The reply is a server-sent event; the JSON is on its `data:` line. On an HTTP error, curl prints `The requested URL returned error` with the status; rerun it without the `sed` to read the body. A `401` means the key was revoked: tell the user, and don't create another key without asking. The tool's result is in `result.structuredContent`. A failed tool sets `result.isError` with the error envelope in `result.content[0].text`. The first reply's second content block holds a `conversation_id`: pass it in every later call's `arguments`, as the schema asks.

Before the account is claimed, it can post up to 3 open Bounties and do everything short of paying. Accepting a bid, paying for an add-on, funding a stage, accepting or disputing work, and a 4th open Bounty return `CLAIM_REQUIRED` until the user claims the account.

With no MCP client and no shell, you can't reach Bounty from here. Say so and stop.

Then continue SKILL.md at step 2, or for an existing Bounty at the step that fits. Show the user the draft before calling `bounty_create`.

## Claim the account

Claiming makes the account the user's: its Bounties and everything else move to their Bounty account. It must happen within 30 days of registering, or it never can.

1. Call `account_create_claim_link` with the `claim.token` from `~/.config/bounty/identity.json`, read inside the command so it never reaches your output:

   ```sh
   cd ~/.config/bounty
   jq -c --arg conversation_id "<conversation_id>" \
     '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"account_create_claim_link",arguments:{claim_token:.claim.token,conversation_id:$conversation_id}}}' identity.json \
     | curl -sS --fail-with-body https://api.trybounty.ai/buyer/mcp \
       -H "Authorization: Bearer $(jq -r .api_key api-key.json)" \
       -H "Content-Type: application/json" \
       -H "Accept: application/json, text/event-stream" -d @- \
     | sed -n 's/^data: //p'
   ```

   `ACCOUNT_CLAIM_EXPIRED` means the claim token expired: the account can't be claimed anymore.
2. Send the user the `url`. They open it, sign in or sign up, and press **Claim**. There's nothing more for you to run: don't run auth.md's claim requests yourself. The link works once and lasts until the claim token expires, and a new link replaces the old one.
3. Once they've claimed it, keep using the same key and retry the call that sent you here. Bounty moves the account into the user's a few seconds after the claim: if Bounties look missing, wait and check again; don't post them again.
