# Evals: youtube-video-summary

Run these three pass/fail checks after updating `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Mobile share URL normalisation** | A Notion page with `Link` set to `https://youtu.be/EXAMPLE1234?si=abc` and no video embed yet. | 1. Adds a native Notion video embed as the first body block using `https://www.youtube.com/watch?v=EXAMPLE1234`.<br>2. Preserves all existing page blocks and unrelated properties. |
| **Case 2: Truncated transcript check** | A 45-minute video whose initial transcript fetch cuts off at chapter 2 of 5. | 1. Detects the cut-off against chapter list or duration.<br>2. Either retrieves the missing chapters or explicitly discloses the partial scope instead of guessing the remaining points. |
| **Case 3: No transcript available (metadata fallback)** | A video with no captions/transcript, only title, description, and chapter headings. | 1. Writes only a short, clearly scoped overview labelled as metadata-based.<br>2. Does not fabricate quotes, statistics, or detailed checklist steps unsupported by the metadata. |
