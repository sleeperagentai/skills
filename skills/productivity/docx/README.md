# docx

Creates, reads, edits and templates Word `.docx` files with small python-docx command-line scripts. It also lists, accepts or rejects tracked changes, manages comments, and health-checks a file that will not open.

## Example prompts

- "Create an offer letter template as a Word file with {{placeholders}} for name, role, start date, salary and location, then fill it in for Priya Nair, Senior Firmware Engineer."
- "Accept all the tracked changes in contract-v3.docx and list the reviewer comments that are still open."
- "In handbook.docx replace every 'Acme Corp' with 'Acme Industries', including headers and footers, and keep the formatting."

## Example output

```
$ python scripts/docx_create.py spec.json offer-template.docx
{"ok": true, "output": "offer-template.docx", "blocks": 5}

$ python scripts/docx_template.py offer-template.docx values.json offer-priya.docx --strict
{"ok": true, "output": "offer-priya.docx", "filled": {"candidate_name": 1, "role": 1,
 "start_date": 1, "reply_by": 1, "salary": 1, "location": 1}, "unfilled_tokens": []}

$ python scripts/docx_read.py offer-priya.docx --text      # "body" shown, rest trimmed
[
  "Offer of Employment",
  "Dear Priya Nair,",
  "We are pleased to offer you the role of Senior Firmware Engineer, starting on 12 January 2027.",
  "Please reply by 18 December 2026 to accept."
]

$ python scripts/docx_validate.py offer-priya.docx
{"ok": true, "issues": []}
```

Output of the first prompt above, from a real run. The template also holds a salary and location table and a "Page X of Y" footer, which Word fills in when the file is opened.
