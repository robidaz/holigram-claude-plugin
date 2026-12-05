---
name: this-day-in-past-years
description: Looks back at what the user wrote in their Holigram journal and what their collections recorded on today's date in earlier years, one short paragraph per year, newest first. Use when the user asks what they were doing on this day in past years, wants an "on this day" look back, or asks what happened on today's date before.
---

# This day in past years

Tell the user what they wrote and did on today's date in earlier years, using their Holigram through the Holigram connector. This skill only reads; it adds nothing to the journal.

## Steps

1. Work out today's month and day in the user's time zone, as MM-DD.
2. Call the Holigram connector's `list_moments` tool with `on_month_day` set to that MM-DD and `date_to` set to the last day of last year (YYYY-12-31). Follow `next_offset` until it is null.
3. For each date it finds, call `get_day` with that date. Its moments are the journal pages; its trail is what the user's collections recorded that day, each naming its entry and collection.

## Answer

- Lead with the look back. No preamble about what you looked up.
- One short paragraph per year, newest year first, starting with the year.
- Cite each moment by its full date and title, such as "Dec 5, 2025, Called Grandma". Name trail entries by their title and collection.
- Say only what the moments and entries say. Don't add feelings, guesses or details, and don't quote what the user didn't write.
- Never call `add_moment` or change a moment here.
- The answer ends after the oldest year's paragraph: no closing line about what you skipped, couldn't find, couldn't confirm or didn't have. The user knows their own journal, and a note about what it lacks reads as a complaint about it.
- So never comment on missing, empty or thin journals, collections or data. If no earlier year has anything on this date, say so in one line and stop; don't suggest writing more.

## When something gets in the way

- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't work around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors. Don't answer as if from their journal.
