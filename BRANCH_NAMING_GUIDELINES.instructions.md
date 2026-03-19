---
description: Apply when creating or naming git branches
---
# Branch Naming Guidelines

Use this checklist every time you create a branch.

## Pattern

`<type>/<RALLY-ID>-<verb>-<subject>[-<scope>]`

## Rules

1. Use a conventional type prefix: `feat`, `fix`, `hotfix`, `chore`, `refactor`, `docs`, `test`.
2. Keep the branch semantic, concise, and descriptive (target: 3-7 words after prefix).
3. Put the Rally ID immediately after the `/`.
4. Keep Rally ID letter case exactly as in Rally (for example: `DE333689`).
5. Use lowercase only (`a-z`, `0-9`) for words after the Rally ID.
6. Use `/` for type separation and `-` for word separation.
7. Never use spaces, `_`, or special symbols.
8. Do not use uppercase outside the Rally ID.
9. Use hyphens only as word separators (never underscores).
10. Keep one branch focused on one change.
11. Use verb-first action words in the slug (for example: `add`, `update`, `remove`, `refactor`, `fix`).
12. Keep prefixes short and standard.
13. Use product/feature context in the subject when useful (for example: `alerts-preview`, `fare-breakdown`, `price-calendar`).
14. If context is unclear, ask before creating the branch.

## Good examples

- `fix/DE333689-adjust-alerts-preview-typography`
- `fix/DE333689-align-alerts-preview-font-scale`
- `feat/US2218339-add-booking-horizon-remaining-exp-ly`
- `chore/DE334100-update-alerts-preview-token-usage`
- `refactor/DE334210-simplify-alerts-preview-style-hooks`

## Avoid

- `Feature/WEB_New_Booking_Horizon`
- `fix_booking_horizon`
- `fix/de333689-adjust-alerts-preview-typography` (wrong Rally ID case)
- `fix/DE333689-web-fix-alerts-preview` (generic/non-semantic)
- `fix/DE333689-update-and-refactor-and-cleanup` (too broad)

## Quick decision flow

1. Pick type (`feat`/`fix`/`hotfix`/etc.)
2. Confirm Rally ID and keep its original case (for example: `DE333689`)
3. Pick one semantic, verb-first change description tied to the feature
4. Join with `type/RALLY-ID-verb-subject`