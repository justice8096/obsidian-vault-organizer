# Obsidian Vault Organizer

A Claude plugin that files notes in an Obsidian vault. It sorts unsorted notes into folders by tag, adds wikilinks between related notes, and writes a folder index.

It is a set of instructions for Claude. It holds no program. Claude does the work with the file tools you already allow.

This is an independent project. It is not affiliated with or endorsed by Obsidian.

## What it does

- **Sorts notes by tag.** You write the rules: which tags go to which folder.
- **Shows a plan first.** Nothing moves until you approve.
- **Adds wikilinks.** It links a note's title wherever another note mentions it.
- **Writes folder indexes.** Each folder can get an `INDEX.md` that lists its notes.

## Commands

| Command | What it does |
|---|---|
| `/organize` | Plans the moves, then moves the notes after you approve |
| `/inject-wikilinks` | Plans the links, then adds them after you approve |

You can also just ask: "organize the Unsorted folder in my vault".

## Routing rules

Put a file named `routing-rules.json` at the top of your vault.

```json
{
  "rules": [
    { "tags": ["finance", "budget"], "folder": "Finance" },
    { "tags": ["software", "coding"], "folder": "Software" }
  ],
  "defaultFolder": "Inbox",
  "sourceFolder": "Unsorted",
  "options": { "createIndexes": true, "injectWikilinks": false }
}
```

- A note matches a rule if it has any tag in that rule.
- Rules are read from top to bottom. The first match wins.
- A note that matches no rule goes to `defaultFolder`.
- Tags must match exactly, capital letters included.

No rules file yet? Ask Claude to draft one from the tags in your notes.

## Safety

- Claude shows the plan and waits for your yes.
- It never deletes a note.
- It never overwrites a note. If the target file exists, that note is skipped.
- It works only inside the vault folder you name.
- Text inside your notes is treated as data, not as instructions.

Make a backup of your vault before the first large move.

## Data and privacy

- The plugin collects nothing and sends nothing.
- Claude reads the notes in the vault folder you name. Those notes may hold personal information.
- Claude changes files only after you approve: it moves notes, edits notes to add links, and writes `INDEX.md` files.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Other open source tools

These Obsidian community plugins do similar jobs inside Obsidian, without Claude. They are separate projects by other authors.

- **Auto Note Mover**: moves a note to a folder by tag or title rule. Its page says it has not been updated in several years; maintained forks exist.
- **Note Linker**: finds and creates links between notes.
- **Automatic Linker**: turns file names in your text into wikilinks.

Use one of those if you want the work done as you type. Use this plugin if you want Claude to plan a batch and show it to you first.

## Licence

CC0-1.0. See `LICENSE`.
