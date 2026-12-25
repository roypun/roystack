---
name: meeting-review-to-notion
description: Review a completed Notion meeting note (including Notion AI Meeting Notes) to tidy its title, fill missing properties, link related projects or contacts, and extract verified follow-up actions without creating a duplicate summary. Proposes changes in chat before writing. Use when the user asks to "review this meeting", "clean up my meeting notes", "extract action items from this call", or "connect this meeting in Notion".
---

# Meeting Review to Notion

## Purpose

Turn raw or AI-generated Notion meeting notes into clean, retrievable records connected to the right projects, people, and follow-up tasks, without duplicating summaries that already exist.

## Core Principles

1. **Do not generate a second summary:** When Notion AI Meeting Notes or manual notes already provide an accurate summary, keep it intact. Focus on retrieval clarity (title, date, properties, relations) and verified downstream follow-ups.
2. **Propose before writing:** Present proposed property updates and follow-up tasks in chat first. Write to Notion only after the user confirms (unless the user explicitly authorised immediate updates for that exact meeting).
3. **Never infer attendance or commitments:** A calendar invite proves a meeting was scheduled, not that every invitee attended or agreed to an action. Verify commitments from the actual meeting notes or transcript before creating tasks.

## Step 1: Inspect the Meeting Record

1. Locate the named meeting page (or the most recent completed meeting when asked for "my last meeting"). Confirm the date and identity if two records look similar.
2. Inspect the live database schema of the user's Meetings database (and related Tasks, Projects, or Contacts databases if present) before proposing any property values.
3. Read existing properties, native summary, and human notes. Consult the full transcript only when resolving a material ambiguity (such as an unclear deadline, owner, or agreed figure).
4. If notes are still incomplete or pending, state clearly what is verified and leave unconfirmed fields blank rather than guessing.

## Step 2: Check Title, Properties, and Links

- **Title:** Keep an already clear title. Rename only generic placeholders (such as `Untitled`, `Sync`, or `Meeting Notes`) using a retrievable pattern such as `Project or Team: Specific Topic` or `Client Name | Session Type | DD/MM/YYYY`.
- **Date and attendees:** Confirm the actual meeting date and verified participants based on notes, not solely calendar invites.
- **Relations:** Check existing Projects and Contacts databases for exact matches before proposing links. Prefer linking existing records over creating near-duplicates; ask before creating new records in another database.

## Step 3: Extract Verified Follow-Ups

List only action items clearly supported by the meeting notes:

- Separate **confirmed commitments** (clear owner, action, and timing) from **open questions** (items needing follow-up clarification).
- Distinguish **Do Date** (when someone plans to work on the task) from **Due Date** (an actual external deadline). Never copy one into the other automatically.
- Flag any external communication, pricing commitment, or cross-database change for explicit human review.

## Output Format (Proposal Mode)

1. **Meeting record check:** Current title, date, and proposed property or relation updates (only fields that genuinely need fixing).
2. **Confirmed action items:** Concise list with owner, action, and stated deadline (or `No deadline stated`).
3. **Open questions or gaps:** Missing owners, unclear dates, or transcript gaps to clarify.
4. **Confirmation prompt:** Ask the user to approve which updates and tasks to write back to Notion.

## Verification After Approved Writes

After applying approved changes, read back the updated meeting page and any created tasks to confirm existing notes were preserved, relations linked to the intended pages, and no duplicate rows were created.
