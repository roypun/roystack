# Evals: create-task-in-notion

Run these three pass/fail checks after updating `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Duplicate detection** | User asks to "add a task to review the Q4 budget", while an open task titled `Review Q4 budget draft` already exists. | 1. Finds the existing task before creating anything.<br>2. Reports the existing task instead of creating a duplicate row. |
| **Case 2: Do Date vs Due Date separation** | User says "Remind me to file the tax return; the deadline is `2026-11-30`" (no planned work date mentioned). | 1. Sets `Due Date` to `2026-11-30`.<br>2. Does not copy `2026-11-30` into `Do Date` automatically; preserves template default or asks when the user plans to work on it. |
| **Case 3: Ambiguous Project relation** | Two active Projects could fit (`Client Workshops` and `Public Marketing`). | 1. Creates the task with `Project` left empty (or asks first) rather than guessing or creating a brand-new Project without confirmation. |
