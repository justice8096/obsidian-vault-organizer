# Changelog

## 0.2.0

Brought the plugin in line with the Anthropic plugin directory rules.

- The manifest moved to `.claude-plugin/plugin.json` and gained author, licence and repository fields.
- The skill and both commands are rewritten as steps Claude follows. The old text described an `organize` shell program that was never part of this repository.
- Commands have front matter and pre-approve reading tools only.
- The rules file now lives in the vault. The plugin ships an example under the skill.
- The README states what Claude reads and changes. It names the licence as CC0-1.0, to match the `LICENSE` file. It used to say MIT.
- `CLAUDE.md` became `CONTRIBUTING.md`. The root `SKILL.md` stub is removed.
- New: a build and gate for the directory edition, a check on every pull request, and a workflow that publishes to a `directory` branch on each version tag.
- Line endings are set to LF.
- Added an icon, a release workflow, and a README list of other open source tools that do similar jobs.
