# Sample Output: Create Task in Notion

> Note: This is a hypothetical example illustrating how `create-task-in-notion` checks duplicates, separates dates, and verifies the created record.

## User Request

"Add a task to send the revised workshop outline to Jamie by Friday `2026-11-20`. I plan to work on it Wednesday `2026-11-18`."

## Execution Summary

1. Inspected live `Tasks` database schema and native `New task` template (`Status = Pending`, `Energy = Easy`).
2. Searched existing tasks for `workshop outline` and `Jamie`: no matching open task found.
3. Matched one verified active project: `Q4 Team Workshop`.
4. Created task with native template:
   - **Task:** `Send revised workshop outline to Jamie`
   - **Status:** `Pending`
   - **Do Date:** `2026-11-18`
   - **Due Date:** `2026-11-20`
   - **Project:** `Q4 Team Workshop`
5. Read back saved record and verified visibility in `Live Tasks` view.
