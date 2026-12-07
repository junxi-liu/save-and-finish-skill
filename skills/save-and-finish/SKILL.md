---
name: save-and-finish
description: "End-of-session protocol for research projects: write a per-session Agent Diary entry and prepend to the project's Progress Tracker.md inside the user's notes folder (an Obsidian vault or any folder of Markdown files). USE FOR: when the user says 'save and finish', 'save & finish', 'wrap up and save', 'finish and save', or any close variant signalling the end of a research-project chat session; when locating the project's notes folder; when deciding what to write in a per-session diary file vs. what consolidates into Progress Tracker; when the project's working-directory name differs from its human-readable notes folder name (e.g. CropYields vs Crop Yields). DO NOT USE FOR: projects with no notes folder, mid-session note-taking unrelated to the end-of-session ritual, generic reminders or scheduling."
---

# Research Session Documentation

Triggered by the user saying **"save and finish"** (or close variants like "save & finish", "wrap up and save", "finish and save"). Captures the chat session as exportable memory inside the project's notes folder.

## Notes root

All project folders live under one **notes root** that the user chooses (for example `<vault>/Research/` inside an Obsidian vault). To find it:

1. Look in the user's `CLAUDE.md` files for a line like `save-and-finish notes root: <path>`. A line in the project's `CLAUDE.md` takes precedence over one in the global `~/.claude/CLAUDE.md`. If there is one line per operating system (e.g. `save-and-finish notes root (macOS): <path>`), use the one for the current OS.
2. If no such line exists, ask the user for the path, then offer to add the line to `~/.claude/CLAUDE.md` so future sessions find it.

Each project has its own folder, `<notes root>/<Project Name>/`. `<Project Name>` is the human-readable name of the research project, which **may not match the working-directory name** (e.g., working dir `CropYields` → notes folder `Crop Yields`). List the contents of the notes root to find the matching folder rather than guessing. If no matching folder exists, ask the user before creating one.

## Folder layout (per project)

- `Agent Diary/` — one markdown file per chat session.
- `Progress Tracker.md` — single date-based running history, newest at top.

If either is missing inside an existing project folder, create it on first use.

## Agent Diary conventions

- Filename: `YYYY-MM-DD - <short description>.md` (date = session's start date).
- **One file per session, always.** Sessions on the same day each get their own file. Never overwrite or merge into an existing session's file. If two same-day sessions would collide on filename, add a disambiguating suffix.
- Content is the session's **exportable memory** — meant to be re-read in a future chat so that chat can pick up with full context. Include:
  - Task / goal
  - Key decisions
  - Files touched (with paths)
  - Findings or results
  - Open questions
- Prefer rich, specific notes over terse bullets.
- Skip trivial / near-empty sessions.
- **Do not add a top-level `# H1` heading that duplicates the filename** — Obsidian renders the filename as the note title; an H1 creates a visible double title.
- **Do not use emojis.**

## Progress Tracker conventions

- Single file per project: `Progress Tracker.md`.
- Entries in **reverse chronological order** (newest at top), separated by `---` dividers.
- Each dated entry is a per-day consolidation across all that day's sessions (this is where multi-session merging happens, NOT in the diary).
- If today's entry already exists, merge the current session's contribution into it; otherwise create a new dated section at the top.

## "Save and finish" sequence

1. Locate the project's notes folder (see "Notes root" above).
2. Write a **new** file in `Agent Diary/` named `YYYY-MM-DD - <short description>.md` capturing this session's task / goal, key decisions, files touched (with paths), findings, and open questions — enough that a future chat can use it as memory.
3. Prepend or merge into today's entry at the top of `Progress Tracker.md`. Merge if today's section already exists; otherwise create a new dated section at the top.
4. Report back the two file paths written/updated.

Use the current date for both the diary filename and the tracker entry. Convert any relative dates the user mentioned ("last Thursday", "yesterday") to absolute (`YYYY-MM-DD`) when writing.
