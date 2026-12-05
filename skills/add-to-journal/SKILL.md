---
name: add-to-journal
description: Writes something the user says down as a moment in their Holigram journal, in their own words, with no feelings or details added. Use when the user asks to add something to their journal, write something down, log what happened today, or save a journal entry or diary note in Holigram.
---

# Add this to my journal

Write what the user said down as a moment, a dated page in their Holigram journal, through the Holigram connector.

## What to write

The moment is whatever the user gave with the request. If they gave nothing, ask once what they want to write down.

## Steps

1. Use the user's words as they gave them. Don't add feelings, details, a summary or a closing line, and don't reword it. Its first line becomes the moment's title, so don't add a heading of your own.
2. If the user named a journal, call the Holigram connector's `list_moments` tool first and take that journal's id from the journals it returns. Otherwise leave the journal out so it goes to the default journal.
3. Call `add_moment` with their words as the markdown, and the journal id if you have one. A journal at AI can read still takes the moment; it just waits for the user's review.
4. Set a date or a time only if the user gave one ("yesterday", "at 7 this morning"). Otherwise leave both out and Holigram uses now.
5. Add tags, a place or a star only if the user asked for them.

## Answer

- Say in one line that it was written to their journal, naming the journal.
- Then say whether it was **saved** or is **waiting for the user's review**, as the tool result says. A result with status pending was not saved yet: say it is waiting for their review in Holigram, and never call it saved. A result that says it was saved can be undone in Holigram for 30 days.
- Don't repeat their words back unless they ask.

## When something gets in the way

- If `add_moment` says no journal was named and there is no default one AI can read, ask the user which journal to use, naming the ones `list_moments` returns. That is not a refusal.
- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't work around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors.
