# Privacy: Marketing Audit plugin

Last updated: 9 December 2026

**Short version:** the publisher (Hammond Digital) receives no data from this plugin. Everything runs in your own Apify account.

## What the plugin sends, and where
- When you ask for an audit, Claude sends the **website or page URLs** you give it, and optionally a client name, an agency name, expected tracking IDs and report settings, to **Apify's hosted MCP server** (`mcp.apify.com`).
- Apify runs our two Actors (Tracking & Consent Auditor, Ad Landing Page Checker) **in your own Apify account**. You sign in with Apify (OAuth). The plugin stores no passwords or tokens.
- No other service is contacted. The plugin runs no local code.

## What is collected
- The tools read **public web pages** (HTML, robots.txt, llms.txt; the landing page checker also loads pages in a browser and screenshots failing pages).
- Results contain tag and tracking IDs, consent-banner findings, page status, redirects and recommended fixes. They contain **no names, email addresses or phone numbers** of people.

## Retention
- Inputs, results and reports are stored in **your Apify account** and follow Apify's data retention rules for your plan. You can delete them at any time in Apify Console → Storage.
- The Ad Landing Page Checker keeps **hashed page IDs and issue codes** in a named store in your account (`revenue-journey-inspector-state`) so it can compare runs. It stays until you delete it, and you can turn it off with the input option "Compare with the previous run".
- The publisher has no access to your Apify account or your results. Apify reports aggregate usage counts (number of users and runs) to the publisher.

## Third party
Apify processes the data as the platform provider: [Apify privacy policy](https://apify.com/privacy-policy).

## Contact
Questions: open an issue at https://github.com/hammonty/marketing-audit-mcp/issues.

## PDF & Scan to Markdown plugin (added 16 December 2026)
- When you ask for a conversion, Claude sends the **document links** (or an Apify storage key) and your conversion
  settings to Apify's hosted MCP server. Apify runs the Actor PDF to Text & Markdown with OCR **in your own Apify
  account**; the files and results stay in your Apify storage under your plan's retention rules.
- Only process files you have the right to process. The Actor leaves author names out of the document metadata.
  PDF passwords are stored encrypted by Apify and never written to the log or output.
- The publisher has no access to your files or results; Apify reports aggregate usage counts (users and runs) only.
