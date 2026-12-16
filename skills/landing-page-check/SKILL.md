---
name: landing-page-check
description: Check ad landing pages (Google Ads, Microsoft Ads, Meta) for broken pages, soft 404s, redirect loops, lost UTM/gclid parameters, sold-out or discontinued products, forms and buy buttons missing on mobile, wrong or missing GA4/GTM/pixel IDs, and pixels firing before consent. Use when the user asks whether their ad destination URLs work, why conversions or UTMs drop, or wants a landing page QA before launching or after changing a site.
---

# Ad landing page check

Runs the Apify Actor **Ad Landing Page Checker** (`hammond_digital/revenue-journey-inspector`) through Apify's
hosted MCP server (bundled with this plugin as `marketing-audit`, limited to our two Actors). Always use exactly this Actor for this job, not another one
from Apify Store.
It loads every page in a real browser (desktop and mobile). It never clicks, submits forms or buys anything.

## Before the run
1. Collect the destination URLs: from the user's message, an ad report file in the project (read the final-URL column),
   or a sitemap the user points to. Remove duplicates.
2. **Cost:** 0.005 USD per destination checked (5 USD per 1,000). Set `maxDestinations` to the number of URLs and
   `maxTotalChargeUsd` to 0.005 × that number.
   If there are more than 200, tell the user the maximum cost and ask before running.
3. Optional, ask only if the user mentions them:
   - expected tracking IDs → `expectedTrackingIds`, e.g. `{"ga4": ["G-ABC123"], "gtm": ["GTM-XYZ"]}`
   - approved domains for redirects → `allowedDomains`
   - report language → `language` (`en` or `de`)
   - client / agency for a white-label report → `preparedFor` / `preparedBy`

## Run
Call the tool `hammond_digital--revenue-journey-inspector` with the Actor input (the `input` object below). If that tool
is missing but Apify's `call-actor` tool is available, call `call-actor` with all of this:
```json
{
  "actor": "hammond_digital/revenue-journey-inspector",
  "input": { "destinationUrls": ["https://shop.example.com/product-a?utm_source=google"], "maxDestinations": 1 },
  "callOptions": { "maxTotalChargeUsd": 0.005 }
}
```
If the input is rejected, the error message includes the input schema: fix the input and retry once.
Browser checks take longer than the tool's wait time. When the tool returns a running status, poll with
`get-actor-run` until it has finished, then read the results with `get-dataset-items`.

## Answer first
1. **Verdict in one line**, e.g. "3 of 40 ad destinations are broken; the worst gets most of your clicks."
2. **Critical and high findings first**: page, what is wrong, evidence, recommended action.
   Without campaign data, the order is by severity only. Say so.
3. Link the HTML report from the run's output links, and mention the failure screenshots it contains.

## Be honest about limits
- It runs from a data centre: geo-blocks, bot protection or A/B tests can make a page look different than it does
  for real visitors. Findings carry a confidence level; repeat them as given.
- Consent observations are technical notes, not a legal verdict.

## If something goes wrong
- **Authentication:** the first call opens Apify's sign-in in the browser (`/mcp` → `marketing-audit` → Authenticate).
- **Tool not found:** run `/mcp` and check that the `marketing-audit` server is connected and signed in.
