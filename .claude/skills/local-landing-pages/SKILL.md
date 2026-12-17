---
name: local-landing-pages
description: Decide and build local landing pages — service pages and justified city or location pages with real local proof — while refusing doorway pages, city-swap copy and fake locations. Use when the user asks "do we need a page for every city", "location pages", "city landing page", "service area pages", "which areas should we target" or wants pages for towns the business serves.
---

# Local Landing Pages

## When to use it

When a business wants pages for the places it serves and the first instinct is "a page
for every town". Google's local model is relevance, distance and prominence — distance
is largely uncontrollable, so chasing far-away towns wastes effort and tempts fake
locations. A strong service page plus an honest areas hub usually beats twenty thin city
pages. Map pack visibility leans on primary GBP category (the strongest controllable
factor per practitioner consensus, not published Google weights), distance and reviews;
local organic leans on page relevance and links. Landing pages serve the organic side
and support profile consistency. Content planning sits in local-content-seo, profile
areas in google-business-profile, conversion in conversion-optimization.

## Inputs needed — do not guess

Read `data/business.json` first; `data/business-example.json` shows format only. Then
gather, only from real records:

- Real base location, and whether customers visit it or the business travels to them
  (address shown or hidden on GBP)
- Real jobs or customers by area, if provided — invoices, CRM, booking list, with
  period. If not provided, say so; never estimate counts to justify a page
- How far the business genuinely travels, and areas it refuses (too far, licensing
  limits, no parking)
- Keyword evidence from `data/keyword-research-templates/keyword-data-sheet.md` and
  competitor presence from `data/competitor-analysis-templates/competitor-data-
  sheet.md`, each dated and sourced, or marked "not checked"
- Existing service, city and hub pages with URLs, plus current GBP service areas from
  `data/schema-templates/gbp-data-sheet.md`
- Real local proof per town: jobs done, reviews from that town in `data/reporting-
  templates/review-tracker.md`, photos of work there — with permission where needed

Empty field = ask. Never invent job counts, demand, travel radius, reviews or proof to
make a page look justified.

## Exact steps

1. **List candidate areas from evidence.** Start where work already comes from, plus
   neighbouring areas the client names. Note distance or typical drive time from base
   from a map check actually run, dated. Big towns nobody serves do not join the list
   just because they are big.
2. **Tier the areas.** Core: steady real work, reasonable travel, winnable competition.
   Secondary: some work or close enough to serve well — list on the hub, no page yet.
   Not-served: too far or no real work — say so plainly instead of quietly targeting it.
   Score on jobs, distance, competitor and keyword evidence, each sourced or "not
   checked"; no invented search volume.
3. **Apply the location-page test.** A town earns its own page only with all three: real
   service there, real proof, and unique content (local conditions, permits, travel
   time, pricing factors that genuinely differ). Run the swap test: replace the town
   name — if every sentence is still true, the page has no local content and must not be
   published.
4. **Refuse doorway pages.** Copy-paste city-swap pages are doorway abuse and scaled
   content abuse under Google's spam policies; they risk the whole site, not just the
   page. Areas failing the test go on one "Areas we serve" hub in a browseable
   hierarchy, linked from footer and service pages.
5. **Build justified pages properly.** One clear service or town intent per URL, direct
   answer first, real proof, accurate regular and special hours, real business name only
   (no keyword-stuffed name), canonical NAP matching `data/business.json` and GBP,
   internal links to service and hub pages, and one clear next step. Schema, if added
   via schema-seo, mirrors visible facts with no self-serving AggregateRating markup.
6. **Set GBP service areas honestly.** A service-area business gets one profile, hides
   its address if customers do not visit, and may list up to 20 service areas within
   roughly two hours' driving of base (Google's guidance). List only areas genuinely
   served. Never create extra profiles, virtual offices or P.O. boxes to fake presence —
   they are ineligible unless staffed in business hours and risk suspension. Put answers
   on the page and profile: public Q&A retired in late 2025 and Ask Maps reads profile,
   reviews, photos and website.
7. **Record and revisit on evidence.** Save tiers, page decisions, swap-test results and
   publish dates with sources. Promote a secondary area only when steady work and proof
   exist. Measure with seo-analytics-reporting as rank ranges from named search points —
   proximity means a competitor's rank from their doorstep says little about yours, and
   no page guarantees the map pack in a distant town.

## Output

- A tiered area list: core / secondary / not-served, each with evidence or an explicit
  "not checked"
- A page decision per core area: page justified (with proof to use) or hub-only, with
  the swap-test result recorded
- Page briefs or drafts for justified pages, facts only from `data/business.json`, plus
  the exact GBP service-area list
- Open questions where job, proof or keyword data was missing

## Quality bar

- Every tier and page rests on named evidence or is labelled unproven; sample areas are
  labelled sample.
- No fake locations, service areas, addresses or profiles, and no page that would fail
  the swap test.
- NAP, name and hours match `data/business.json`, GBP and the page exactly; only real
  services and areas are claimed.
- Distance limits stated honestly; nobody is promised map-pack presence over nearer
  competitors or a ranking guarantee.
- Output checked against `data/seo-audit-templates/output-quality-checklist.md`.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client wants a page for every town in the county | Show the swap test and doorway policy risk. Offer the hub plus real pages for core towns only. |
| No job-by-area data exists | Tier on distance and client knowledge, label it provisional, start recording job areas now. |
| Competitor ranks in a town we want | Check where the search was run from; proximity may explain it. Do not fake a location to match. |
| GBP lists areas never served | Remove them. An honest smaller area beats a suspension for misrepresentation. |
| City page published but thin or duplicated | Merge it into the hub or service page, redirect properly via technical-seo, keep only justified pages. |
