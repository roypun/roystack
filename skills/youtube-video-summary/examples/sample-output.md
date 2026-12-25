# Sample Output: YouTube Video Summary

> Note: This is a hypothetical example created to illustrate the output structure of `youtube-video-summary`. It does not quote a real video.

## Example Input

- **Notion page:** `Weekly Knowledge Capture / Workflow Design Notes`
- **Page `Link` property:** `https://youtu.be/EXAMPLE1234?si=tracking`
- **User prompt:** `Please summarise this video on the open Notion page.`

## Expected Page Updates

1. First body block: native Notion video embed normalised to `https://www.youtube.com/watch?v=EXAMPLE1234`.
2. `AI Summary` property:

> This talk walks through a three-step approach to documenting team workflows before introducing automation. The speaker argues that clarifying data ownership and handoff points first prevents recurring rework, then shows how to test one small automated step with human review.

3. `Type` property (if empty and editable): set to `Learning`.
4. Body section appended or updated cleanly:

```markdown
## Summary

Documenting where source data lives and who owns each handoff matters more than picking an automation tool early. The speaker breaks the rollout into three stages: centralising the source of truth, mapping the current manual path, and testing a single narrow step with explicit review rules.

### 1. Establish one source of truth

- Choose one database or document as the confirmed record for each recurring process.
- Replace duplicate copies in chat threads or personal folders with links back to the confirmed record.

### 2. Map the manual handoff first

- Write down the trigger, the person responsible, and the next recipient based on the last real run rather than an ideal diagram.
- Flag any step where no single person owns the final check.

### 3. Pilot one narrow step

- Pick one frequent task with clear completion criteria instead of redesigning the entire operation at once.
- Keep human sign-off on external messages, financial figures, and personal data.

### Practical checklist

- [ ] Name one confirmed location for the workflow's source records.
- [ ] Document the trigger, owner, and handoff for the last completed run.
- [ ] Select one repeatable step to test first and assign a reviewer.
```

## Verification Checks

- [ ] One YouTube video embed appears at the top of the page with a normalised URL.
- [ ] Existing page notes and properties were preserved.
- [ ] `AI Summary` property agrees with the `## Summary` section.
- [ ] No claims, numbers, or quotes outside the verified transcript were added.
- [ ] Every item in `Practical checklist` maps directly to the video content.
