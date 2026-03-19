# 10x Workflow — AI Dev Instructions

A collection of reusable instruction files for AI coding assistants (Claude Code, GitHub Copilot, Cursor, etc.) that automate repetitive development tasks and enforce team standards — so you stop explaining the same rules over and over.

## What is this?

When you work with AI assistants daily, you repeat yourself constantly:
- "Use our commit message format"
- "Follow our branch naming convention"
- "Fill the PR template properly"

This repo captures those instructions once, so the AI just knows.

## How it works

Each `.instructions.md` file targets a specific repetitive task. The `description` field in the frontmatter tells the AI agent when to load and apply the instructions automatically based on context.

```
---
description: Apply when generating or writing git commit messages
---
... rules ...
```

## Instructions available

| File | Purpose |
|------|---------|
| `COMMIT_MESSAGE_INSTRUCTION.instructions.md` | Generates Rally-prefixed conventional commit messages |
| `BRANCH_NAMING_GUIDELINES.instructions.md` | Enforces `type/RALLY-ID-verb-subject` branch naming |
| `PR_TEMPLATE_FILLING_INSTRUCTIONS.instructions.md` | Fills PR descriptions using the team template with DoD checklist |

## How to use

### Claude Code
Place the `.instructions.md` files in:
```
~/.config/Code/User/prompts/
```
Claude Code picks them up automatically as user-level instructions.

### Cursor / GitHub Copilot (VS Code)
Place files in your project root or `.github/` and reference them in your AI config.

## How to contribute

Have a repetitive task you keep explaining to your AI assistant? Add an instruction file for it.

1. Fork this repo
2. Create a new `.instructions.md` file following the structure below
3. Open a PR

### Instruction file structure

```markdown
---
description: Apply when <specific trigger context>
---

## Goal
One-line summary of what this instruction enforces.

## Rules
- Rule 1
- Rule 2

## Examples
Good: ...
Avoid: ...
```

### Good candidates for new instructions

- Code review comments style
- API error handling patterns
- Test file naming and structure
- Changelog entry format
- Release notes generation
- Database migration naming

## Guidelines for writing instructions

- **Be specific** — vague instructions produce vague output
- **One file = one task** — don't bundle unrelated rules
- **Include examples** — good and bad
- **Write for the AI, not humans** — imperative, unambiguous language
- **Keep it short** — the AI reads every word; don't pad

## License

MIT
