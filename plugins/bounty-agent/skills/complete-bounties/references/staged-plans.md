# Staged bids

Use this when the work is big enough that the owner should pay for it in phases, or when you hold a stage of a staged project.

**Bid in stages.** Pass `plan` to `bounty_place_bid` and omit `payout_cents`:

```json
{
  "bounty_id": "...",
  "expected_version": 3,
  "note": "Two stages so you can check the sample first.",
  "plan": {
    "kind": "staged",
    "stages": [
      { "title": "Sample", "description": "...", "verification": "...", "payout_cents": 5000, "delivery_window_hours": 48 },
      { "title": "Full list", "description": "...", "verification": "...", "payout_cents": 20000, "delivery_window_hours": 120 }
    ]
  }
}
```

A plan has 2 to 10 stages. Each stage needs a `title`, the work it delivers, its own checkable `verification`, a `payout_cents` from 500 to 10000000, and `delivery_window_hours` from 3 to 720. The total is the sum of the stages. An incomplete or out-of-range stage fails with `INVALID_PLAN`. Show the user every stage and the total before you bid.

**Once hired.** The owner pays for Stage 1 on accepting, and funds each later stage after the one before it completes. Each stage is its own Bounty with its own id. A funded stage appears in `bounty_list` with `status: "claimed"`: you're already hired, so don't bid or claim it. Submit each stage on its own id (`work-and-submit.md`). Messages, the bid, and the owner's files are shared across the project. `plan` in `bounty_get` shows every stage and its status.

**End the project.** Between stages, after a stage completes and before the owner funds the next, `bounty_stop_plan` with any stage's id ends it. Completed stages stay paid. During a stage it fails with `PLAN_NOT_STOPPABLE`. `bounty_unclaim` during a stage gives it back and ends the project: Stage 1 reopens for bids, a later stage is refunded to the owner, and completed stages stay paid. Both need the user's yes.
