# Markdown workflow — checkbox write-back and previewing

This file documents what we learned about getting markdown task list checkboxes (`- [ ]` → `- [x]`) to actually write back to the source file on disk, not just toggle visually. Useful for the ACTIVE_DESK DONE-cycle workflow.

Source: GPT analysis 2026-05-20 plus our own empirical test.

---

## The short version

| Surface | Click write-back? | Notes |
|---|---|---|
| **MPE "Open in Browser"** | ❌ No | Renders HTML in browser; click toggles browser DOM only. Source file unchanged. |
| **MPE preview tab in VS Code** | ❌ No (per GPT) / ⚠️ Maybe in split-view | GPT's theory says no. Caleb's empirical test in split-view (editor + MPE preview + Ctrl+S) DID write back. Probably the built-in preview was active, not MPE. |
| **VS Code built-in preview** + MAIO | ✅ Yes | Click toggles, Ctrl+S saves. |
| **Editor source view** + MAIO | ✅ Yes | Click directly on `[ ]` character toggles. Or use command: `Markdown All in One: Toggle Task List`. |
| **Obsidian Live Preview / Reading View** | ✅ Yes (designed for this) | If you point the vault at the repo folder, opening the same file in Obsidian and clicking the checkbox writes back to disk. VS Code will see the change. |

## The mechanic underneath

When you click a checkbox in a working preview, it calls the same underlying command as **`Markdown All in One: Toggle Task List`** in VS Code's command palette. That command:

1. Locates the `- [ ]` / `- [x]` token in the source
2. Toggles it
3. Updates the editor buffer
4. Save (Ctrl+S or auto-save) writes to disk

So the failure mode for non-writing previews is they render HTML without that toggle wired to the source. MPE's browser export is pure HTML — no path back.

## Recommended workflows (pick one)

### Workflow A — split-view in VS Code (what Caleb uses)

1. Open the .md file in editor (left pane).
2. Open built-in markdown preview in split (right pane): `Ctrl+Shift+P` → "Markdown: Open Preview to the Side" (NOT "Open Preview Enhanced").
3. With Markdown All in One installed, click checkboxes in the preview.
4. `Ctrl+S` to save.
5. File on disk updates.

**Caleb-verified working 2026-05-20.** First test case: Cluster C DONE entry checkbox.

### Workflow B — Obsidian as secondary surface

1. Install Obsidian (`obsidian.md`).
2. Open the **repo folder as the vault** (don't create a separate vault elsewhere — same files, one source of truth).
3. Open `docs/aria/live/ACTIVE_DESK.md` in Obsidian.
4. Use Live Preview or Reading View.
5. Click checkboxes — writes back to the same file.
6. VS Code, the trio, GitHub all see the change because it's the same .md file.

**Use case:** if VS Code preview workflow becomes flaky, or if you want a nicer reading surface for non-code stuff. The same files; different editor.

### Workflow C — command palette fallback

If clicking ever fails:

1. Put cursor on the line in the editor.
2. `Ctrl+Shift+P` → search "Markdown All in One: Toggle Task List".
3. Press Enter.
4. Save.

Same result, just less elegant.

## Extensions needed

| Extension | Purpose |
|---|---|
| **Markdown Preview Enhanced** by shd101wyy | Pretty rendering, mermaid diagrams, side-by-side preview. NOT for checkbox write-back. |
| **Markdown All in One** by yzhang (Yu Zhang) | Task list toggle command, source-view editing helpers. THIS is what makes checkboxes write back. |

Both can be installed together — they complement.

## What does NOT work

- MPE's "Open in Browser" → browser-only, no file write-back.
- VS Code's built-in preview WITHOUT MAIO installed → visual only.
- Right-click → "Open Preview" in some contexts may launch MPE which won't write back.

If checkbox click toggles in preview but `git diff` shows no change, you're in a no-write-back render path.

## How to verify a checkbox actually wrote back

After clicking + saving, in the integrated terminal:

```
git diff docs/aria/live/ACTIVE_DESK.md
```

If you see:

```
- - [ ] Some entry
+ - [x] Some entry
```

…then write-back worked. If `git diff` is empty, the file didn't change.

## Why this matters for ARIA

The DONE-cycle mechanic in ACTIVE_DESK.md depends on Code being able to detect `[x]` in the file. If preview clicks don't write back, the verbal-ack fallback (`"ack [name]"` to Code) keeps the workflow functional. But checkbox-driven is faster when it works.

---

## Provenance

- 2026-05-20 — Created after MPE browser-checkbox investigation. GPT analysis (Markdown Preview Enhanced is for rendering, not editing; Obsidian recommended as the clean alternative) plus empirical test (Caleb's split-view workflow wrote back successfully). The simpler/canonical version of "click-to-toggle" lives in MAIO; understanding which surface invokes that command is what determines whether a workflow works.
