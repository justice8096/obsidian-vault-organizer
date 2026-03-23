# Inject Wikilinks

Scan vault and add [[wikilinks]] between related notes based on titles.

## Usage

```bash
inject-wikilinks [--vault <path>] [--dry-run] [--execute] [--verbose]
```

## Options

- `--vault <path>` — Path to Obsidian vault (default: from routing-rules.json)
- `--dry-run` — Show changes without executing (default behavior)
- `--execute` — Execute wikilink injections
- `--verbose` — Show detailed output for each file

## Workflow

### Step 1: Scan and Plan

```bash
inject-wikilinks
```

Scans all notes and identifies potential wikilinks:
- Finds note titles mentioned in other notes
- Plans to convert titles to `[[wikilinks]]`
- Shows what will change

### Step 2: Review

Examine the plan:
- Are the detected links correct?
- Any false positives?
- Check the diff for each file

### Step 3: Execute

If the plan looks good:

```bash
inject-wikilinks --execute
```

Wikilinks are injected into all files.

## Examples

```bash
# Show plan without changes
inject-wikilinks

# Show detailed plan
inject-wikilinks --verbose

# Execute wikilink injections
inject-wikilinks --execute

# Use custom vault path
inject-wikilinks --vault ~/MyVault --execute
```

## How It Works

The wikilink injector:

1. **Scans all notes** in the vault
2. **Extracts titles** from each note's filename or H1 header
3. **Searches for mentions** in other notes' content
4. **Converts mentions to links** using `[[title]]` format
5. **Preserves existing links** (doesn't double-link)
6. **Avoids duplicates** (one link per mention per file)

Example transformations:

```markdown
Before:
I used GPT-4 for this task. GPT-4 is very capable.

After:
I used [[GPT-4]] for this task. [[GPT-4]] is very capable.
```

## Safety Features

- **Dry run by default** — See changes before applying
- **Preserves existing links** — Won't double-link
- **Case-sensitive matching** — "gpt" won't match "GPT-4"
- **Exact title matching** — Titles must match exactly
- **Backup in Obsidian** — Obsidian's version history captures changes

## Configuration

Wikilink options in `config/routing-rules.json`:

```json
{
  "options": {
    "injectWikilinks": true,
    "wikilinkOptions": {
      "matchCase": true,
      "excludeFiles": [".obsidian/**", ".git/**"],
      "maxLinksPerFile": 50
    }
  }
}
```

## Limitations

- **Exact title matching** — Case-sensitive, exact title required
- **Single links** — One link per mention (no multiple links for same title)
- **Ignores code blocks** — Won't inject links inside code
- **Ignores comments** — Won't inject links in HTML comments

## See Also

- `organize` — Route notes to correct folders
- Routing rules in `config/routing-rules.json`

