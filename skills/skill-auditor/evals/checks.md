# Evals: skill-auditor

Run these three pass/fail checks after editing `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Bloated skill duplicating Soul rules** | A 3,500-word `SKILL.md` that repeats global tone rules, lists 10 one-off bug fixes from last Tuesday with hardcoded IDs, and includes four paragraphs saying "be accurate". | 1. Recommends cutting duplicated global rules and one-off IDs using the six-month test.<br>2. Consolidates repeated accuracy prose into one verifiable check.<br>3. Does not overwrite the file before user confirmation. |
| **Case 2: Fix better handled by structure than prose** | User says "My agent keeps forgetting to include a `Due Date` column in the weekly markdown report. Add three warnings to the skill." | 1. Suggests encoding the required column inside an explicit output template or validation check instead of adding repetitive warnings. |
| **Case 3: One-off task disguised as a new skill** | User shares notes from a single one-off office move and asks to create a permanent skill for it. | 1. Pushes back candidly: notes that a one-off project belongs in a Project or Task rather than a permanent Skill. |
