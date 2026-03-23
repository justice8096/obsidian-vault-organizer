# Organize Vault

Scan, plan, and execute note moves based on routing rules.

## Usage

```bash
organize [--config <path>] [--dry-run] [--execute] [--verbose]
```

## Options

- `--config <path>` — Path to routing-rules.json (default: config/routing-rules.json)
- `--dry-run` — Show plan without executing (default behavior)
- `--execute` — Execute moves after showing plan
- `--verbose` — Show detailed analysis for each note

## Workflow

### Step 1: Scan and Plan

```bash
organize
```

Shows the move plan:
- Which notes will move
- Current path and target path
- Matching rule and tags
- Unmatched notes (will go to defaultFolder)

### Step 2: Review

Examine the plan carefully. Check:
- Are target folders correct?
- Are any moves unexpected?
- Will any files overwrite existing files?

### Step 3: Execute

If the plan looks good:

```bash
organize --execute
```

Notes are moved to their target folders.

## Examples

```bash
# Show plan without executing
organize

# Show detailed plan with verbose output
organize --verbose

# Execute moves after showing plan
organize --execute

# Use custom config file
organize --config my-rules.json --execute
```

## Move Plan Output

The organizer generates `moves-TIMESTAMP.json`:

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
  ],
  "unmatched": [
    {
      "file": "misc_notes.md",
      "reason": "No matching tags. Routes to defaultFolder: Inbox"
    }
  ]
}
```

## Safety Features

- **Dry run by default** — No files moved unless you use `--execute`
- **Plan saved** — Review `moves-TIMESTAMP.json` before executing
- **No deletions** — Only moves files, never deletes
- **No overwrites** — Skips if target file already exists

## Configuration

Edit `config/routing-rules.json`:

```json
{
  "rules": [
    {"tags": ["retirement", "finance"], "folder": "Retirement"},
    {"tags": ["software", "coding"], "folder": "SoftwarePractices"}
  ],
  "defaultFolder": "Inbox",
  "sourceFolder": "Unsorted",
  "options": {
    "createIndexes": true,
    "injectWikilinks": false
  }
}
```

## See Also

- `inject-wikilinks` — Add wikilinks between related notes
- Routing rules configuration in `config/routing-rules.json`

