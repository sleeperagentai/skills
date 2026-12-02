# powerpoint

Creates, reads and edits PowerPoint `.pptx` decks with python-pptx scripts, with no PowerPoint install needed. Use it to build a deck from an outline, pull text, notes or chart data out of a deck, update slides in place, or fill a branded template.

## Example prompts

- "Build a three-slide 4:3 deck for our Q3 sales review: a title slide, a bar chart of July to September revenue for North and South with a callout for each region, and a next-steps slide."
- "In pitch.pptx replace 'Old Corp' with 'New Corp' everywhere, swap the logo on slide 1 for new-logo.png and move slide 5 to the front."
- "Read board-update.pptx and give me the speaker notes and the numbers behind each chart."

## Example output

![Three slides side by side: a Q3 Sales Review title slide, a Revenue by region slide with a clustered bar chart and two coloured callout boxes, and a Next steps slide with bullets](readme-media/q3-sales-review-deck.png)

Output of the first prompt above, captured from a real run of the skill. The deck was built with `pptx_create.py` and each slide was rendered with macOS Quick Look, because LibreOffice, which the skill's own `pptx_render.py` uses, is not installed on the machine that made this image.

```
$ python scripts/pptx_create.py deck.json q3-review.pptx
{"ok": true, "output": "q3-review.pptx", "slides": 3}

$ python scripts/pptx_read.py q3-review.pptx --outline      # trimmed
  "slide_count": 3,
  "slides": [
    {"index": 0, "layout": "Title Slide", "texts": ["Q3 Sales Review", ...]},
    {"index": 1, "layout": "Title Only", "texts": ["Revenue by region", ...],
     "charts": [{"type": "COLUMN_CLUSTERED (51)", "categories": ["Jul", "Aug", "Sep"],
                 "series": [{"name": "North", "values": [120.0, 135.0, 162.0]}, ...]}]},
    ...
```
