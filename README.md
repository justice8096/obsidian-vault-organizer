# Obsidian Vault Auto-Organizer

Intelligent note router and organizer for Obsidian vaults. Automatically organize notes into folders based on tags, inject wikilinks between related notes, and maintain folder indexes.

## Features

- **Smart Routing** — Routes notes to folders based on configurable tag rules
- **Safe Organization** — Generates move plans for review before execution
- **Wikilink Injection** — Automatically links to related notes by title
- **Folder Indexes** — Generate `INDEX.md` files listing all notes in each folder
- **Dry Run by Default** — See all changes before applying them

## Quick Start

### 1. Installation

Copy the plugin to your Cowork plugins directory:

```bash
cp -r obsidian-vault-organizer ~/.cowork/plugins/
```

### 2. Configure Routing Rules

Edit `config/routing-rules.json`:

```json
{
  "rules": [
    {"tags": ["retirement", "finance"], "folder": "Retirement"},
    {"tags": ["software", "coding"], "folder": "SoftwarePractices"},
    {"tags": ["tarot"], "folder": "TarotCardProject"}
  ],
  "defaultFolder": "Inbox",
  "sourceFolder": "Unsorted",
  "vaultPath": "~/ObsidianVault"
}
```

### 3. Organize Your Vault

```bash
organize
```

See the move plan, then:

```bash
organize --execute
```

Notes are moved to their target folders based on tags.

### 4. Inject Wikilinks (Optional)

```bash
inject-wikilinks
inject-wikilinks --execute
```

Automatically adds `[[wikilinks]]` between related notes.

## Configuration

### Routing Rules

Edit `config/routing-rules.json`:

```json
{
  "rules": [
    {
      "tags": ["tag1", "tag2"],
      "folder": "TargetFolder"
    }
  ],
  "defaultFolder": "Inbox",
  "sourceFolder": "Unsorted",
  "vaultPath": "~/ObsidianVault",
  "options": {
    "createIndexes": true,
    "injectWikilinks": false,
    "dryRun": true
  }
}
```

**Rules Matching:**
- A note matches if it has ANY of the listed tags
- Rules are checked in order; first match wins
- Unmatched notes go to `defaultFolder`

### Note Frontmatter

Include YAML frontmatter in notes:

```yaml
---
tags:
  - retirement
  - finance
created: 2026-03-20
---

# Retirement Planning 2026
```

Tags can also be inline: `#retirement #finance`

## Commands

### organize

Scan, plan, and execute note moves:

```bash
organize                    # Show plan (dry run)
organize --execute          # Execute moves
organize --verbose          # Detailed output
organize --config <path>    # Custom rules file
```

### inject-wikilinks

Add wikilinks between related notes:

```bash
inject-wikilinks            # Show plan
inject-wikilinks --execute  # Execute
inject-wikilinks --verbose  # Detailed output
```

## Workflow

### 1. Capture Notes

Create notes in your `sourceFolder` (default: "Unsorted") with tags:

```yaml
---
tags: [retirement, finance]
---
# 2026 Retirement Plan
```

### 2. Generate Move Plan

```bash
organize
```

Output shows:
- Which notes will move
- Target folder for each note
- Matching tags and rules
- Unmatched notes

### 3. Review and Execute

After reviewing the plan:

```bash
organize --execute
```

Notes are moved to their target folders.

### 4. Create Indexes

The organizer can create `INDEX.md` in each folder:

```markdown
# Retirement

- [[2026_retirement_plan]] — Financial strategy
- [[401k_rollover]] — IRA conversion options
```

Enable in config: `"createIndexes": true`

### 5. Inject Wikilinks

Automatically link to related notes:

```bash
inject-wikilinks --execute
```

Converts title mentions to [[wikilinks]].

## Move Plan Example

When you run `organize`, a plan is generated:

```json
{
  "timestamp": "2026-03-22T10:30:00Z",
  "sourceFolder": "Unsorted",
  "stats": {
    "total": 5,
    "matched": 4,
    "unmatched": 1
  },
  "moves": [
    {
      "file": "retirement_plan.md",
      "currentPath": "Unsorted/retirement_plan.md",
      "targetPath": "Retirement/retirement_plan.md",
      "reason": "Matched tags: retirement, finance",
      "tags": ["retirement", "finance"]
    }
  ]
}
```

Save this file and review before executing.

## Safety Features

- **Dry run by default** — No files moved unless you use `--execute`
- **Move plans saved** — Review before applying
- **No deletions** — Only moves files
- **No overwrites** — Skips if target file exists
- **Obsidian sync handles conflicts** — Version history preserved

## Examples

### Basic Organization

```bash
# See what would happen
organize

# Execute moves
organize --execute
```

### Custom Rules

Create multiple rule files:

```bash
organize --config rules/by-project.json
organize --config rules/by-date.json
```

### Bulk Wikilink Injection

```bash
# Review changes
inject-wikilinks --verbose

# Apply changes
inject-wikilinks --execute
```

## Troubleshooting

**Notes not moving?**
- Check tags in note frontmatter
- Verify tags match rules exactly (case-sensitive)
- Ensure target folders exist

**Wikilinks not injecting?**
- Verify note titles match exactly
- Check that target notes exist in vault
- Enable in config: `"injectWikilinks": true`

**File conflicts?**
- Obsidian handles sync conflicts automatically
- Check `.obsidian/sync` for conflict markers
- Review version history

## Integration

Use with other Obsidian tools:

- **Dataview** — Query organized notes by tag or folder
- **Templater** — Auto-add routing tags to new notes
- **Calendar** — Organize notes by date
- **Task Manager** — Track action items across folders

## Architecture

- **Plugin-based** — Packaged as Cowork plugin
- **Configuration-driven** — All routing rules in JSON
- **Safe by default** — Dry run prevents accidents
- **Reversible** — Plans saved, changes reviewable

## License

MIT License. Copyright (c) 2026 Justice.

## See Also

- [Obsidian Vault Documentation](https://help.obsidian.md/)
- [Tagging in Obsidian](https://help.obsidian.md/Editing+and+formatting/Tags)
- [Internal Links](https://help.obsidian.md/Linking+notes+and+files/Internal+links)

