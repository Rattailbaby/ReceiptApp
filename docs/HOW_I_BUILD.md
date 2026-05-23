# HOW I BUILD — playbook for starting + running any project with AI help

This is Caleb-facing. Written in plain language. Reference when starting a new project, onboarding a new AI, or feeling lost.

It's not a list of rules. It's a list of habits that have actually saved time on real projects (ARIA, Uncrumple, LoadBlock).

---

## Day 1 — setup checklist (any new project)

1. **Pick a real folder location.** Not Downloads. Use `C:\Projects\<name>\` or similar. Downloads is a transient folder that gets cluttered and sometimes auto-clears.
2. **One name, settled early.** Even if it's a placeholder, pick something acceptable on day 1. Renaming costs effort. (Example: "floating window thing" → QuadSwitch → LoadBlock had renaming cost. Pick once.)
3. **Write a pitch file FIRST, before any code.** One page. Four things:
   - What it is (one sentence)
   - Who it's for (one sentence)
   - What problem it solves (one sentence)
   - **What it's NOT** ← the most important line. This stops scope creep.
4. **`git init` + create a GitHub repo.** Backup + history + cross-AI access. Push the pitch file as your first commit.
5. **DON'T preload governance.** Don't copy CLAUDE.md, JUNK_DRAWER, ACTIVE_DESK, or any meta-system files from ARIA. Each project earns its own when it hits real friction.
6. **Smallest working version, not architecture.** The first commit should do ONE tiny piece of the thing you want. Not the full structure. Not the full data model. One thing that works.

---

## What to tell ANY new AI (first session)

First message template (adapt as needed):

```
Read these files first, in order:
1. [PROJECT.md / pitch file]
2. CLAUDE.md (if it exists yet)
3. Any other reference files specific to this project

Then tell me what you understand about the project. Propose what 
to work on first. DO NOT write code yet.

Sign your responses -<Name> [r<N>] so I can track which response 
is which.
```

Why this works:
- AI reads context BEFORE acting
- AI proposes BEFORE building (catches misunderstanding early)
- Signature lets you reference past responses by number

If it's a multi-AI project, add:
```
You are the [role] in a trio with [other AIs]. Only [executor] commits 
to the repo. You are read-only / advisory / etc.
```

---

## Verify-don't-vibe (your defense against vibe coding)

The full list is in `docs/system/VIBE_CODING_TRAPS.md`. Short version:

- **Run the code after every change.** Even ones that "obviously" work.
- **Ask "explain this in plain English"** before accepting any code longer than ~10 lines.
- **Ask "what's the simplest version?"** when AI proposes a class, pattern, or abstraction.
- **Ask "WHY is this error happening?"** before accepting any error-handling fix.
- **Ask "show me the actual lines"** when AI describes file contents.

The meta-rule: vibe coding starts when verification stops. Keep verifying on the cheap stuff, not just the hard stuff.

---

## Naming discipline (the single biggest win)

**Use your own words.** When an AI names a file, function, or concept, ask yourself: "would I naturally say that word?"

If no → push back. Pick a word you'd actually say.

Examples from real work:
- AI wanted "GRAVEYARD.md" → you picked "Junk Drawer" → better fit
- AI wanted "SOP command" → you said "not intuitive" → being redesigned
- AI wanted "external prefrontal cortex" → fine as a description, never as a filename

Why this matters: if you can't naturally say the word, you won't remember the thing, you won't use it, and eventually you'll abandon it. AIs love clever names. You need useful names.

---

## When you hit friction, port the right ARIA piece

Don't port files preemptively. Port the principle/file when the friction shows up:

| You're feeling... | Port this from ARIA |
|---|---|
| Lost, "what are we doing again?" | `ACTIVE_DESK.md` pattern |
| Same rejected idea keeps coming back | `JUNK_DRAWER.md` pattern |
| AI's reasoning seems based on stale state | Read-at-HEAD discipline |
| AI keeps over-summarizing what you said | Caleb-Signal-Stays-Verbatim discipline |
| AI keeps reaching for "best practices" | The "concrete failure case?" question |
| AI keeps doing things you didn't ask | Only One Executor + verbatim authorization gate |
| Multi-AI rounds are getting messy | Cross-React Always Required pattern |
| Naming feels off | "Use your own words" rule |

Each piece exists because something real broke. If LoadBlock (or next project) breaks the same way, port the piece. If it doesn't break that way, don't.

---

## Multi-AI discipline (only when using more than one AI)

If you're using only one AI on a project, ignore this section. Single-AI is fine for small projects.

If you're using multiple (PowerShell Code + Reed + GPT + Claude on ARIA):

- **Only One Executor.** Only one AI commits to the repo. Everyone else read-only. No exceptions.
- **Independent answers first, then cross-react.** Never collapse multi-AI rounds into one pass. Each AI answers blind, THEN reads the others and reacts.
- **Don't let any AI's "pick" anchor the others.** Code's recommendations stay in chat to you, never in files cross-react AIs will read.
- **Signature rule.** Every AI signs every response: `-<Name> [r<N>]`. No exceptions.
- **GitHub access asymmetry.** Code commits. Reed reads auto. GPT reads auto. Claude (chat) needs manual uploads. Build prompts knowing each AI's access shape.

---

## Session-close discipline (every session, no exceptions)

Before you stop:

1. **Commit whatever's done.** Even partial work. Push to GitHub.
2. **One-line update somewhere** — SESSION_LOG, ACTIVE_DESK, or just the commit message. Future-you needs to know what happened.
3. **Tell the AI you're closing.** "Wrap session. What's the next step? Where should we pick up?" Save its answer.

This is the cheapest insurance against losing context across sessions. Skip it and pay the rebuild cost next time you sit down.

---

## Energy / timing (often forgotten)

- **Don't make architectural decisions when tired.** They calcify. Caleb specifically: your best decisions come from friction-state (your phrase). Honor that.
- **Don't run multi-AI rounds late.** They produce a lot of reading and you'll skim what matters. Schedule rounds when you can engage.
- **Step away when stuck.** Caleb's lived observation: insight tends to come after the break, not during the grind. Honor that pattern.

---

## When to ask for help vs figure it out

Ask the AI for help when:
- You don't know which option to pick (decision support)
- You don't know what tools exist (research support)
- You're stuck on a specific error after trying for ~15 minutes (debugging support)

Figure it out yourself when:
- The answer is just "I haven't tried yet" — try it first
- You're using "ask AI" as procrastination
- The answer would benefit from your own thinking (architectural choices, naming, scope)

The mistake is reaching for AI on everything. AI atrophies the muscle that catches AI errors.

---

## What I don't have here (yet)

- A formal process for handoffs across multiple projects (one project to another). Right now each project handles its own.
- A clean answer for when LoadBlock should grow ARIA-like governance. Watch for the friction; act when it shows up; not before.
- A pattern for managing 3+ concurrent projects. ARIA + Uncrumple is currently two; adding LoadBlock makes three. The desk/governance overhead per project might compound. Worth tracking.

---

## How to use this file

- Read it when you start a new project (the Day 1 checklist).
- Skim it when you onboard a new AI to ANY project (the "What to tell ANY new AI" section).
- Reference the right table column when you hit a specific friction (the "When you hit friction" table).
- Update it (or have Code update it) when you learn something new about how YOU specifically build.

This is a living document. Add entries when something works. Remove entries when something turns out wrong.

---

## Provenance

- 2026-05-22 — Created in response to Caleb's question *"what are some smart things to do or tell the other projects llms to do, make a log so i can understand and what else?"*
- Pulled from real experience on ARIA, Uncrumple, and LoadBlock prep. Not theoretical.
- Caleb-facing language. Plain English. Reference document, not rules-doc.
