# xlsx

Creates, reads and edits Excel `.xlsx` workbooks with openpyxl scripts, and converts to and from CSV. Use it for styled reports with formulas and charts, for dumping or inspecting a workbook, and for inserting or deleting rows and columns without breaking formula references.

## Example prompts

- "Make q4-budget.xlsx with planned and actual spend for cloud hosting, contractors and software licences, a variance column, a totals row, red highlighting where we are over budget, and a bar chart."
- "Convert the semicolon-delimited export sales-eu.csv into a styled workbook, then tell me which sheets and formulas it contains."
- "Insert two rows above row 3 on the Data sheet of forecast.xlsx and make sure every formula still points at the right cells."

## Example output

```
$ python scripts/xlsx_create.py spec.json q4-budget.xlsx
{"ok": true, "output": "q4-budget.xlsx", "sheets": ["Budget"]}

$ python scripts/xlsx_read.py q4-budget.xlsx --sheets
{
  "sheets": [
    {
      "name": "Budget",
      "dimensions": "A1:D5",
      "max_row": 5,
      "max_col": 4,
      "merged": [],
      "charts": 1,
      "freeze_panes": "A2",
      "autofilter": null,
      "tables": {},
      "protected": false
    }
  ],
  "defined_names": {}
}

$ python scripts/xlsx_read.py q4-budget.xlsx --formulas      # 6 formulas, first and last shown
    {"sheet": "Budget", "cell": "D2", "formula": "=C2-B2", "cached": null},
    {"sheet": "Budget", "cell": "D5", "formula": "=SUM(D2:D4)", "cached": null}
```

Output of the first prompt above, from a real run. `"cached": null` is expected: openpyxl never calculates formulas, so the values appear when Excel or LibreOffice opens the file.
