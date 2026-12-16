---
name: tracking-audit
description: Audit one or many websites for GA4, Google Tag Manager, Google Ads, Meta, TikTok, LinkedIn, Microsoft and Pinterest tags, cookie consent banners (CMPs), Google Consent Mode v2, server-side GTM hints, AI-crawler robots.txt rules and llms.txt. Use when the user asks which tracking a site uses, whether Consent Mode v2 is set up, whether a site has a cookie banner, wants a tracking or consent audit for clients, or wants to rank a list of business websites by tracking problems (agency prospect qualification).
---

# Tracking & consent audit

Runs the Apify Actor **Tracking & Consent Auditor** (`hammond_digital/marketing-tracking-auditor`) through Apify's
hosted MCP server (bundled with this plugin as `marketing-audit`, limited to our two Actors). Always use exactly this Actor for this job, not another one
from Apify Store.

## Before the run
1. Collect the websites: domains or page URLs from the user's message, a file in the project, or a list they paste.
   Remove duplicates. The homepage is audited unless a specific page is given.
2. **Cost:** 0.005 USD per website that loads (5 USD per 1,000). Unreachable sites and error pages are free.
   If the list has more than 200 sites, tell the user the maximum cost and ask before running.
   Always set `maxUrls` to the number of sites and `maxTotalChargeUsd` to 0.005 × that number (see Run), so a run
   can never cost more than expected.
3. If the user names a client or agency, pass `preparedFor` / `preparedBy` to white-label the HTML report.

## Run
Call the tool `hammond_digital--marketing-tracking-auditor` with the Actor input (the `input` object below). If that tool
is missing but Apify's `call-actor` tool is available, call `call-actor` with all of this:
```json
{
  "actor": "hammond_digital/marketing-tracking-auditor",
  "input": { "urls": ["example.com", "shop.example.de"], "maxUrls": 2, "preparedFor": "Acme GmbH", "preparedBy": "Your Agency" },
  "callOptions": { "maxTotalChargeUsd": 0.01 }
}
```
If the input is rejected, the error message includes the input schema: fix the input and retry once.
The tool returns the run status, storage IDs and output links. If the run is still going, check it with
`get-actor-run`, then read the rows with `get-dataset-items` (default dataset of the run).

## Answer first
Write the answer before the details:
1. **Verdict in one line**, e.g. "2 of 6 sites have a consent gap. Start with: add a cookie banner on example.de."
2. **Fix these first**: the high-severity `findings` (each has `title`, `why`, `severity`, `effort`), grouped across
   sites, with how many sites need each fix.
3. **Per-site table**: site, `status` (good / warn / bad), analytics, ad platforms, consent banner (`cmp`), Consent Mode.
4. Link the **HTML report** (output link `report`): it is client-ready and can be printed to PDF.

For **prospect qualification**, sort sites by `status` (bad first), then by number of high-severity findings,
and give one plain sentence per site on what is broken. This uses public website data only and returns no contact
details. If the user plans to email the businesses: in Germany and much of the EU, advertising by email needs the
recipient's prior consent, also between businesses. Mention this once, without giving legal advice.

## Be honest about limits
- It reads the page HTML, like a browser would. Tags that fire **only** inside a GTM container are not visible
  (the container itself is detected). "Not found" means "not in the page source", not "definitely not there".
- Consent Mode set only inside a consent-platform script can show as `false` on a correctly set-up site.
  Say "check in Tag Assistant" rather than "broken" in that case.
- Pages blocked by the site's robots.txt are skipped (free). This is a technical check, not legal advice.

## If something goes wrong
- **Authentication:** the first call opens Apify's sign-in in the browser (`/mcp` → `marketing-audit` → Authenticate).
  A free Apify account works; its monthly free credit covers about 1,000 sites.
- **Tool not found:** run `/mcp` and check that the `marketing-audit` server is connected and signed in.
