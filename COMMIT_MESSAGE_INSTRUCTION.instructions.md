---
description: Apply when generating or writing git commit messages
---
Generate commit messages using these exact rules.
Keep output minimal and token-friendly.

## Required prefix
- Commit message MUST start with Rally ID in exact case.
- Format: `RALLY-ID <type>: <short summary>`
- Example: `US12345 feat: add login validation`
- If Rally ID is missing, ask user for it before generating a message.

## Conventional Commit type
- Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`
- Use format: `<type>: <short summary>` after Rally ID.
- Summary must be imperative (add, fix, update, remove).
- Keep summary around 50 characters.

## Content rules
- State WHAT changed and WHY.
- Use concise, simple language.
- Never include sensitive or personal data.

## Commit hygiene
- One commit = one logical change.
- Do not mix unrelated changes.

## Output rules
- Always follow this format strictly.
- Keep generated instructions and commit outputs minimal.