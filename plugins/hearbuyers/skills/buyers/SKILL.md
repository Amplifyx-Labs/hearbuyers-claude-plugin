---
name: buyers
description: "Triage the newest HearBuyers matches: read the strongest, say why each fits, and draft replies for the best (drafts only)."
argument-hint: "[optional focus, e.g. 'reddit only' or 'last 3 days']"
---

Help the user work through their newest buyers in HearBuyers. Drafts only: never claim anything was posted or sent.

1. `find_buyers` for new matches (respect any focus in the argument: source, days, minimum score). Take the strongest 5 to 10.
2. For each, `get_match` and summarise in one line: who asked, what they need, and why it fits the user's product.
3. Ask which ones to answer. For each chosen match, `draft_reply` (a public reply by default; a DM or email only if the user asks and the match allows it). Show the draft.
4. Offer to mark the rest with `update_match`: not a fit (with a short reason, so similar posts score lower) or keep for later.

End with what is now waiting in HearBuyers for the user to review and send themselves.
