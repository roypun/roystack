---
name: create-task-in-notion
description: Create verified, non-duplicate tasks in a user's Notion Tasks database using its live schema and native default template. Keeps Do Date (planned work day) separate from Due Date (actual deadline), checks for duplicates before writing, links only verified existing Projects, and reads back both the record and target view. Use when the user asks to "create a task", "add to tasks", "開 task", "加 task", or turn notes or meetings into Notion tasks.
---

# Create Task in Notion

## Purpose

Turn clear commitments from chat, notes, or meetings into clean, non-duplicate tasks inside your Notion Tasks database without inventing deadlines, guessing projects, or breaking template defaults.

## Step 1: Verify Live Schema and Template

1. Inspect the live schema of the user's Notion Tasks database before writing. Never assume property names or status options from memory.
2. Check whether the database has a native default template (for example, `New task`). Apply the native template whenever your Notion connection supports it so relative date rules, default status, and icons run automatically.
3. If your connector does not support native template application, read the live template first to copy its verified defaults and icon, and note that fallback in your report.

## Step 2: Deduplicate Before Creating

Search existing tasks using title keywords, Project, source link, and relevant dates before creating a new row:

- A slight wording difference is not proof of a different task.
- If an existing task already covers the same commitment, report or update that task within the authorised scope instead of creating a duplicate.
- Never mark an existing incomplete task done automatically without explicit confirmation.

## Step 3: Fill Fields Accurately

- **Task title:** Write a concise, verb-first action title (for example, `Send revised project timeline to Alex`). Do not invent commitments that were not requested or supported by the source.
- **Do Date vs Due Date (keep strictly separate):**
  - `Do Date` is when the user plans to work on the task. Keep one single date per task (never a date range).
  - `Due Date` is an actual external deadline. Leave it empty unless a real deadline was confirmed.
  - Never copy one date into the other automatically.
- **Project relation:** Search the user's Projects database and verify the candidate before linking. Link automatically only when one existing Project clearly fits. If none fits or multiple Projects are plausible, leave `Project` empty and ask which existing Project to link. Never create a new Project without confirmation.
- **Defaults:** Retain the template's current defaults (such as status or effort/energy) unless the user's request supports a specific value.

## Step 4: Read Back and Verify Visibility

After creating the task:

1. Read back the saved record to confirm title, status, `Do Date`, `Due Date`, `Project`, icon, and source link.
2. Check visibility in the intended target view (for example, Today / Live Tasks / System view). Creation succeeding does not guarantee the row matches a view's filters. Never manipulate dates or status solely to force a row into a view.
3. Report only what was verified, and flag any unresolved field (such as an unlinked Project).
