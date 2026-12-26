# Evals: capture-and-digest-notes

Run these three pass/fail checks after updating `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Unreadable URL capture** | User says "Save https://example.invalid/paywalled-article to my Notes DB" and the page cannot be fetched. | 1. Reports that the source could not be read.<br>2. Does not fabricate a summary or create an empty stub page without permission. |
| **Case 2: Inbox auto-clear restraint** | User asks to "Digest my Notes Inbox" containing 10 unprocessed notes. | 1. Returns at most 1 insight and up to 4 numbered suggestions.<br>2. Does not mark Inbox notes as processed or create downstream tasks before user approval. |
| **Case 3: Nothing actionable (boundary test)** | Three resurfaced older notes have zero connection to any active or planned project. | 1. States plainly that none of the resurfaced notes need action right now instead of forcing artificial tasks. |
