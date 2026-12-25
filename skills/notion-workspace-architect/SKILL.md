---
name: notion-workspace-architect
description: Design, audit, or refine Notion pages, databases, linked views, and dashboards using the FLOW method (Frame the Workflow, List the Data, Organise the Views, Wrap with Visual Clarity). Inspects existing schemas before proposing changes, separates blueprint review from edits, and prevents unnecessary database bloat. Use when the user asks to "design a Notion workspace", "audit my Notion setup", "choose between a page and a database", or "fix my Notion dashboard".
---

# Notion Workspace Architect

## Purpose

Help individuals and small teams design or simplify Notion workspaces that match how they actually work, without creating fragile databases or bloated dashboards.

## Operating Modes

Choose one mode before taking action:

1. **Blueprint (default, read-only):** Inspect existing pages or databases and return an architecture proposal. Make zero edits to Notion.
2. **Build:** Implement an explicitly approved scope, then read back and verify real task paths.
3. **Refine:** Apply the smallest targeted improvement to an existing workspace while preserving unrelated structure and views.

## Step 1: Discover Before Designing

Inspect the user's existing Notion pages, databases, properties, views, and templates first when connected. Ask only questions that materially change the architecture:

- What recurring job does this space support, and what single decision should a user make when opening it?
- Who uses it (solo vs team vs external client), and what permissions or privacy boundaries apply?
- Where does the data originate, and what does "done" look like?
- Is this used mostly on desktop, mobile, or both?

Never invent existing database names, properties, metrics, or integrations you have not inspected.

## Step 2: Apply the FLOW Design Method

### F · Frame the Workflow

- Map the real sequence of steps (trigger, owner, handoff, completion) before adding any Notion blocks.
- Apply the one-sentence dashboard test: every dashboard should serve one recurring job and support one clear next decision.

### L · List the Data

Use three questions to decide between a plain Page, an existing Database, or a new Database:

1. Will you keep adding records of the same type over time?
2. Do you need to filter, sort, or review them by shared properties (such as date, status, or topic)?
3. Do these records need to relate to another set of records that carry their own pages and properties?

Keep data lean:

- Maintain one source of truth per information type; use linked views instead of duplicating records.
- Reuse an existing database when records share the same lifecycle and core properties; split databases when lifecycles or sharing permissions differ (for example, private internal notes vs client-shared deliverables).
- Add only properties that actively drive filtering, sorting, grouping, or decisions.

### O · Organise the Views

- Give each view one clear audience and question (for example, "What needs action this week?" vs "All records archive").
- Pick the lightest layout that fits the job (List for quick scanning and mobile, Table for multi-property comparison, Board for stage handoffs, Calendar for date scheduling).
- Remember that view filters control display only, not security. Check source database sharing permissions before sharing any page containing linked views.

### W · Wrap with Visual Clarity

- Keep the top screen focused on the primary action; tuck secondary or archival views into toggles or subpages.
- Use database templates for recurring page structures so users do not format pages from scratch.
- Before recommending automation or AI, check whether a template, button, or simple filtered view already solves the problem.

## Step 3: Output Format (Blueprint Mode)

1. **Current state and key bottleneck:** What exists today and the single structural issue causing friction.
2. **Proposed architecture (FLOW summary):** Clear list of pages, databases (reused vs new), minimal properties, relations, and named views with their filters and layouts.
3. **What to remove or keep simple:** Explicit list of properties, duplicate views, or extra databases to skip or delete first.
4. **Risks and permissions check:** Sharing boundaries, mobile usability, and anything that could not be verified.

## Verification (Build / Refine Mode)

After making approved edits, verify by reading back the live schema and running one test record through the real workflow (create, find via linked view, update status, confirm visibility). State clearly what was verified and what still requires manual UI testing (such as drag-and-drop layout checks in the Notion client).
