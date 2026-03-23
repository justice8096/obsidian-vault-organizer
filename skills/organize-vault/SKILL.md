---
name: Obsidian Vault Auto-Organizer
description: >-
  Intelligent note organizer for Obsidian vaults. Analyzes note content, tags,
  and frontmatter to automatically route notes to correct folders based on
  configurable routing rules. Generates move plans for review, optionally
  injects [[wikilinks]], and maintains folder indexes.
version: 0.1.0
---

# Obsidian Vault Auto-Organizer

Intelligent note routing, wikilink injection, and folder indexing for Obsidian vaults.

## When to Use

- Organizing a large inbox of unsorted notes
- Automatically categorizing notes by topic and tags
- Creating wikilinks between related notes
- Maintaining folder-level indexes
- Keeping your vault organized as you capture new notes

## How It Works

### 1. Configure Routing Rules

Edit `config/routing-rules.json` with your tag-to-folder mappings:

```json
{
  "rules": [
    {"tags": ["retirement", "finance"], "folder": "Retirement"},
    {"tags": ["software", "coding"], "folder": "SoftwarePractices"},
    {"tags": ["tarot"], "folder": "TarotCardProject"}
  ],
  "defaultFolder": "Inbox",
  "sourceFolder": "Unsorted"
}
```

Rules match notes with ANY of the listed tags. First matching rule wins.

### 2. Scan and Plan

The organizer:
1. Scans `sourceFolder` (e.g., "Unsorted") for notes
2. Reads each note's frontmatter, tags, and content
3. Matches against routing rules
4. Generates a JSON move plan
5. Shows plan for review before executing

Example move plan:

```json
{
  "timestamp": "2026-03-22T10:30:00Z",
  "sourceFolder": "Unsorted",
  "moves": [
    {
      "file": "retirement_plan_2026.md",
      "currentPath": "Unsorted/retirement_plan_2026.md",
      "targetPath": "Retirement/retirement_plan_2026.md",
      "reason": "Matched tags: retirement, finance",
      "tags": ["retirement", "finance"]
    },
    {
      "file": "react_hooks_guide.md",
      "currentPath": "Unsorted/react_hooks_guide.md",
      "targetPath": "SoftwarePractices/react_hooks_guide.md",
      "reason": "Matched tags: software, coding",
      "tags": ["software", "coding"]
    }
  ],
  "unmatched": [
    {
      "file": "random_notes.md",
      "reason": "No matching tags. Routes to defaultFolder: Inbox"
    }
  ]
}
```

### 3. Execute Moves

After review, execute the plan to move files to their target folders.

### 4. Inject Wikilinks (Optional)

Scan the vault and inject `[[wikilinks]]` based on note titles:

- Finds notes mentioning other note titles
- Converts titles to `[[wikilinks]]`
- Preserves existing links
- Avoids duplicates

### 5. Generate Indexes

Create or update `INDEX.md` in each folder listing all notes:

```markdown
# Retirement

- [[retirement_plan_2026]] — Long-term financial strategy
- [[401k_rollover]] — IRA conversion options
- ...
```

## Commands

- **`organize`** — Scan, plan, and execute note moves
- **`inject-wikilinks`** — Add wikilinks between related notes

## Configuration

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
  "vaultPath": "/Users/username/Documents/ObsidianVault",
  "options": {
    "createIndexes": true,
    "injectWikilinks": false,
    "dryRun": true
  }
}
```

## Frontmatter Format

Notes should include YAML frontmatter:

```yaml
---
tags:
  - retirement
  - finance
  - 2026
created: 2026-03-20
---

# Retirement Planning for 2026

Content here...
```

Tags can also be inline using `#tag` syntax.

## Safety

- **Dry run by default** — Review all changes before executing
- **Move plan saved** — Always generate and review a plan first
- **Backup before moving** — Obsidian's sync handles file conflicts
- **No file deletion** — Only moves, never deletes files

## Advanced

### Tag Priority

Rules are checked in order. First matching rule wins. Order rules by specificity:

```json
{
  "rules": [
    {"tags": ["project-retirement"], "folder": "Retirement"},
    {"tags": ["retirement"], "folder": "Finance"},
    {"tags": ["finance"], "folder": "Finance"}
  ]
}
```

### Multi-Tag Routing

A note matching ANY tag in the rule gets routed:

```json
{"tags": ["software", "coding", "dev"], "folder": "SoftwarePractices"}
```

A note with tags `["coding", "tutorial"]` matches and routes to SoftwarePractices.

### Wikilink Injection

Scans vault for note title mentions and converts to links:

- **Input:** "I learned about GPT-4 from research papers"
- **Output:** "I learned about [[GPT-4]] from research papers"

Requires note titled "GPT-4" to exist in vault.

## Troubleshooting

**Notes not moving?**
- Check tags in note frontmatter match rules
- Verify sourceFolder path is correct
- Check that target folders exist

**Wikilinks not injecting?**
- Verify note titles match exactly (case-sensitive)
- Check that target notes exist

**File conflicts?**
- Obsidian handles sync conflicts automatically
- Check .obsidian/sync for conflict markers

## See Also

- `organize` command — Run organizing workflow
- `inject-wikilinks` command — Add wikilinks

