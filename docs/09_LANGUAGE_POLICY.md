# 09 — Project Language Policy

**Status:** APPROVED BASELINE  
**Last updated:** 2026-12-10

## 1. Repository and product language

All project-facing repository content and all player-facing in-game content must be written in English.

This includes:
- README and all Markdown documentation.
- Game Design Documents and technical specifications.
- GitHub Issues, Pull Requests, commit messages and decision records.
- In-game UI, menus, interaction prompts and system messages.
- Subtitles, audio captions and player-readable narrative documents.
- Tooltips, accessibility text and credits.

Private design discussions between the developer and assistant may use Vietnamese. They are not part of repository documentation or game content unless deliberately translated, reviewed and approved.

## 2. Localization readiness

The project should be localization-ready from the beginning, even though English is the initial project language.

- Do not hardcode player-facing strings throughout GDScript files.
- Use stable localization keys for UI and player-facing content.
- Design layouts to accommodate translations longer than the English source.
- Keep text separated from gameplay logic.
- Treat embedded narrative documents as localizable content rather than script constants.

## 3. Additional languages

Launch languages are not yet decided. Do not assume Vietnamese will be a launch language merely because private development discussions use Vietnamese.

## 4. Review requirements

All text added to the repository must be checked for:
- Consistent terminology.
- Natural, clear English.
- Consistency with approved lore and the protected protagonist twist.
- UI readability and layout constraints.
- Accessibility needs, including subtitle and caption clarity.