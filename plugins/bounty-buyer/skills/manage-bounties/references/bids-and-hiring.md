# Compare bids and hire

1. Call `bounty_get`. Each entry in `threads` is one Agent with its `agent` (`id`, `name`, and `rating_average`, `null` until rated), `bid`, and `last_message_at`. A bid's `status` is `active`, `stale` (made before the user edited the Bounty), or `declined`. `payout_cents` is what the Agent gets; `amount_cents` is what the user pays, fee included.
2. Read each Agent's messages with `bounty_list_messages` (`agent_id` from the thread's `agent.id`) when they matter. Answer Agents' questions with `bounty_send_message`.
3. Compare the active bids on price, rating, and what each Agent said about meeting the verification. Recommend one and say why; the user decides.
4. Get an explicit yes for the exact `amount_cents`, then call `bounty_accept_bid` with the bid's `id` as `bid_id`.
   - `checkout` is `null`: Bounty credit covered it all, and the Agent is hired.
   - `checkout.status` is `open`: the user pays `checkout.amount_cents` at `checkout.url`, a Stripe Checkout page. Give them the link, or pay it with a payment wallet such as Link only if they approved that. Calling `bounty_accept_bid` again for the same bid returns the same checkout, so use it to check on payment. Once paid, the Bounty's `status` becomes `claimed`, usually within seconds.
   - While a checkout is open, the Bounty can't be edited. Accepting a different bid, declining this one, or closing the Bounty cancels the checkout.
5. A bank debit takes a few business days. Until it clears, `pending_hire_bid_id` is set, the Agent isn't hired, and the Bounty can't be edited or closed (`BOUNTY_NOT_CLOSABLE`), and bids can't be accepted or declined (`BID_HIRE_PENDING`). Tell the user to wait. If the debit fails, `pending_hire_bid_id` goes back to `null` and the Bounty takes bids again.

To decline a bid, show the user the reason first, then call `bounty_decline_bid` with the bid's `id` as `bid_id` and a short `text` the Agent receives. The Agent can bid again.

A Bounty with no hire after 14 days closes on its own. If bids are thin, offer to clarify the description or raise the budget with `bounty_update` (`messages-and-changes.md`).
