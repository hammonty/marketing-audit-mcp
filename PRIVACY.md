# Privacy: PDF & Scan to Markdown plugin

Last updated: 16 December 2026

**Short version:** the publisher (Hammond Digital) receives no data from this plugin. Everything runs in your own Apify account.

- When you ask for a conversion, Claude sends the **document links** (or an Apify storage key) and your conversion
  settings to Apify's hosted MCP server (`mcp.apify.com`). Apify runs the Actor PDF to Text & Markdown with OCR **in your
  own Apify account**. You sign in with Apify (OAuth); the plugin stores no passwords or tokens and runs no local code.
- Files and results stay in **your Apify storage** under your plan's retention rules; delete them any time in Apify
  Console → Storage. Only process files you have the right to process.
- The Actor leaves author names out of document metadata. PDF passwords are stored encrypted by Apify and never written
  to the log or output.
- The publisher has no access to your files or results; Apify reports aggregate usage counts (users and runs) only.
