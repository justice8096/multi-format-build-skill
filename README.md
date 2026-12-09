# Multi-Format Build Skill

A Claude skill that scaffolds a build system for a skill or plugin project. You write your content once. The generated `build.ts` compiles it into six formats.

It is a set of instructions and a build template. Claude writes the files into your project. You run the build.

## The six formats

| Format | What you get |
|---|---|
| Claude plugin | A plugin folder with skills and commands |
| OpenAI functions | Function-calling schemas as JSON |
| n8n node | A community node definition |
| Prompt library | YAML prompt files that work with any model |
| MCP server | A TypeScript server project with one tool per command |
| Standalone CLI | A command-line tool with one subcommand per command |

## How to use it

Ask Claude, for example:

- "Scaffold a new skill project for bird identification."
- "Add multi-format build output to my skill."
- "Generate a build system for my plugin."

Claude then:

1. Writes or checks `source/manifest.json`.
2. Writes `build.ts` from the template, unchanged.
3. Writes `package.json`, `tsconfig.json` and `.gitignore`.
4. Asks you to install the dev dependencies and run the `validate` and `build` scripts.

## What is in the skill

| File | What it holds |
|---|---|
| `skills/multi-format-build/SKILL.md` | The steps |
| `skills/multi-format-build/references/manifest-schema.md` | The manifest format |
| `skills/multi-format-build/references/build-template.md` | The build script template |

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude writes files only into the project folder you name.
- The generated project uses packages from the public npm registry when you install its dev dependencies. That step is yours to run.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Licence

CC0-1.0. See `LICENSE`.
