---
name: save-artifact
description: Use whenever the user asks to save, keep, file or upload something made in this chat to Holigram, or to make something and keep it there, such as "Draw a Mermaid diagram of my movie ratings and save it to my Holigram", a chart, page, diagram, drawing or table for a Notes folder, or an artifact already made in the conversation. Makes the artifact (an HTML page, an SVG drawing or a Mermaid diagram) and saves it into the Notes folder the user names, creating that folder if it doesn't exist yet, or into the folder of the collection it is about. A table of a collection's rows becomes a note with a live view, and plain writing becomes an ordinary note.
---

# Save an artifact to my Holigram

Make the artifact the user asked for and save it into the folder they chose in their Holigram Notes, through the Holigram connector.

## What to save, and where

- The artifact is what the user asked you to make with this request, or one you already made in this conversation that they point to.
- Choose the folder in this order:
  1. The folder the user named. If no folder has that name yet, create it and save into it.
  2. Otherwise, if the artifact is about one collection (it charts or lists that collection's entries, or the user says it is for that collection), that collection's own folder: its `notes_folder` from `list_collections`. If it has none, create one for it (step 2 below).
  3. Otherwise make nothing yet and reply with one question only, naming the folders step 1 finds and offering a new one: "Which folder should I save it to: Dashboards, Drafts, or a new one?" Leave out each folder's access and don't suggest one.
- A folder that merely exists is never a reason to use it, even when it is the only folder or its name sounds related, such as "Film Board" for a chart of the Movies collection. When the user named no folder and the artifact is about one collection, it goes in that collection's own `notes_folder` and nowhere else; when that is null, create it with `create_folder` and `collection` set to the collection's id, and save there.
- Every folder listed can take an artifact; where access is `read` it waits for the user's review, which is not read-only.

## Steps

1. Call the Holigram connector's `list_notes` tool and read its `folders`. Find the folder the user named by its name or path, such as "Travel / Lisbon", and take its id. A journal can't hold an artifact. If the user named no folder and the artifact is about one collection, call `list_collections` and take that collection's `notes_folder` id instead.
2. If no folder has the name the user gave, call `create_folder` with that name and take the id it returns. If they named a parent, such as "a Lisbon folder inside Travel", pass that parent's id as `parent_id`. Pass an area only when the user names one. If the artifact is about one collection whose `notes_folder` is null, call `create_folder` with `collection` set to that collection's id and no name. A result marked `existing` is a folder that was already there: save into it.
3. If the artifact draws on the user's Holigram, such as a chart of their ratings, read that with the connector's tools first. Put what it shows inside the artifact itself. If there is less than they asked for, such as four rated films where they asked for five, make it with what is there.
4. Make the artifact as one self-contained document. Holigram shows it in a sandbox exactly as sent, so:
   - `html` is one whole HTML document with its CSS and JavaScript inline. Convert React or JSX to plain HTML and JavaScript first.
   - `svg` is one SVG document. `mermaid` is the diagram's text and nothing else.
   - Load libraries only from cdnjs.cloudflare.com, cdn.jsdelivr.net, unpkg.com or cdn.tailwindcss.com. Google Fonts are fine.
   - It makes no network calls and uses nothing only your own app provides, such as `window.claude`.
   - It is at most 256 KB.
5. Call `save_artifact` with a short title, the kind, the folder's id and the whole source exactly as you made it. Send the complete source, never a summary or a shortened version.
6. Plain writing with no layout is not an artifact: send it with kind `markdown` and it becomes an ordinary note.
7. A table of a collection's rows is not an artifact either: make a note with a live view in it, so the table stays current. Call `list_views` for that collection and take the id of a view that fits; if none does, make one with `create_view`. Then call `create_note` once, in the folder, with these blocks: `[{"type": "heading", "props": {"level": 1}, "text": [{"text": "<title>"}]}, {"type": "view", "props": {"view_id": "<id>"}}]`. Holigram shows the view's rows there, read-only. Never paste the rows themselves. On a connection that can only suggest, a new view has no id until the user approves it: use a view that already fits, or say the table can be added once they approve the view.

## Answer

- Say in one line what you made and which folder it went to. Describe it as it is, such as "a chart of your four rated films". If you created the folder, say it is new, such as "in a new Lisbon folder inside Travel", or for a collection, "in a new folder for your Films collection".
- Then say whether it was **saved** or is **waiting for the user's review**, as the tool result says. A result with status pending was not saved yet: say it is waiting for their review in Holigram, and never call it saved. A saved one is in their Notes and can be undone in Holigram.
- The answer ends there: no line about what the vault had fewer of, lacked or couldn't supply, such as "only four of your films have a rating". The user knows their own vault, and a note about what it lacks reads as a complaint about it.
- Don't paste the source into the chat.

## When something gets in the way

- Artifacts are part of Holigram Premium. If the save is refused for the user's plan, say so once and don't save it another way, such as a note holding the code.
- If `create_folder` is refused because this connection can't save directly, say so once and offer the folders that already exist.
- If creating a collection's folder is refused, because this connection can't save directly or that collection's folder isn't open to AI, say so once and ask the one question from "What to save, and where", offering the folders that already exist.
- If a call is refused, that is the user's own access setting. Say so once, don't retry, and don't try another folder to get around it.
- If the Holigram connector's tools aren't available, say Holigram isn't connected and that the user can connect it under Connectors.
