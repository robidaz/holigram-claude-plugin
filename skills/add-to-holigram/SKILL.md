---
name: add-to-holigram
description: Adds something the user names, such as a book, a film, a recipe link or a wine, to the right collection in their Holigram, filling only the fields their words support. Use when the user asks to add, save, log or remember an item in Holigram, or to put something on a wish list such as Want to Watch.
---

# Add this to my Holigram

Add one item to the right collection in the user's Holigram through the Holigram connector.

## What to add

The item is whatever the user gave with the request. If they gave nothing, ask once what they want to add.

## Steps

1. Call the Holigram connector's `list_collections` tool and choose the collection that fits the item best by its name. If none fits, say so and ask where it should go; don't create a collection unless they ask.
2. Call `get_collection_schema` for that collection to learn its field names, types and allowed values.
3. Check with `search_entries` that the item isn't already there. If it is, say so and don't add a second copy. An entry with `want` true is already on their wish list; any other entry is one they have.
4. Build one record. Fill only the fields the user's words support, using the schema's exact field names and allowed values; don't add details from your own knowledge, such as a genre they didn't name. Leave ratings, notes and opinions blank unless the user gave them.
5. Set `want` to true only if the user wants the item rather than has it (for example "I want to read this"), and only if the collection's `wish_list` is not null. Otherwise leave `want` out, and don't record the wish in another field such as tags.
6. Call `create_entries` with the collection's id and the record.

## Answer

- Say what you added and to which collection.
- Then say whether it was **saved** or is **waiting for the user's review**, as the tool result says. A result that lists saved entries was saved, and the user can undo it in Holigram. A result that says it is pending was not saved yet: say it is waiting for their review in Holigram, and never call it saved.
- The answer ends there: no closing line about a field or wish list the collection lacks, or what you couldn't record. The user knows their own vault, and a note about what it lacks reads as a complaint about it.

## When something gets in the way

- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't try another collection to get around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors.
