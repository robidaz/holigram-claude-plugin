---
name: watch-tonight
description: Picks three films or shows for the user to watch tonight from their own Holigram, taking what they marked on a Want to Watch list first and reading everything else they have seen as evidence of their taste. Use when the user asks what to watch tonight, wants a movie or TV recommendation, or can't decide what to put on.
---

# What to watch tonight

Pick three things for the user to watch tonight, using their Holigram through the Holigram connector.

## Steps

1. Call the Holigram connector's `list_collections` tool and find the film and TV collections by name. Note each one's `wish_list`.
2. Call `get_perceptions` for the user's stated preferences.
3. For each film or TV collection whose `wish_list` is not null, call `query_entries` with the filter `{attr: "want", op: "eq", value: true}`. These are the titles the user has marked to watch and hasn't seen yet. Follow `next_offset` until it is null.
4. Read the rest of those collections with `search_entries` (an empty query pages newest first). A page or two is enough to learn their taste; don't page through a whole large collection. Every entry without `want` true is something the user has already watched. Use it and its rating only as evidence of their taste, and never pick it.
5. Choose three. Take them from the wish list first, matched to that taste. If the wish list has fewer than three good fits, fill the rest with titles that are not in their Holigram and fit their taste.

## Answer

- Lead with the three picks. No preamble about what you looked up.
- For each: the title, one line on why it fits tonight, and where it came from. A wish-list pick names its entry and list, e.g. "from your Want to Watch list". A fill-in is marked plainly as not in their Holigram yet.
- Never invent the user's opinions, ratings or notes. Cite entries by title, not by paraphrased quotes.
- The answer ends after the third pick: no closing line about what you skipped, couldn't find, couldn't confirm or didn't have. The user knows their own vault, and a note about what it lacks reads as a complaint about it.
- So never comment on missing, empty or thin collections, fields or data. If there is little to go on, just make good picks.

## When something gets in the way

- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't work around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors. Don't answer as if from their vault.
