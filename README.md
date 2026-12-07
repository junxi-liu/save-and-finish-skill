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

## Setup

The skill writes into a folder that you choose, so everyone sets it up once for themselves. There is no setup script. You choose a folder, tell Claude where it is, and optionally let Claude write there without asking each time.

### 1. Choose a notes root

The **notes root** is the folder that holds one subfolder per research project:

```
<notes root>/
  Crop Yields/
  Trade Networks/
```

Where to put it:

- **Inside your notes app** if you use one, so the diary notes sit next to your other notes. In Obsidian, make a folder such as `Research/` inside your vault and use that folder rather than the whole vault, so project folders don't mix with everything else.
- **In a synced folder** (iCloud, Dropbox, OneDrive, Google Drive) if you work on more than one computer. Then sessions from every machine go into the same diary and tracker.
- **In a plain folder or a Git repo** if you don't use a notes app. Any folder that can hold Markdown files works.

Keep it outside your code projects. The diary is about the project rather than part of it, and keeping it outside keeps your notes out of the project's Git history.

### 2. Find its full path

| Where the folder lives | Typical path |
| --- | --- |
| Obsidian vault synced with iCloud, macOS | `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/<Vault>/Research/` |
| Obsidian vault synced with iCloud, Windows | `%USERPROFILE%\iCloudDrive\iCloud~md~obsidian\<Vault>\Research\` |
| Any other Obsidian vault | Wherever you created the vault. Right-click a note in Obsidian and choose *Reveal in Finder* (macOS) or *Show in system explorer* (Windows). |
| Dropbox, OneDrive or Google Drive | The synced folder in your home folder, or under `~/Library/CloudStorage/` on recent macOS |
| A plain folder | Anything you like, e.g. `~/Notes/Research/` |

To copy a path exactly: on macOS, right-click the folder in Finder, hold **Option**, and choose *Copy "…" as Pathname*. On Windows, **Shift**-right-click the folder and choose *Copy as path*.

### 3. Tell Claude where it is

Add one line to your global `~/.claude/CLAUDE.md` (create the file if it doesn't exist):

```
save-and-finish notes root: ~/Notes/Research/
```

If you use the same notes on more than one OS, add one line per OS:

```
save-and-finish notes root (macOS): ~/Library/Mobile Documents/iCloud~md~obsidian/Documents/Notes/Research/
save-and-finish notes root (Windows): %USERPROFILE%\iCloudDrive\iCloud~md~obsidian\Notes\Research\
```

To use a different notes root for one project, put the line in that project's own `CLAUDE.md`. It takes precedence over the global one.

If you skip this step, Claude asks for the path the first time you say "save and finish" and offers to add the line for you.

### 4. Let Claude write there without asking (optional)

The notes root is outside your project, so Claude Code asks for permission whenever it reads or writes there. To allow it once and for all, add rules for the same path to `~/.claude/settings.json`:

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

`Edit` also covers creating new files.

### 5. Project folders

You can create a folder for each project yourself or let Claude create it the first time. Its name doesn't have to match your code folder (`CropYields` → `Crop Yields`). Claude lists the folders under the notes root and picks the match.

### What the first run creates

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

## Other Markdown tools

The skill only writes plain `.md` files into folders, so any app that reads a folder of Markdown works: Logseq, Foam or plain VS Code, Zettlr, Typora, iA Writer, or a notes folder in Dropbox or a Git repo. Set the notes root to that folder. You may want to change two rules in `SKILL.md` (copy the skill by hand to edit it, since plugin updates overwrite the installed copy):

- If your app uses a note's first heading as its title instead of the file name, delete the "no H1" rule.
- If your app expects all notes in one flat folder, change the `Agent Diary/` layout to match.

Apps that keep notes in their own database rather than in files (Notion, Bear, Apple Notes) won't see these notes unless you import them.
