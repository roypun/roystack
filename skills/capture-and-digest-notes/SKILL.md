---
name: capture-and-digest-notes
description: Capture specific insights or source links cleanly into a Notion Notes database, and digest inbox or resurfaced older notes against active Projects so saved knowledge turns into real action with minimal upkeep. Never clears the inbox automatically or creates downstream tasks without approval. Use when the user asks to "save note", "capture this to Notion", "digest my notes", "triage notes inbox", or "resurface old notes".
---

# Capture and Digest Notes in Notion

## Purpose

Keep a Notion Notes database genuinely useful without turning it into a graveyard of unread bookmarks or forcing heavy manual tagging.

## Mode A: Capture a Note

Run when the user explicitly names content, an insight, or a source URL to save.

1. **Scope tightly:** Save only the named output or source. Do not dump unrelated conversation history into the note.
2. **Inspect schema and check duplicates first:** Read the live Notes database schema and search by title or URL before creating a row. Reuse an existing matching note rather than creating a duplicate.
3. **Summarise source links by default:** When capturing a web article, video, or PDF URL, read the source and write a faithful structured summary unless the user explicitly asks for `save-only` or `reference-only`. If the source cannot be read, tell the user instead of creating an empty stub note.
4. **Preserve existing work:** Never overwrite meaningful existing summaries or raw user notes without asking.
5. **Keep metadata lean:** Set only fields supported by the source (such as title, source URL, type, and existing matching tags or project). Ask before creating new tags or projects in another database.
6. **Verify:** Read back the saved note and return its link.

## Mode B: Digest Inbox and Resurface Older Notes

Run on request or during a weekly review to connect saved notes to current work.

1. **Check active context first:** Read `In Progress` and `Planned` Projects (plus relevant open tasks or drafts) so suggestions connect to real priorities and avoid duplicates.
2. **Gather a bounded batch:**
   - Read up to 15 unprocessed Inbox notes (newest first). Never reopen already-processed notes.
   - Optionally select up to 5 older notes per calendar week (aged at least 90 days since capture or last review) to resurface useful ideas. Respect the weekly cap of 5 and never refill the quota on a retry.
3. **Read with purpose:** Check title, source, tags, summary, and project links; open the body only when unclear. Skip unreadable items and disclose any gap.
4. **Return a short, actionable digest:**
   - Lead with **one useful insight** connecting your notes to current work.
   - Propose **up to four numbered concrete suggestions** (a specific task, content idea, experiment, or workflow tweak), each linking the supporting note and naming its destination.
   - Surface an older note only if it is genuinely useful now; say plainly when nothing needs action. Skip routine per-note summaries.
5. **Keep bookkeeping separate from approvals:**
   - Never clear or mark Inbox items as processed merely because you scanned them. Clear named Inbox items only when the user explicitly asks.
   - Wait for the user's numbered approvals before creating any downstream tasks, drafts, or workflow changes.
   - If the database tracks a `Last Reviewed` date on resurfaced older notes, update only `Last Reviewed` to today on older notes actually read during a live review (never during dry runs or read-only previews).
