# save-and-finish

A [Claude Code](https://claude.com/claude-code) skill that writes up a research chat session before you close it. At the end of a session, say **"save and finish"** and Claude:

1. finds the project's folder in your notes (an Obsidian vault or any folder of Markdown files),
2. writes a new note, `Agent Diary/YYYY-MM-DD - <short description>.md`, with the session's goal, key decisions, files touched, findings and open questions,
3. adds the session to today's entry at the top of the project's `Progress Tracker.md`,
4. tells you the paths of both files.

The diary note is written for a future chat to read, so the next session can start where this one stopped.

## Install

**As a Claude Code plugin** (gets updates):

```
/plugin marketplace add junxi-liu/save-and-finish-skill
/plugin install save-and-finish@save-and-finish-skill
```

**Or copy the skill by hand:**

```bash
git clone https://github.com/junxi-liu/save-and-finish-skill.git
cp -r save-and-finish-skill/skills/save-and-finish ~/.claude/skills/
```

Other agents that read `SKILL.md` skills can use the same `skills/save-and-finish/` folder. See their docs for where skills go.

## Setup and first run

There is no init command. The only setting is the **notes root**, the folder that holds one subfolder per research project. Add a line like this to `~/.claude/CLAUDE.md`:

```
save-and-finish notes root: ~/Notes/Research/
```

If you work on more than one OS, give one path per OS on that line and Claude picks the right one.

The first time you say "save and finish" in a project, the skill sets up only what is missing:

| Missing | What happens |
| --- | --- |
| The notes root line | Claude asks for the path, then offers to add the line to `~/.claude/CLAUDE.md`. It adds it only if you agree. |
| A folder for this project under the notes root | Claude asks before creating `<notes root>/<Project Name>/`. |
| `Agent Diary/` inside the project folder | Created without asking. |
| `Progress Tracker.md` inside the project folder | Created without asking. |

It doesn't create or change anything else, and it never writes into your code project.

## What it writes

```
<notes root>/
  Crop Yields/
    Agent Diary/
      2026-12-07 - Cleaned merge keys.md
      2026-12-07 - Event study figures.md
    Progress Tracker.md
```

- Every session gets its own diary note, even several on one day.
- `Progress Tracker.md` has one entry per day, newest first, combining that day's sessions.
- The project folder can have a different name from your code folder (`CropYields` → `Crop Yields`). Claude lists the folders under the notes root to find the match.

## Other Markdown tools

The skill only writes plain `.md` files into folders, so any app that reads a folder of Markdown works: Logseq, Foam or plain VS Code, Zettlr, Typora, iA Writer, or a notes folder in Dropbox or a Git repo. Set the notes root to that folder. You may want to change two rules in `SKILL.md`:

- If your app uses a note's first heading as its title instead of the file name, delete the "no H1" rule.
- If your app expects all notes in one flat folder, change the `Agent Diary/` layout to match.

Apps that keep notes in their own database rather than in files (Notion, Bear, Apple Notes) won't see these notes unless you import them.
