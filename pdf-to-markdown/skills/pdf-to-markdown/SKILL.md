---
name: pdf-to-markdown
description: Convert PDF files or scanned images (PNG, JPG, WebP) at public links into clean Markdown, plain text, tables (Markdown/CSV) or RAG chunks with page numbers, reading scanned pages with OCR. Use when the user wants the text or tables out of a PDF or scan, wants documents ready for ChatGPT/Claude/a vector database, or asks to "read", "extract" or "convert" PDFs that are online.
---

# PDF & scan to Markdown

Runs the Apify Actor **PDF to Text & Markdown with OCR** (`hammond_digital/pdf-to-text-markdown-ocr`) through Apify's
hosted MCP server (bundled as `pdf-to-markdown`, limited to this one Actor). Use exactly this Actor for this job.
If the file is already on the user's computer and is small, reading it locally may be cheaper; offer that first.

## Before the run
1. Collect direct links to the files (they must download as a PDF or image, not an HTML viewer page). Only files the
   user has the right to process.
2. **Cost:** 0.0015 USD per document converted + 0.0082 USD per page read with OCR (only pages without a text layer).
   Failed files are free. For more than 50 documents, or a scan-heavy batch, tell the user the maximum cost and ask.
   Always set `maxDocuments` to the number of files and `maxTotalChargeUsd` as a cap (see Run).
3. Scanned pages in another language → set `ocrLanguages` (e.g. `["eng","deu"]`). For a vector database set
   `chunkSize` (1500 suits most embedding models) and `outputMode: "chunks"`.

## Run
Call the tool `hammond_digital--pdf-to-text-markdown-ocr` with the Actor input. If that tool is missing but Apify's
`call-actor` tool is available, call `call-actor` with:
```json
{
  "actor": "hammond_digital/pdf-to-text-markdown-ocr",
  "input": { "documentUrls": ["https://example.com/annual-report.pdf"], "maxDocuments": 1, "pages": "" },
  "callOptions": { "maxTotalChargeUsd": 0.10 }
}
```
If the input is rejected, the error includes the input schema: fix it and retry once. If the run is still going,
check it with `get-actor-run`, then read rows with `get-dataset-items`.

## Answer first
1. **One line:** how many documents converted, pages read with OCR, and anything that failed with its reason
   (`status`, `errorType`, `error`), e.g. "3 of 4 converted; contract.pdf is password-protected (not charged)."
2. Then what the user asked for: the `markdown` (or `text`), the `tables` (Markdown or CSV), or the `chunks`.
   Long documents: `truncated: true` means the full Markdown is at `markdownUrl`.
3. Never invent text that is not in the output. Low `ocrConfidence` on a page → say that page may contain errors.

## Honest limits
- Public links or Apify storage only; no login-protected files, no websites (HTML pages).
- Handwriting and very poor scans read badly. Complex layouts may lose some reading order.
- Author names are left out of metadata on purpose.
