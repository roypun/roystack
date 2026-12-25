# Sample Blueprint Review: Freelance Studio Workspace

> Note: This is a hypothetical example created to illustrate how `notion-workspace-architect` outputs a Blueprint review.

## User Request

"I have four separate Notion databases for YouTube Notes, Book Notes, Course Notes, and Podcast Notes. I never look back at them and my Home dashboard feels overwhelming. Can you help redesign it?"

## Blueprint Output

### 1. Current state and key bottleneck

Splitting learning notes by medium forces four separate searches whenever you look up one topic, and displaying four full tables on the Home page turns the dashboard into an archive instead of a decision screen.

### 2. Proposed architecture (FLOW)

- **Workflow:** Capture a note quickly -> tag one primary topic -> resurface during weekly review or project research.
- **Data:** Consolidate into one `Notes` database with four core properties: `Name` (title), `Source Type` (select: Video, Book, Course, Podcast, Article), `Topic` (multi-select), and `Captured Date` (date). Keep an optional `Related Project` relation only if you already maintain a `Projects` database.
- **Views:**
  - On `Home`: one List view named `Recent Captures` filtered to the last 7 days, capped cleanly to avoid scrolling fatigue.
  - On a dedicated `Knowledge Hub` page: one Table view grouped by `Topic` and one Gallery or List view filtered by `Source Type`.
- **Visual clarity:** Move the full archive off `Home` into `Knowledge Hub`; create one default database template with `Key Takeaways` and `Actionable Ideas` headings.

### 3. What to remove or keep simple

- Skip building a separate `Topics` database until you need rich topic hub pages; start with a `Topic` multi-select property.
- Skip adding rating stars, word counts, and read-time properties until you have used the unified database for at least four weeks.

### 4. Risks and permissions check

- Keep private personal reflections out of `Notes` if you plan to share topic views with clients later, because linked views inherit the source database's sharing permissions.
- Migration of existing rows should be done in small batches and verified before archiving the four legacy databases.
