# PDF & Scan to Markdown (OCR) for Claude

Ask Claude to **turn PDFs and scans at public links into clean Markdown, text, tables and RAG chunks**. It runs the Apify Actor "PDF to Text & Markdown with OCR" from the Apify publisher "hammond_digital": OCR only for pages without a text layer (14 languages, English and German built in), headers and footers removed, tables as Markdown and CSV, chunks with page numbers and headings.

## Getting started
Add **PDF & Scan to Markdown** from the Claude plugin directory. When Claude asks, sign in to Apify in the browser (a free account works).

**Try it:** *"Convert this PDF to Markdown and list its tables: …"*

## Cost
0.0015 USD per document plus 0.0082 USD per OCR page, billed by Apify to your Apify account. Failed files are free. The skill caps every run with a maximum number of documents and a maximum total charge.

## Privacy and limits
Files are read from the links you give and stay in your own Apify storage. No login-protected files. Handwriting and very poor scans read badly. See [Privacy](PRIVACY.md).

MIT licensed (this repository: plugin, skills and config). The Actor is a paid service on Apify.
