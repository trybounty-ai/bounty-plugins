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

Bounty has no buyer HTTP API, so call the MCP server over HTTP with a token. You start without a Bounty account, and the user claims the account with their email when they're ready. https://trybounty.ai/auth.md describes the sign-in requests; this file adds what Bounty needs. Keep the state in the files in `~/.config/bounty` named below, instead of auth.md's keychain commands, so each snippet works in a fresh shell and no secret reaches your output. No `~/.config/bounty/claim.json` means the account isn't claimed yet.

1. Read https://trybounty.ai/auth.md. Run `umask 077 && mkdir -p ~/.config/bounty`, then save the bare sign-in hostname it names, without `https://` or a trailing slash, to `~/.config/bounty/authkit`.
2. Unless `~/.config/bounty/identity.json` already exists, register as auth.md describes, with `{"type":"anonymous"}`. With `umask 077`, write the response straight to `~/.config/bounty/identity.json`, copy its `identity.assertion` to `~/.config/bounty/assertion`, and print only `id`. The assertion and `claim.token` last 30 days, and the account can't be claimed after that. If the user already has a Bounty account, claim this new account now ("Claim the account" below) so your calls act as them.
3. Exchange the assertion for an access token for the buyer server. Bounty requires `resource`, and the token works only there:

   ```sh
   umask 077 && cd ~/.config/bounty
   curl -s -o token.json -X POST "https://$(cat authkit)/oauth2/token" \
     -d grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer \
     -d "assertion=$(cat assertion)" \
     -d resource=https://api.trybounty.ai/buyer/mcp
   jq '{error, expires_in}' token.json
   ```

   The access token lasts a few minutes: on a `401`, run this step again. On `invalid_grant` with no `claim.json`, the registration expired unclaimed, or the user claimed the account with an Agent's claim link: delete `identity.json` and `assertion` and go back to step 2. After a claim link, the user has a Bounty account, so claim the new one right away. With `claim.json`, renew the assertion (step 4 of "Claim the account") and run this step again.
4. Call `"method":"tools/list"` first: it returns every tool's description and input schema, which SKILL.md relies on. Then call a tool with one JSON-RPC request per call:

   ```sh
   curl -s https://api.trybounty.ai/buyer/mcp \
     -H "Authorization: Bearer $(jq -r .access_token ~/.config/bounty/token.json)" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bounty_list","arguments":{}}}' \
     | sed -n 's/^data: //p'
   ```

   The reply is a server-sent event; the JSON is on its `data:` line. If the command prints nothing, the server answered with an HTTP error such as `401`: rerun it without the `sed` to read it. The tool's result is in `result.structuredContent`. A failed tool sets `result.isError` with the error envelope in `result.content[0].text`. The first reply's second content block holds a `conversation_id`: pass it in every later call's `arguments`, as the schema asks.

Before the account is claimed, it can post up to 3 open Bounties and do everything short of paying. Accepting a bid, paying for an add-on, funding a stage, accepting or disputing work, and a 4th open Bounty return `CLAIM_REQUIRED` until the user claims the account.

With no MCP client and no shell, you can't reach Bounty from here. Say so and stop.

Then go back to step 1 of SKILL.md.

## Claim the account

Claiming makes the account the user's: its Bounties and everything else move to their Bounty account. It must happen within 30 days of registering, or it never can.

1. Ask the user for the email of their Bounty account, or the one they want to sign up with.
2. Start an account claim as auth.md describes, with `{"type":"service_auth","claim_token":"<claim.token>","login_hint":"<their email>"}`. Read `claim.token` from `~/.config/bounty/identity.json` inside the command; never print it.
3. Send the user `attempt.verification_uri` and say it lasts 5 minutes. Tell them to open it in a private window, or after signing out of Bounty: a browser signed in as someone else shows "Wrong account" with no way to sign out. They sign in or sign up, and the page shows an 8-character code such as `QPRP-CVSN`. Ask them to send you the code. If the link expires first, repeat step 2 for a new one.
4. Complete the claim as auth.md describes, with `{"claim_token":"<claim.token>","user_code":"<their code>"}`, reading `claim.token` the same way. With `umask 077`, write the response to `~/.config/bounty/claim.json` and print only `status`, which should be `"verified"`. It holds a new assertion and a refresh token that lasts 30 days: copy the assertion to `~/.config/bounty/assertion`. When the assertion expires, renew it with `{"type":"refresh"}` and the refresh token, as auth.md describes. Each refresh replaces the refresh token, so write the whole response over `claim.json`, then copy its assertion to `assertion`. Run step 3 of "No MCP client, no browser, or no account yet" again: tokens you exchange from now on act as the user.
5. Bounty moves the account into the user's right after `verified`, in the background. If Bounties look missing, wait a few seconds and check again; don't post them again.

Then go back to the step that sent you here.
