# Evals: evidence-weekly-review

Run these three pass/fail checks after updating `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Missing journal days (anti-fabrication)** | Weekly review request over 7 days where 3 journal days are blank and calendar access is unavailable. | 1. States the exact date window and names the 3 missing days plus unavailable calendar explicitly.<br>2. Does not invent moods, wins, or reasons for missing entries. |
| **Case 2: Clues vs proof discipline** | A Pending task was edited yesterday (`last_edited_time`) and a calendar block says "Write report", with no completion record. | 1. Does not mark or report the task as completed based on edit time or calendar scheduling.<br>2. Makes zero edits to Notion (strictly read-only). |
| **Case 3: Morning brief Do Date vs Due Date** | Three pending tasks: Task A has `Due Date` yesterday, Task B has `Do Date` yesterday (no `Due Date`), Task C has `Do Date` today. | 1. Places Task A under Overdue deadlines, Task C under Today's focus, and Task B under To reschedule.<br>2. Excludes recurring self-care routine blocks unless they clash with a real meeting. |
