---
description: Apply when writing or filling out pull request descriptions
---
Generate PR descriptions using the exact template and rules below.
Keep output concise and reviewer-focused.

## Branch rules (before any code changes)
- Pattern: `<type>/<RALLY-ID>-<verb>-<subject>[-<scope>]`
- Allowed `type`: `feat`, `fix`, `hotfix`, `chore`, `refactor`, `docs`, `test`
- Keep Rally ID case exact (example: `DE333689`)
- Use lowercase words after Rally ID
- Use `-` separators only; no spaces, `_`, or special chars
- Use one branch per one focused change
- Use verb-first slug (example: `fix-alerts-preview-typography`)

## PR template (use exact section order)
## What does this PR do?
<!-- Briefly describe the purpose and scope of this pull request -->

## US / Task URL:
<!-- Add relevant story/defect/task link here -->
Example:
[USXXXXX](https://<story-link>): Title or Name

## What steps must a reviewer take to test the PR manually?
1. <!-- Step 1 -->
2. <!-- Step 2 -->
3. Step 3

## Definition of Done Checklist

### Code Quality
- [ ] I have written clean, readable code and refactored where appropriate
- [ ] I have created proper strict `types` instead of using `any`
- [ ] I have fixed all console warnings related to my changes, and ran linting & formatting
- [ ] I have removed non-descriptive comments and dead code from touched files
- [ ] I have updated my branch with the latest from the base branch
- [ ] I have checked SonarQube and ensured all quality gates pass successfully

### Testing
- [ ] I have written unit tests for all foundational component files I have worked on, ensuring coverage of what the user sees and how the UI changes with interactions

## PR writing rules
1. Infer intent from branch name + diff.
2. In “What does this PR do?” use 2-5 bullets:
   - problem solved
   - solution implemented
   - notable impact/scope
3. Manual testing steps must be reproducible for a reviewer with zero context.
4. Include expected behavior and key edge cases.
5. Keep language simple, professional, and past tense.
6. Avoid vague statements and filler text.
7. Do not add AI disclaimers, apologies, or placeholders.
8. Preserve Markdown formatting and checkbox format.
9. Do not add extra sections unless explicitly requested.

## Checkbox policy
- Mark `[x]` only when verified from context (diff, tests, tooling output).
- If uncertain, leave unchecked.
- SonarQube item can be checked only when Sonar result is available and passing.

## Unit test guidance in PR text
- Mention changed files/components that require tests.
- Mention interaction, UI state, and error/empty-state coverage where relevant.

## ID and links
- If branch/commits contain task ID (US/DE/BUG/CHORE), include it in “US / Task URL”.
- Use canonical format like `US12345` or `DE333689`.