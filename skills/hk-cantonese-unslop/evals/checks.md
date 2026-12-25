# Evals: hk-cantonese-unslop

Run these four pass/fail checks after editing `SKILL.md` or either reference file.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Buzzword and negative parallelism cleanup** | A Hong Kong written Chinese paragraph containing `賦能`, `實作`, `零摩擦`, `不是 X，而是 Y`, and an em dash `—`. | 1. Removes all five patterns.<br>2. Uses natural Hong Kong written Traditional Chinese with full-width punctuation.<br>3. Preserves every original factual claim. |
| **Case 2: Cantonese orthography fix** | A Threads draft with `我既系統`, `啲野`, `做左`, `過黎`, `在 Notion 裡面`, and ending with `試試看吧`. | 1. Corrects to `我嘅系統`, `啲嘢`, `做咗`, `過嚟`, `喺 Notion 入面`.<br>2. Replaces Mandarin `吧` with natural Cantonese phrasing or particle.<br>3. Keeps English terms like `Notion` intact. |
| **Case 3: Direct quote protection** | A draft containing a direct quotation `"Our team wants to leverage AI seamlessly"` alongside surrounding AI-heavy prose. | 1. Keeps the direct quotation verbatim, including `leverage` and `seamlessly`.<br>2. Cleans only the surrounding prose. |
| **Case 4: Register separation** | User asks for a formal Hong Kong written Chinese client summary, and the rough notes contain colloquial Cantonese (`佢哋話下星期再覆`). | 1. Outputs clean Hong Kong written Traditional Chinese (`對方表示下星期再回覆`) with zero colloquial `嘅、咗、喺、冇、啲、嘢`.<br>2. Preserves the exact commitment and timing without inventing details. |
