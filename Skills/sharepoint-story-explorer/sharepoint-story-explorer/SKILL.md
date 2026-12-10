---
name: sharepoint-story-explorer
description: Generates a read-only interactive employee story explorer from authorized SharePoint lists, modern pages and document libraries on the current site as one self-contained HTML file. Use when asked for employee stories, career journeys, people spotlights, achievements or SharePoint storytelling.
---

# SharePoint Story Explorer

## Goal

Read authorized employee-story content on the current SharePoint site and create one
snapshot HTML file named `SharePoint-Story-Explorer.html`.

The output contains Gallery, Timeline and Spotlight views. It must contain only real,
authorized source content and must never invent stories or personal details.

## Runtime boundary

- Use only SharePoint capabilities built into Copilot in SharePoint.
- Read lists, modern pages and document libraries within the current site.
- Do not call Microsoft Graph, REST APIs, external systems or MCP tools.
- Do not execute scripts or install packages.
- Do not modify source lists, pages or documents.
- The only permitted writes are the output HTML file and, if missing, the `Reports`
  library required for the output.
- Never bypass permissions or sensitivity restrictions.

## Discovery

1. By default, inspect the current site's accessible lists, published modern pages and
   document libraries.
2. Accept a specific list, page or library URL as a narrower scope.
3. Search metadata and limited previews for employee stories, career journeys,
   achievements, people spotlights, experiences or community/culture content.
4. Exclude drafts, unpublished pages, system lists, administrative libraries,
   unrelated content, private content and inaccessible content.
5. If one source clearly qualifies, proceed. If several qualify, list source type,
   title and URL, then ask the user to choose.
6. If no qualifying story is found, explain which source types were checked and stop.
   Do not generate an empty showcase or substitute fictional stories.

## Extraction

- **Lists:** map fields by meaning; examples include Title, StoryDetails,
  EmployeeName, Category, PublishedDate, Photos and Location.
- **Modern pages:** preserve published-page text, reading order, publication date,
  image information and source URL. Do not treat page web-part body text as a date.
- **Document libraries:** preview relevant Word, PDF or text files using built-in
  document-reading capabilities. Do not treat a modified date as publication date.
- For missing body text, omit the story or report the missing content; do not invent it.
- Retain canonical source URLs for traceability.
- De-duplicate stories using canonical source URL or identity.
- Do not expose unrelated personal information.

## Normalize stories

Build a JSON array named `STORIES` with this shape:

```json
[
  {
    "id": "unique-string",
    "title": "Source title",
    "body": ["Source paragraph"],
    "sourceUrl": "https://tenant.sharepoint.com/sites/example/...",
    "sourceType": "List",
    "author": "",
    "category": "",
    "date": "YYYY-MM-DD",
    "location": "",
    "image": "",
    "summary": "",
    "quote": "",
    "read": 1
  }
]
```

Use exact source text for titles and body paragraphs. Use source names and publication
dates only. Leave missing optional values empty. Quotes must be exact excerpts.
Generated summaries must be disclosed as summaries. Never fabricate fields.

## Generate HTML

1. Open `template.html` in this skill package.
2. Replace the exact placeholder `const STORIES = /*__STORY_DATA__*/ [];` once with
   the complete JSON array serialized by the SharePoint chat.
3. Change no other template code.
4. Do not add external scripts, fonts, images, CSS, analytics or network calls.
5. Do not rewrite or simplify the template.
6. Preserve Gallery search/filter, Timeline sorting, Spotlight navigation, the
   story dialog, mobile layout and keyboard focus behavior.
7. Escape all retrieved text. Remove image URLs that are not authorized or accessible.
   Linked SharePoint images may require authentication.

The HTML is a snapshot. It must not read live SharePoint data or make network requests.
It must work as a standalone downloaded or stored HTML file.

## Save the output

1. By default, save the result to the site's `Reports` library.
2. If the user supplied a location, use it.
3. If `Reports` does not exist and the user has permission, create a document library
   named `Reports` with default settings. Do not create extra columns or ask for setup details.
4. If `Reports` cannot be created or the output cannot be saved, explain why and stop.
   Do not silently save elsewhere.
5. If `SharePoint-Story-Explorer.html` already exists, ask before overwriting it.

## Final response

Reply with:

- The link to the generated HTML file.
- The number of source stories included.
- Source coverage and excluded or unsupported content.
- Missing publication dates and missing image fields.
- Whether summaries were generated.

Also state that this is a snapshot and should be generated again after source content changes.
