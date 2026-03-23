# Obsidian Vault Organizer

## Purpose
Cowork plugin that analyzes dumped notes (from Perplexity, ChatGPT, web clippers, Readwise), routes them to appropriate vault folders based on tag-priority rules, injects [[wikilinks]], generates index notes, and deduplicates.

## Tools & Stack
- **Cowork plugin format** (.plugin)
- **Windows-MCP** for file operations
- **Python** for vault analysis scripts

## Directory Structure
```
plugin.json              — Plugin manifest
skills/
  vault-organizer/
    SKILL.md             — Skill definition with routing rules
config/
  routing-rules.json     — Tag → folder mapping rules
commands/
  organize.md            — Organize vault notes
  inject-wikilinks.md    — Add [[wikilinks]] to notes
```

## Commands
- `/organize` — Analyze and route notes to correct folders
- `/inject-wikilinks` — Scan notes and inject relevant [[wikilinks]]

## Routing Rules
Tag-priority routing: notes are routed based on their frontmatter tags, with priority ordering when multiple rules match. Custom rules configurable in routing-rules.json.

## Technical Notes
- Dry-run mode generates a JSON plan before executing moves
- Duplicate detection via content hash comparison
- Index note auto-generation for each target folder
- Preserves frontmatter and existing wikilinks
