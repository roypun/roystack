---
name: evidence-weekly-review
description: Run an evidence-based weekly review or daily morning brief from a user's real Notion databases (Tasks, Journal, Projects, Meetings, Notes) and calendar. Strictly read-only, separates planned dates from actual deadlines, never treats scheduled events or edit timestamps as proof of completion, and discloses missing data honestly instead of writing generic filler. Use when the user asks for a "weekly review", "morning brief", "review my week from Notion", or "what should I focus on today".
---

# Evidence-Based Weekly Review & Morning Brief

## Purpose

Help you reflect on a real week or plan your day using verified records from Notion and your calendar, rather than guesswork, stale plans, or generic productivity clichés.

## Default Mode: Strictly Read-Only

Change nothing, reschedule nothing, and send nothing externally during a review or brief. Present findings and recommendations first; make edits only if the user asks afterwards.

## Core Evidence Rules

1. **Verify live schemas first:** Inspect the user's actual Notion database properties before querying. Use only fields that genuinely exist.
2. **State exact time boundaries:** Define the exact local timezone and date window up front (for example, rolling 7 days up to today, noting today is partial; or a completed Sunday-to-Saturday week).
3. **Separate clues from proof:**
   - A calendar block proves something was scheduled, not that it happened.
   - A page's `last_edited_time` is a clue, not proof a task was finished.
   - A draft status is not proof something was published.
4. **Separate Do Date from Due Date:** Treat `Do Date` as when work was planned and `Due Date` as a real external deadline. Never conflate them.
5. **Disclose gaps honestly:** If three days of journal entries are empty or a calendar could not be read, say so in one sentence and skip missing days without inventing stories.

## Mode A: Morning Brief

When asked for a daily or morning brief, read today's calendar and pending Notion tasks, then output in this priority order (omitting empty sections):

1. **Today's schedule:** Real meetings, appointments, and one-off events only (skip recurring self-care or habit blocks unless they clash with a meeting). Flag overlaps and tight transitions.
2. **Decisions needed:** Pending items explicitly waiting on your review or approval, with links and any deadlines.
3. **Overdue deadlines:** Pending tasks whose actual `Due Date` is before today.
4. **Today's focus:** Tasks planned for today (`Do Date`) or due today (`Due Date`), clearly distinguishing real deadlines.
5. **To reschedule:** Tasks whose `Do Date` passed earlier without completion (recommend reviewing rather than auto-moving).

## Mode B: Weekly Review

When asked for a weekly review, read available Journal entries, completed and pending Tasks, active Projects, Meetings, and new Notes within the period, then output:

1. **Period and coverage:** Exact date window and which databases were inspected (plus any missing sources or quiet days).
2. **What actually moved:** Concrete completed outcomes and meaningful progress, grouped by theme or project rather than a raw dump of every minor checkbox.
3. **Gaps and patterns (evidence-backed only):** Where stated priorities diverged from actual time and action, named only when supported by this week's entries.
4. **Carry-forward decisions (maximum 3):** The few concrete choices, reschedules, or simplifications that will matter most in the coming week.

## Guardrails

- Never invent moods, wins, reasons for delay, or completed work not present in the source records.
- Skip generic motivational closers or psychological labels unsupported by the week's evidence.
- Exclude sensitive databases (such as personal finances) unless the user explicitly asks to include them.
