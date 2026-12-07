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

## Set your notes root

The skill needs to know which folder holds your project notes. Add a line like this to `~/.claude/CLAUDE.md`:

```
save-and-finish notes root: ~/Notes/Research/
```

If you skip this, Claude asks for the path the first time and offers to add the line for you. If you work on more than one OS, give one path per OS on that line and Claude picks the right one.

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
- The project folder can have a different name from your code folder (`CropYields` → `Crop Yields`). Claude lists the folders to find the match and asks before creating a new project folder. `Agent Diary/` and `Progress Tracker.md` are created on first use.

## Using it with Obsidian

- A vault is just a folder. Point the notes root at the folder inside your vault where you keep projects, for example `<vault>/Research/`. To find a vault's path, right-click any note and choose *Reveal in Finder* (or *Show in system explorer*).
- iCloud-synced vaults are here:
  - macOS: `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/<Vault>/`
  - Windows: `%USERPROFILE%\iCloudDrive\iCloud~md~obsidian\<Vault>\`
- Notes appear in Obsidian as soon as Claude writes them. Obsidian shows the file name as the title, so the diary notes have no `# H1` heading (it would show the title twice).
- Your vault is outside your code project, so Claude Code asks before reading or writing there. To stop the prompts, allow the notes root in `~/.claude/settings.json`:

  ```json
  {
    "permissions": {
      "allow": [
        "Read(~/Notes/Research/**)",
        "Edit(~/Notes/Research/**)"
      ]
    }
  }
  ```

- To pick up later, start a new chat with something like *"Read the latest Agent Diary note for Crop Yields and continue from there."*

## Other Markdown tools

The skill only writes plain `.md` files into folders, so any app that reads a folder of Markdown works: Logseq, Foam or plain VS Code, Zettlr, Typora, iA Writer, or a notes folder in Dropbox or a Git repo. Set the notes root to that folder. You may want to change two rules in `SKILL.md`:

- If your app uses a note's first heading as its title instead of the file name, delete the "no H1" rule.
- If your app expects all notes in one flat folder, change the `Agent Diary/` layout to match.

Apps that keep notes in their own database rather than in files (Notion, Bear, Apple Notes) won't see these notes unless you import them.
