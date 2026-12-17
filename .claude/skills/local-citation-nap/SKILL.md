---
name: local-citation-nap
description: Audit name, address and phone consistency across Google Business Profile, the website and the directories that matter, fix duplicates and wrong listings, and earn trusted local mentions. Use when the user asks "local citations", "NAP consistency", "fix our listings", "build citations", "we moved, update our address", or "duplicate listing".
---

# Local Citation & NAP

Better Data. Better Skills. Better Answers. Citations are a
hygiene/trust factor, not a numbers game: hundreds of generic
directories is outdated advice and rarely moves the map pack,
while inconsistent NAP on major platforms hurts trust/entity
resolution and can create duplicates that risk suspension.
Prominence is earned from genuine local presence; consistent
facts are what AI answers verify before naming a business.

## When to use it

When details are inconsistent, duplicated or missing; after
a move, rebrand or phone change; quarterly core-set check.
Run after local-seo-master/local-seo-audit fixes canonical
facts, alongside google-business-profile. Mention earning
overlaps local-link-building; this skill owns listing accuracy.

## Inputs needed — do not guess

Read `data/business.json` first — it holds the one canonical
NAP string (format reference: `data/business-example.json`).
Then collect only what can actually be checked:

- `data/schema-templates/citation-tracker.md` — listings
  already recorded, with URL, date checked and NAP as shown
- `data/schema-templates/gbp-data-sheet.md` — GBP listing as
  it currently appears; website footer/contact NAP copied
  exactly as seen, with check date
- Directories/platforms the user lists or gives access to;
  anything not listed or not checked is "not checked"
- Old addresses, old phone numbers and former names — ask
  the client; stale listings usually show these
- Real local connections (chamber, associations, sponsorships,
  suppliers, community); competitor presence from
  `data/competitor-analysis-templates/competitor-data-sheet.md`
  if filled and dated

Never invent a listing, mention or membership. Empty field
= ask; sample rows stay labelled sample.

## Exact steps

1. **Fix the canonical NAP.** One exact name, address and
   phone format from business.json. The name is the
   real-world name only — adding city/service keywords to
   the GBP name violates Google's guidelines and risks
   suspension, however strongly practitioner surveys
   associate name keywords with ranking. Every listing
   matches this string exactly, hours included.
2. **Audit the core set first.** Check and record date/URL
   for each: GBP, own website (footer/contact matching GBP
   exactly), Apple Business Connect (Apple Maps/Siri), Bing
   Places, Facebook, key review platforms for the trade,
   main industry directories, genuine local mentions. Bing
   Places and Yelp matter beyond Google: ChatGPT local
   answers lean on web search, directories and reviews, so
   accurate presence there supports AI visibility too.
3. **Log every discrepancy** in
   `data/schema-templates/citation-tracker.md`, quoting the
   wrong value exactly: wrong phone, old address, name
   variants, wrong regular/special hours, duplicates.
   Severity order: contact details customers may act on,
   then duplicates, then cosmetic formatting. Unchecked
   platforms are "not checked", never assumed correct.
4. **Clean up duplicates and wrong listings.** Claim or
   request edits through each platform's own process; merge
   duplicates where supported; report listings that are not
   the business. Record submitted date and confirmed result
   — a submitted edit is not fixed until seen live. Data
   aggregators are lower priority than core accuracy; use
   them only after the core set is right.
5. **Replace stale links.** Remove links to shut-down
   services — free Google website-builder sites closed in
   2024 — and point every profile at the real website.
   Check GBP social links match accounts actually run.
   Never advise Business Profile chat/call history (ended
   July 31, 2024) or public Q&A (retired late 2025).
6. **Respect service-area rules.** One GBP profile; address
   hidden if customers do not visit; up to 20 service areas
   within roughly 2 hours' driving. No fake locations,
   virtual offices or PO boxes presented as storefronts —
   not eligible unless staffed in business hours. Directory
   listings must not invent a storefront either.
7. **Earn authority signals.** Genuine local mentions:
   chamber/association listings, local news, sponsorships
   really funded, supplier/partner pages, community
   involvement. Unstructured mentions (name + town in an
   article) also help AI-answer visibility. Earned, not
   bought: no paid link schemes, fake sponsorships or
   invented memberships, and no promised ranking effect.
8. **Record and re-check.** Platform, URL, date checked or
   created, NAP as shown, status. Re-check the core set
   after fixes and quarterly; report only verified-live
   fixes via seo-analytics-reporting.

## Output

- A citation log in the tracker: platform, URL, date, NAP
  as shown, status (correct / fix submitted / duplicate /
  not checked)
- A prioritised fix list, wrong contact details first, with
  mismatches quoted exactly and their sources
- An authority target list from real connections, with routes

## Quality bar

- One canonical NAP everywhere, matching business.json, GBP
  and website exactly, hours included.
- No fake addresses, PO box/virtual office as storefront,
  or keyword-stuffed business name, ever.
- Every claimed citation has a URL and a date it was seen;
  submitted ≠ live, and the log says which.
- Authority earned, nothing bought/invented; "not checked"
  stated plainly; no ranking guarantee.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Duplicate GBP listing | Do not edit both. Report/merge via Google's process; duplicates split reviews, risk suspension. |
| Directory will not update | Claim it, use its support route, log dates; report unresolved, never silently drop. |
| Old address keeps resurfacing | Trace the feeding source (aggregator, old profile), fix there, re-check core set. |
| Client wants 200 submissions | Explain hygiene over volume; spend effort on core set and genuine local mentions. |
| No local connections yet | Start with chamber, associations, suppliers already used; never invent a sponsorship. |
