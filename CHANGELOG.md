# Changelog

## 1.1.0

Brought the skill in line with the Anthropic plugin directory rules.

- Added a plugin manifest at `.claude-plugin/plugin.json`, and an icon.
- The skill moved to `skills/multi-format-build/`, with its references beside it.
- Repaired double-encoded characters in the skill text. Dashes and the folder diagram were unreadable.
- The front matter description is one quoted line.
- The verify step names the scripts to run instead of literal shell commands.
- Added the CC0 licence file. The README used to say MIT.
- README rewritten: what the skill writes, and what you run yourself.
- New: a build and gate for the directory edition, a check on every pull request, and a publish workflow for a `directory` branch.
- Line endings are set to LF.
