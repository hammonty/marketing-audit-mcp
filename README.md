# PDF & Scan to Markdown (OCR) — Claude plugin and MCP server

![Demo: the run report from the summary to the converted Markdown and tables (example files)](https://raw.githubusercontent.com/hammonty/marketing-audit-mcp/assets/docs/pdf-to-text-demo.gif)

Ask Claude (or any MCP client) to **turn PDFs and scans at public links into clean Markdown, text, tables and RAG
chunks**. It runs the Apify Actor [PDF to Text & Markdown with OCR](https://apify.com/hammond_digital/pdf-to-text-markdown-ocr):
OCR only for pages without a text layer (14 languages, English + German built in), headers and footers removed,
tables as Markdown and CSV, chunks with page numbers and headings.

## Install
- **Claude Code / Claude:** install it from the Claude plugin directory (search "PDF & Scan to Markdown").
- **Any MCP client:** server URL `https://mcp.apify.com/?tools=hammond_digital/pdf-to-text-markdown-ocr`
  (sign in with Apify OAuth, or send `Authorization: Bearer <your Apify token>`).

## Cost
$0.0015 per document + $0.0082 per OCR page, billed by Apify to your Apify account. Failed files are free. The skill
caps every run with `maxDocuments` and `maxTotalChargeUsd`.

## Privacy and limits
Files are read from the links you give and stay in your own Apify storage. No login-protected files. Handwriting and
very poor scans read badly. See [PRIVACY.md](PRIVACY.md).
