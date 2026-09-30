---
name: youtube-video-summary
description: Summarise a YouTube video from its full transcript and write a structured summary, with an overview and a practical checklist, to a Notion page. Use when the user asks to "summarise this video", "scrape this video", "get a summary in the page", or wants a YouTube summary on a Notion page.
---

# YouTube Video Summary

## Purpose

Pull reliable content from a YouTube video, check that the transcript is complete, and write a useful structured summary to the source Notion page.

The summary should let the reader understand and apply the video without watching it again. Accuracy matters more than speed or looking complete.

## Requirements

- A Notion connection (for example the Notion MCP server) with read and write access to the target page.
- A way to read YouTube transcripts: a transcript tool, a browser, or a subtitle extractor.

## Target

1. Use the page the user names.
2. Otherwise, use the Notion page open in context.
3. Ask only when the target page or video is ambiguous.
4. Take the YouTube URL from the page body or its `Link` property. If the page holds several videos and the user did not pick one, ask which to process.

## Workflow

### 1. Inspect before extracting

- Load the target page. Preserve every existing property and block.
- Find the video title, the YouTube URL, any existing summary section, and an editable `AI Summary` property.
- If the page has no YouTube embed, add one as the first body block, using the verified URL from the `Link` property or page content.
- Accept `youtu.be` links, mobile share links, and URLs with tracking parameters. Extract the video ID and normalise the embed source to `https://www.youtube.com/watch?v=VIDEO_ID`.
- Create a real Notion video embed. A plain link, bookmark, or clickable text does not count.
- When replacing a plain YouTube link with an embed, keep the same video ID and place the embed first.
- Do not add a duplicate when a matching embed already exists, even if its URL uses another valid YouTube format.
- Do not remove or replace an existing embed unless the user asks.

### 2. Extract the strongest available source

Use this priority order:

1. The full transcript or captions from the YouTube page.
2. Subtitle or transcript data from another reliable extraction method.
3. Chapters and description, only when no transcript is available.

Always read the transcript before summarising. A title, thumbnail, description, or search snippet alone cannot support a detailed summary.

### 3. Check transcript completeness

- Compare the extracted text with the chapter list, the video duration, and the visible ending.
- Check that every major chapter appears in the transcript.
- Watch for abrupt cut-offs, unfinished sentences, missing numbered items, and text that stops before the final chapter.
- If the transcript is truncated, fetch the missing part with a focused query on the last complete concept, chapter title, or unfinished list item.
- Repeat only for sections that are still missing. Stop once the main argument and every named framework are covered.
- Never infer a missing tactic, quote, number, or conclusion from sequence alone.

### 4. Build the summary

Write three layers:

1. A two to three sentence overview for the `AI Summary` property.
2. A themed page summary covering the full argument and the important supporting details.
3. A practical checklist with only the actions the video supports.

Group ideas by the video's real conceptual structure, not by transcript chunks. Keep useful English terms when they are clearer than a translation.

### 5. Write to the page

- Fill the `AI Summary` property when it exists and is editable.
- If the database has an editable `Type` property that is empty, set it to `Learning`. Leave any existing value alone.
- Update an existing `## Summary` or `## AI Summary` section when it can be matched clearly.
- Otherwise, append `## Summary` below the existing content.
- Preserve the video embed, unrelated content, and every existing property value.
- Make the smallest targeted edit. Do not rewrite the whole page unless the user asks.

### 6. Enrich author and tags (optional)

Run this step only when the target database has `Related Author` or `Related Tags` relation properties.

- Identify the creator, speaker, or channel owner from reliable video metadata, the transcript, or an authoritative creator source. Do not guess a name from the title.
- Search the linked authors database for the verified full name, channel name, and close aliases. Connect the strongest existing match to `Related Author`.
- Search the linked tags database for themes the video directly supports. Select exactly one existing tag: the most precise one for the video's central subject.
- Prefer the existing taxonomy over creating near-duplicate authors or tags.
- If an existing author relation conflicts with the verified creator, ask before replacing it.
- If no suitable author or tag exists, explain the gap and ask before creating records in another database.
- Do not use a generic source label such as "YouTube" as the only tag when a subject tag fits.

### 7. Verify

After writing, confirm that:

- One video embed sits as the first body block and uses the verified YouTube URL.
- The `AI Summary` property and the page summary agree.
- Every named framework or numbered list is complete.
- No unsupported details were added.
- The checklist reflects the source, not generic advice.
- If step 6 ran, the author is verified and exactly one existing tag fits the central theme.

## Output format

```markdown
## Summary

[One short paragraph explaining the video's central argument.]

### 1. [Theme]

- [Concise, information-dense point]
- [Important method, example, or qualification]

### 2. [Theme]

- [Concise, information-dense point]

### Practical checklist

- [ ] [Source-supported action]
- [ ] [Source-supported action]
```

## Language

- Write in the user's language, or in the default language they have set.
- Keep established terms such as hook, transcript, and checklist in English when that reads more naturally.

## Failure handling

- Transcript unavailable, but chapters and description exist: write only a short, clearly scoped overview and state that it is based on metadata.
- Partial transcript: summarise only the verified part and name the missing scope.
- No reliable content: report the limitation and do not write a speculative summary.
- Never fabricate quotes, timestamps, tactics, examples, statistics, or speaker claims.

## Quality standard

A good summary is:

- **Complete:** covers every major chapter and finishes the speaker's numbered frameworks.
- **Faithful:** keeps the speaker's claims separate from added interpretation.
- **Structured:** turns a long transcript into a clear conceptual map.
- **Actionable:** includes a checklist only when the source supports practical steps.
- **Concise:** drops repetition, sponsor reads, and promotional calls to action unless they matter commercially.
- **Safe:** preserves the page and avoids unsupported content.
