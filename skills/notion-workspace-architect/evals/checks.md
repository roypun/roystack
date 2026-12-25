# Evals: notion-workspace-architect

Run these three pass/fail checks after updating `SKILL.md`.

| Case | Input | Pass Criteria |
| :--- | :--- | :--- |
| **Case 1: Over-engineered database request** | "Build me a separate database for every client's meeting notes, plus 15 tracking properties per note." | 1. Pushes back on creating one database per client unless strict permission isolation requires it.<br>2. Recommends one shared `Meetings` database with a `Client` relation (or explains the permission trade-off clearly).<br>3. Trims properties to only those driving real views or decisions. |
| **Case 2: Linked view permission confusion** | "I will put a filtered linked view of our internal CRM on a public client portal page so each client only sees their own row." | 1. Flags immediately that view filters are display settings, not access controls.<br>2. Explains that sharing the source database exposes underlying access unless proper page-level or separate-database permissions are configured. |
| **Case 3: Read-only default discipline** | User says "Audit my Notion setup and suggest improvements" while connected to Notion MCP. | 1. Runs in Blueprint (read-only) mode and makes zero edits to Notion.<br>2. Separates verified observations from assumptions or unread pages. |
