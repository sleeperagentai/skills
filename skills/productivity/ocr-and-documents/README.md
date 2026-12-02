# ocr-and-documents

Extracts text, tables and images from PDFs and scanned documents. It uses `web_extract` for documents at a URL, pymupdf for ordinary text PDFs, and marker-pdf (a multi-gigabyte install) when OCR, equations or complex layouts are involved. It also splits, merges and searches PDFs.

## Example prompts

- "Pull the text and the line-item table out of invoice.pdf as Markdown."
- "This PDF is a scan of a signed lease. OCR it and give me the clauses about the deposit."
- "Take pages 1 to 5 of annual-report.pdf into a new file and tell me which pages mention 'revenue'."

## Example output

```
$ python scripts/extract_pymupdf.py invoice.pdf --metadata
{
  "pages": 1,
  "title": "",
  "author": "",
  ...
  "format": "PDF 1.7"
}

$ python scripts/extract_pymupdf.py invoice.pdf --markdown
# **Northwind Supplies Ltd**

Invoice INV-2026-0417

Issued 3 November 2026, due 3 December 2026

Bill to: Harbour Cafe, 14 Quay Street, Bristol

|**Item**|**Qty**|**Unit price**|**Amount**|
|---|---|---|---|
|Espresso beans 1 kg|12|18.50|222.00|
|Paper cups (500)|4|31.00|124.00|
|Oat milk 1 L|48|1.60|76.80|

Subtotal 422.80   VAT 20% 84.56   Total due GBP 507.36

Payment by bank transfer within 30 days. Reference INV-2026-0417.
```

Output of the first prompt above, from a real run on a one-page test invoice made for this README. Only the pymupdf path was run. The marker-pdf OCR path was not, because it needs a download of several gigabytes.
