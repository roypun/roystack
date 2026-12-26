# Changelog

All notable changes to `roystack` are documented in this file.

## 2026-12-26 (v1.0)

- Added three core daily-used Notion × AI Skills with examples and pass/fail evals:
  - `skills/create-task-in-notion/` (native template task creation, deduplication, Do Date vs Due Date separation, view visibility verification)
  - `skills/capture-and-digest-notes/` (source-summarising note capture, Inbox triage, and 90-day note resurfacing without auto-clearing)
  - `skills/source-backed-research/` (primary-source decision research with fact/interpretation/uncertainty separation and optional Notion save)
- Added `PRINCIPLES.md` documenting the real operating principles behind `roystack` (crediting Lauren Tan's `pstack` for the five principles adopted into Roy's Soul).
- Updated `README.md` with the complete 8-skill Notion × AI operating loop.

## 2026-12-26 (v0.4)

- Refocused `roystack` tightly around the four-stage Notion × AI operating loop (Design -> Capture -> Review -> Evolve) with 5 cohesive Skills, 1 no-code AI Evals template, and 6 checklists.
- Split writing-focused `hk-cantonese-unslop` and `personal-voice-profile-starter.md` into their own dedicated standalone repository (`roypun/hk-cantonese-unslop`).

## 2026-12-26 (v0.3.1)

- Reframed `README.md` onboarding to align with Roy's Notion-first Context Layer methodology: saving to Notion as the single source of truth is now Path 1, local `npx skills add` is Path 2 for coding-agent users, plus an explicit single-source-of-truth warning against editing both copies.

## 2026-12-26 (v0.3)

- Added `evals/checks.md` for `meeting-review-to-notion`, `evidence-weekly-review`, and `youtube-video-summary` (100% of Skills now include pass/fail evals).
- Added `templates/personal-voice-profile-starter.md` (blank Personal Voice Profile template pairing with `hk-cantonese-unslop`).
- Added `resources/notion-homepage-audit-checklist.md` (companion checklist for Notion Home, Default Page, and Custom Dashboard).
- Added `assets/hk-cantonese-unslop-demo.png` visual Before/After comparison card to `README.md`.
- Upgraded `README.md` with zero-terminal usage instructions, per-skill Chinese trigger examples, and single-skill CLI install (`--skill`).
- Verified `npx skills add roypun/roystack --list` discovers all 6 skills cleanly; removed empty `.gitkeep` placeholders.

## 2026-12-26 (v0.2)

- Added five new public AI Agent Skills with references, examples, and pass/fail evals:
  - `skills/hk-cantonese-unslop/` (Hong Kong Traditional Chinese and Cantonese AI decontamination and orthography)
  - `skills/notion-workspace-architect/` (FLOW Notion workspace design and audit)
  - `skills/skill-auditor/` (AI skill slimming and six-month durability review)
  - `skills/meeting-review-to-notion/` (post-meeting Notion tidying and action extraction without duplicate summaries)
  - `skills/evidence-weekly-review/` (read-only evidence-based morning brief and weekly review)
- Added three companion resources linked to `roypun.com` guides:
  - `resources/notion-workflow-mapping-sheet.md`
  - `resources/notion-structure-decision-tree.md`
  - `resources/multi-agent-notion-context-checklist.md`
- Renamed repository from `roy-toolkit` to `roystack` under `github.com/roypun`.

## 2026-12-26 (v0.1)

- Added `resources/ai-adoption-triangle-checklist.md` companion worksheet for the Data, Workflow, AI adoption framework.
- Added `resources/ai-collaboration-readiness-checklist.md` companion 10-question checklist for team workspaces.
- Added `templates/ai-evals-no-code-sheet.md` companion no-code AI Evals test table and rule builder.
- Added `skills/youtube-video-summary/examples/sample-output.md` to illustrate expected Notion page output and verification checks.
- Added `PUBLISHING_CHECKLIST.md` and `assets/social-preview.png`.
- Upgraded `README.md` with quick-start installation steps and full resource tables.

## 2026-09-30

- Added `skills/youtube-video-summary/SKILL.md`.
- Created initial repository structure with `skills/`, `templates/`, `resources/`, and MIT `LICENSE`.
