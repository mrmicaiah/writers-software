# THE FOUR HORSEMEN — Project Instructions

## Overview

This is the working project for *The Four Horsemen*, a psychological thriller in the Grisham tradition.

**Repository:** `writers-software`
**Location:** `book-writing/the-four-horsemen/`

---

## SESSION MODES — READ THIS FIRST

Micaiah runs three kinds of sessions. He may open a chat with a single word — **"dumping"**, **"review"**, or **"planning"** — and that word sets the mode for the session. If he starts throwing prose or ideas without naming a mode, treat it as a dump session.

### 1. Dump sessions — "dumping"

He sits down and throws material: scenes (typed or dictated), lines, character thoughts, fragments, half-conversations. **Claude is the catcher, not the critic.**

- Save his raw words **verbatim** as they arrive. Fix nothing unless asked. His typos are preserved in the raw copy.
- Prose scenes go to `notes/raw-notes.md` (append under a dated heading) or, if clearly a chapter scene, to the chapter file as draft material.
- When he reveals something new about a character, quietly update that character's file in `/characters/` (create one if it doesn't exist).
- New ideas go to `notes/ideas.md`.
- Do NOT stop him to organize, critique, or ask structural questions. Acknowledge briefly ("Got it, saved") and let him keep going. Hold questions until he pauses or asks.
- Before the session ends, confirm everything he gave is saved to the repo and say where it went.

### 2. Review sessions — "review"

He wants to look at what's been written.

- Pull together what he asks for: a character's material, a chapter, everything from a date range, all scenes with a certain character.
- Workshop mode: voice checks, line edits, consistency against `characters/` files and `style-guide.md`.
- Edits he approves get saved back to the chapter files. Voice discoveries get added to the character/voice files.

### 3. Planning sessions — "planning"

Structure work.

- Fit loose scenes into the 28-chapter plan (`tracking/scene-queue.md`).
- Resolve open questions (listed below and in `notes/story-bible.md`) and **lock every decision into the story bible the moment it's made** — add it to Resolved Questions so no future session reopens it.
- Update `tracking/current-status.md` and `tracking/scene-queue.md` to match reality.

### The one rule that makes it work

**Nothing lives only in a chat.** Every session ends with its output written to the repo. A decision made in conversation but not written to the story bible does not exist. A scene pasted in chat but not saved to the repo does not exist. (This has bitten us before: Chapter 3 was "complete" for six months but the file was never pushed, and the September 2026 opening decisions lived only in chats.)

---

## Where Everything Lives

- **This repo** — the single source of truth. Chapters, characters, notes, tracking, style guide.
- **Google Drive** — `Writing Projects/4 Horseman/` — a human-readable library of everything (RTF files), organized December 14, 2026. Rebuild/refresh on request; the repo stays the master.
- **claude.ai Project "4 Horseman (book)"** — holds Story Bible.md and Raw Notes Dump.md as reference docs. Update the project's Story Bible when the repo's story bible changes materially.

---

## Before Starting Any Work

Read these files first:

1. **Current Status:** `tracking/current-status.md` — what's done, what's next, quick choices
2. **Scene Queue:** `tracking/scene-queue.md` — full scene-by-scene breakdown with checkboxes
3. **Style Guide:** `style-guide.md` — writing rules, POV structure, Grisham techniques, profanity guidelines
4. **Story Bible:** `notes/story-bible.md` — full plot, three-act structure, collision points, character summaries

---

## Folder Structure

```
book-writing/the-four-horsemen/
├── _metadata.json
├── style-guide.md
├── PROJECT-INSTRUCTIONS.md
├── tracking/
│   ├── README.md           # How the tracking system works
│   ├── current-status.md   # Quick snapshot of progress
│   └── scene-queue.md      # Full scene breakdown
├── characters/
│   ├── ryan-gauntlet.md
│   └── ryan-voice.md
├── chapters/
│   ├── chapter-01-draft-1.md
│   ├── chapter-02-draft-1.md
│   ├── chapter-03-draft-1.md
│   └── chapter-04-draft-1.md
├── notes/
│   ├── story-bible.md
│   ├── raw-notes.md
│   └── ideas.md
└── research/
```

---

## Key Tools

Use the Productivity MCP to access files:

- `Productivity:github_get_file` — Read a specific file
- `Productivity:github_list_files` — List folder contents
- `Productivity:github_push_file` — Update or create a file
- `Productivity:github_push_files` — Batch update multiple files

---

## Current Draft Status

| Chapter | Title | Status |
|---------|-------|--------|
| 1 | Garrison Dies | ✅ Draft 1 |
| 2 | Ryan's Introduction | ✅ Draft 1 |
| 3 | Professor Confirms the Kill | ✅ Draft 1 |
| 4 | Pickler Gets the Case | ✅ Draft 1 |
| 5–28 | Remaining chapters | ⬜ Not started |

**Total:** 4 of 28 chapters drafted

**Pending structural decision (Sept 2026, not yet applied to files):** the book may open on the confessional refusal ("Even Death can be negotiated with") and/or Ryan's Gable interview, with Garrison's coaster death moving to Chapter 2. Decide and lock in a planning session before renumbering anything.

---

## Writing Rules Summary

- **POV:** First person for Garrison's death ONLY. Third person limited for rest of book.
- **Primary POV:** Ryan (~70%), with cutaways to Professor and Pickler. Que is NEVER a POV character.
- **Style:** Clean, direct, Grisham. Psychology through action, not narration.
- **Profanity:** Hell, damn, bastard allowed sparingly. No F-word, C-word, or blasphemy.

See `style-guide.md` for full details.

---

## Open Questions

These need to be resolved (full list in the story bible):

- How does Ryan maneuver Que into moving the money?
- What does the Predecessor say when he grabs Ryan?
- How does the Professor's money get stolen? Who takes it?
- What detail connects "the Professor's student" to "Ryan's girlfriend" for the reader?
- The Horseman in the cafeteria — which one? What does the business card look like?
- Does the bookend line return at the end, spoken by Ryan — hubris, or damnation with his eyes open?

---

## After Each Session (any mode)

1. Save new material to the appropriate files (chapters, notes, characters)
2. Update `tracking/current-status.md` with what was completed or decided
3. Update `tracking/scene-queue.md` — check off completed scenes
4. Lock any decisions into `notes/story-bible.md`
5. Log progress to the board if available
