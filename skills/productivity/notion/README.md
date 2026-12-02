# notion

Reads and writes Notion pages and databases through the Notion API, using the `ntn` CLI when it is installed and `curl` otherwise. Use it to search, read a page as Markdown, create or patch pages, query a database, upload files, or scaffold a Notion Worker.

## Example prompts

- "Create a Notion page called 'Sprint 42 retro' under my Engineering page with these notes as the body: what went well, what did not, action items."
- "Query my Notion 'Roadmap' database for items where Status is Active, newest first."
- "Read the Notion page 'Onboarding checklist' as Markdown and tell me which steps mention laptop setup."

## Example output

```
$ ntn api v1/search query="Engineering"
  ... {"object": "page", "id": "1f3c9a52-7b1e-4c0d-9a44-2e6d8b1c5f70", ... "Engineering"}

$ ntn api v1/pages \
    parent[page_id]=1f3c9a52-7b1e-4c0d-9a44-2e6d8b1c5f70 \
    properties[title][0][text][content]="Sprint 42 retro" \
    markdown="## What went well

- Checkout redesign shipped two days early

## What did not

- Flaky integration tests blocked three merges

## Action items

- [ ] Quarantine the flaky tests (Sam)
- [ ] Add a release checklist to the wiki (Ines)"
{
  "object": "page",
  "id": "2a7d41e8-93c6-4f5b-8d02-6b9e1f4a7c33",
  "url": "https://www.notion.so/Sprint-42-retro-2a7d41e893c64f5b8d026b9e1f4a7c33",
  ...
}

Created "Sprint 42 retro" under Engineering:
https://www.notion.so/Sprint-42-retro-2a7d41e893c64f5b8d026b9e1f4a7c33
I read it back with `ntn api v1/pages/{page_id}/markdown`: three headings and both to-do items are there.
```

*Illustrative sample, not a recorded run.*

A page must be shared with the integration (page menu, Connect to) before the API can see it, otherwise requests return 404.
