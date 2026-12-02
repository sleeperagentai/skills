# nano-pdf

Edits text in a PDF page from a plain-English instruction, using the `nano-pdf` CLI. Reach for it to fix a typo, change a title or update a date without the original source file.

## Example prompts

- "In deck.pdf, change the title on page 1 to 'Q3 Results' and fix the typo in the subtitle."
- "Update the date on page 3 of report.pdf from January to February 2026."
- "On page 2 of contract.pdf, change the client name from 'Acme Corp' to 'Acme Industries'."

## Example output

```
$ nano-pdf edit deck.pdf 1 "Change the title to 'Q3 Results' and fix the typo in the subtitle"
  ... edited PDF written

Page 1 of the edited PDF now reads:
  Title:    Q3 Results
  Subtitle: Quarterly performance summary   (was "Quaterly performance sumary")

I opened the result to check it: the edit landed on the first page, the other
pages are unchanged, and the file is about the same size as before.

Note: some nano-pdf versions count pages from 0. If an edit ever lands on the
wrong page, I retry with the page number shifted by one.
```

*Illustrative sample, not a recorded run.*

The CLI calls an LLM, so it needs an API key configured (see `nano-pdf --help`). It suits text changes, not layout rework.
