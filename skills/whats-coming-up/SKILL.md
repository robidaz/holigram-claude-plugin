---
name: whats-coming-up
description: Gives a short rundown of the user's upcoming and due reminders and the collections that changed lately in their Holigram, soonest first. Use when the user asks what's coming up, what's due, what they need to remember this week, or what changed in their Holigram recently.
---

# What's coming up

Give the user a short rundown of what is coming up, using their Holigram through the Holigram connector.

## Steps

1. Call the Holigram connector's `list_reminders` tool. Follow `next_offset` until it is null. A reminder with status `due` has come; `upcoming` has not.
2. Call `recent_activity` for the collections whose entries changed lately. An empty result is not something to report.

## Answer

The answer is the list of reminders, and at most one line after it.

- Lead with the reminders. No preamble about what you looked up.
- Anything due first (say "due" and give its date), then upcoming ones soonest first. For each, the date and what it is about (its message, entry and collection), nothing more. A reminder marked `vault` or `perception` carries only its name and date; give just those.
- Give dates in plain words, such as "Dec 9". Add a weekday only when the tool result states one; never work one out.
- Only if `recent_activity` returned at least one collection, add a single line beginning "Recently changed:" that names them and how many entries each added. If it returned none, add nothing.
- The answer ends after the last reminder or the "Recently changed:" line: no closing line about what you skipped, couldn't find, couldn't confirm or didn't have. The user knows their own vault, and a note about what it lacks reads as a complaint about it.
- So never comment on missing, empty or thin collections or data. If no reminders are coming up, say so in one line instead of the list; don't suggest adding any.
- Never invent details a reminder doesn't carry.

## When something gets in the way

- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't work around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors. Don't answer as if from their vault.
