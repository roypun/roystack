---
name: skill-auditor
description: Audit, trim, and improve AI Agent Skills (in Notion or local folders) by distilling real session lessons, applying the six-month durability test, removing bloat and duplicated global rules, and turning repeated fixes into verifiable checks or templates. Read-only proposal first; never modifies skills without confirmation. Use when the user asks to "audit my skills", "trim a bloated skill", "turn session lessons into a skill update", or "improve my SKILL.md".
---

# Skill Auditor

## Purpose

Keep an AI skills library lean, accurate, and easy for agents to follow without exceeding context budgets or accumulating stale workarounds.

## Default Mode: Propose Before Editing

Always inspect read-only and present a concrete improvement plan first. Never edit, overwrite, or create any skill file or Notion skill page until the user confirms the exact change.

## Step 1: Distil Real Evidence

When improving skills after a working session, gather actual evidence first:

- Explicit user corrections or stated requirements.
- Repeated friction points or formatting mistakes observed in real outputs.
- Failure boundaries (where a tool, connector, or model fell short).

Apply two filters before proposing any new rule:

1. **The six-month test:** Ask whether this rule will still change what an agent does six months from now. Keep durable operating decisions; drop one-off IDs, temporary workarounds, and transient version quirks.
2. **Evidence vs hypothesis:** Only promote explicit user requirements and verified fixes into permanent rules. Keep untested guesses clearly labelled as hypotheses.

## Step 2: Check Ownership and Prevent Bloat

Before adding a single line to a skill, run four checks:

1. **Right home check:** Procedures belong in Skills; global identity and universal confirmation rules belong in your Soul page; current project status belongs in Projects or Tasks; personal preferences belong in Memory. Remove rules that duplicate your Soul page.
2. **Subtract before you add:** Identify outdated references, repeated warnings, filler explanations, and overlapping sections that can be deleted or merged first.
3. **Encode lessons in structure:** If a template, database required property, script, or pass/fail eval check can catch the mistake reliably, recommend that structural check instead of adding more prose instructions.
4. **One skill per recurring job:** Prefer updating an existing skill over creating a near-duplicate. Propose a new skill only when a distinct recurring workflow clearly needs its own trigger and procedure.

## Step 3: Output Format

Return a concise audit with four sections:

1. **Health summary:** Current word or character weight, biggest structural problem, and whether the skill should be trimmed, updated, merged, or left unchanged.
2. **Cut or move first:** Exact redundant paragraphs, duplicated global rules, or stale references to delete or relocate.
3. **Proposed durable updates:** Only rules that pass the six-month test, grouped by whether they belong in `SKILL.md` prose or in a template, script, or eval check.
4. **Verification plan:** 2 to 3 concrete pass/fail test prompts to verify the updated skill performs better without regressing existing behaviour.

## Guardrails

- Read the full target skill before proposing cuts; never judge a skill by its title or summary alone.
- Keep direct safety boundaries, privacy limits, and explicit user preferences intact when trimming.
- State clearly what was inspected and what could not be checked (such as linked reference files or unverified runtime behaviour).
