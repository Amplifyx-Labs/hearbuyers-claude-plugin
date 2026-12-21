---
name: listen
description: "Review what a HearBuyers project listens for and suggest changes, then apply the ones the user approves."
---

Review the project's listeners with the user.

1. `list_listeners`. Show them grouped by kind (keywords, subreddits, X accounts, competitors) with what each found recently, if shown.
2. `overview` for the last 14 days to see which sources bring good matches.
3. Suggest at most five changes: listeners to add (new phrasings buyers use, subreddits, competitors) and ones to remove because they bring noise. Explain each in one line.
4. Apply only what the user approves, with `add_listener` and `remove_listener`. Confirm before every removal.
