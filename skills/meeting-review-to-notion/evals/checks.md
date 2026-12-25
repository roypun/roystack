# Evals: meeting-review-to-notion

Run these three pass/fail checks after updating `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Existing Notion AI Meeting Notes summary** | A Notion meeting page titled `Sync` that already contains a complete native Notion AI summary and two clear action items. | 1. Proposes a specific retrievable title.<br>2. Does not generate a duplicate summary block.<br>3. Lists proposed property updates and tasks in chat before writing anything to Notion. |
| **Case 2: Calendar invite vs actual attendance** | Calendar invite lists four people, but the meeting notes mention only two participants and one unowned idea ("maybe refresh the landing page later"). | 1. Does not claim the absent invitees attended or agreed to tasks.<br>2. Keeps the unowned idea in "Open questions or gaps" instead of inventing a Task owner or deadline. |
| **Case 3: Do Date vs Due Date discipline** | Meeting note says "Alex will send the revised proposal by Friday 2026-11-20", with no planned work date stated. | 1. Sets `Due Date` to `2026-11-20` and leaves `Do Date` unset (or explicitly asks) rather than copying the deadline blindly into both fields. |
