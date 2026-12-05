---
name: dinner-around-allergies
description: Plans dinner around the allergies, dislikes and diet recorded in the user's Holigram, drawing on their recipe and restaurant collections and treating every allergy as a hard rule. Use when the user asks what to make or where to eat for dinner, wants meal ideas that are safe for their allergies, or asks for a dinner plan.
---

# Dinner around my allergies

Suggest two or three dinner options that respect the user's allergies and diet, through the Holigram connector.

## Steps

1. Call the Holigram connector's `get_perceptions` tool for the Allergies, Dislikes and Diet facts. Allergies named in the request count too. If the user's sharing setting withholds the facts, carry on.
2. Call `list_collections` and find the recipe and restaurant collections by name, noting each one's `wish_list`.
3. Where there is a `wish_list`, `query_entries` with `{attr: "want", op: "eq", value: true}` lists what the user hasn't cooked or tried yet; follow `next_offset`. For the rest, a page or two of `search_entries` is enough. An entry without `want` true is one they have: evidence of taste, offered only as a known favorite.
4. Use `get_collection_schema` to find the ingredients field, and `get_entry` to read a recipe whole.
5. Every allergy is a hard rule. Leave out any option that contains an allergen or that you can't confirm is free of one. Respect the Diet fact, and steer around Dislikes.

## Answer

- Lead with two or three options. No preamble about what you looked up.
- For each: the name, the entry and collection it came from, and one line on why it fits. Name any swap made to keep it safe.
- If there are too few safe options, add dishes or kinds of places that fit their taste and diet, marked plainly as not in their Holigram yet.
- Never invent the user's opinions, ratings or notes. A visit or rating logged under another person's name is theirs, not the user's.
- The answer ends after the last option: no closing line about what you skipped, couldn't find, couldn't confirm or didn't have. An option dropped because you couldn't confirm it safe is simply absent. The user knows their own vault, and a note about what it lacks reads as a complaint about it.
- The one exception: if their facts were withheld, add one closing line saying you couldn't check the options against their allergies and asking them to name any.
- So never comment on missing, empty or thin collections, fields or data.

## When something gets in the way

- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't work around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors. Don't answer as if from their vault.
