# Holigram for Claude

Holigram is a personal data vault: your collections, journal, notes and facts about yourself, kept in one place you control. This plugin gives Claude seven skills that work with your Holigram through the Holigram connector, so you can pick one from Claude's menu, or just ask and Claude picks the right one.

## What you need

- A Holigram account ([holigram.ai](https://holigram.ai)).
- The Holigram connector connected and signed in. The plugin points at the same connector that is listed in Claude's Connectors directory, `https://api.holigram.ai/mcp`, so if you already have it connected you get one set of tools, not two.

## Skills

- **watch-tonight**: three picks for tonight, from your Want to Watch list first, matched to what you have already watched.
- **dinner-around-allergies**: two or three dinner options from your recipes and restaurants, with every allergy treated as a hard rule.
- **whats-coming-up**: a short rundown of your due and upcoming reminders and the collections that changed lately.
- **add-to-holigram**: adds a book, film, recipe, wine or anything else to the right collection, filling only what you said.
- **this-day-in-past-years**: what you wrote and did on today's date in earlier years, one short paragraph per year.
- **add-to-journal**: writes something down as a moment in your journal, in your own words.
- **save-artifact**: makes a page, drawing or diagram and saves it into the Notes folder you name, creating the folder if it's new (Holigram Premium).

## Privacy

The skills are instruction files. They hold none of your data and send nothing anywhere on their own. Every read and write goes through the Holigram connector, under the access levels you set in Holigram for each collection, journal and connection; an add that your settings hold for review waits until you approve it. Holigram logs every call for you to see.

## Support

- Docs: [holigram.ai/docs/mcp](https://holigram.ai/docs/mcp)
- Support: [holigram.ai/support](https://holigram.ai/support)
- Privacy policy: [holigram.ai/privacy](https://holigram.ai/privacy)
- Terms: [holigram.ai/terms](https://holigram.ai/terms)
