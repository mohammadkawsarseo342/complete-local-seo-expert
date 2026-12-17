---
name: schema-seo
description: Add and audit LocalBusiness structured data (JSON-LD) that matches the visible page and Google Business Profile exactly — real NAP, hours, geo, services and sameAs, with no self-serving review markup. Use when the user asks "add schema", "LocalBusiness schema", "structured data for our location", "schema markup check", "why no stars in search" or wants entity facts machine-readable.
---

# Schema SEO

## When to use it

When a local website's facts should be machine-readable and consistent everywhere search
and AI tools check them. Schema supports entity understanding; it does not buy ranking.
Google says AI Overviews and AI Mode need no special optimisation or schema — accurate,
crawlable facts on the page come first, and schema must match those visible facts.
Google's local model (relevance, distance, prominence) is unchanged by markup: a perfect
JSON-LD block cannot overcome distance, a wrong primary GBP category, or a keyword-
stuffed business name. Use this skill with on-page-seo for the page itself, google-
business-profile for the profile, and technical-seo for crawl and indexation problems.

## Inputs needed — do not guess

Read `data/business.json` first; `data/business-example.json` shows the field shape only
— never copy its values as facts. Then collect, only from checked sources:

- Canonical name, address or service area, phone, website, regular and special hours,
  services and social profiles, exactly as the client confirms them today
- GBP details from `data/schema-templates/gbp-data-sheet.md`: primary category, address
  shown or hidden, service areas
- Worked patterns in `data/schema-templates/schema-examples.md`, adapted to real facts,
  never pasted with sample values live
- The visible page content the schema will describe, with URL, so every property can be
  checked against what users see
- Existing schema already on the site, copied as found, with the date and tool used to
  inspect it
- Citation NAP from `data/schema-templates/citation-tracker.md` to confirm the same
  canonical string is used everywhere

Empty field = ask or omit the property. Never invent geo coordinates, opening hours,
prices, ratings or review counts to make markup look complete.

## Exact steps

1. **Choose the most specific true type.** Use LocalBusiness or a genuine subtype (for
   example a real trade or clinic type) only where it describes the actual business. One
   entity per real location; a service-area business with no customer- facing address
   does not invent a storefront address, P.O. box or virtual office to fill the address
   property.
2. **Mirror the canonical NAP exactly.** Name is the real-world name only — no added
   city or service keywords, matching GBP and the page character for character. Address,
   phone and URL match `data/business.json`, the footer and GBP exactly.
3. **Add hours truthfully.** openingHoursSpecification covers regular hours; special or
   holiday hours are updated when they change, matching GBP regular and special hours.
   Practitioner consensus treats accurate hours, including being open at search time, as
   ranking-relevant — stale schema hours mislead customers and AI answers alike.
4. **Add geo only when verified.** Coordinates come from the real location as checked on
   a map, dated in your notes — never estimated from a postcode or copied from a
   competitor. Service-area businesses describe areaServed with areas genuinely served
   only; no fake locations or towns the business will not travel to.
5. **Link the entity.** sameAs lists only profiles the business actually runs (GBP,
   Facebook, Instagram, industry profiles) with live URLs — remove dead links, including
   free Google website-builder sites shut down in 2024. hasOfferCatalog or makesOffer
   names real services from `data/business.json`; prices appear only if real, current
   and shown on the page.
6. **Refuse self-serving review markup.** Do not add AggregateRating or Review schema
   for the business's own reviews of itself: Google made self-serving review markup
   ineligible for star rich results in 2019, and copying a GBP rating into schema is
   exactly that. Never mark up reviews that are not visible on the page, and never buy
   or fake reviews to feed markup — Google policy and the FTC Consumer Reviews rule
   (effective October 21, 2024) ban it.
7. **Validate and record.** Test the JSON-LD with a structured data validator, fix
   syntax and required-property errors, then re-check every value against the visible
   page and GBP. Record page URL, schema type, date added or audited, tool used and
   result. Untested pages are "not checked", not assumed valid. Hand measurement to seo-
   analytics-reporting without promising stars, rankings or traffic.

## Output

- JSON-LD per real location or service page, built only from verified
  `data/business.json` facts, ready to paste
- An audit list of existing schema: page, type, errors found, mismatches with page or
  GBP quoted exactly, date checked
- A removal list for self-serving AggregateRating/Review markup, dead sameAs links and
  invented properties
- "Ask client / not checked" items for any fact not verified

## Quality bar

- Every property is visible on the page or confirmed by the client; schema, page, GBP
  and citations agree exactly.
- Real business name only; no keyword stuffing, fake address, fake location or unserved
  areaServed towns.
- No self-serving AggregateRating or Review markup, no copied Google rating, no invented
  rating or review count anywhere.
- Valid JSON-LD confirmed by a named validator on a named date; unvalidated markup is
  reported as "not checked".
- No claim that schema guarantees rankings, stars or AI Overview inclusion.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client wants stars from their own reviews | Explain self-serving markup ineligibility since 2019; earn real reviews via review-management instead. |
| Schema hours differ from GBP | Fix both from the client's confirmed regular and special hours; re-validate and date the change. |
| Address hidden on GBP but in schema | Remove the street address from schema for a service-area business; describe areaServed honestly. |
| Validator errors after a site edit | Re-test, quote the exact error, fix syntax or missing required properties; do not ship invalid JSON-LD. |
| Facts needed are empty in business.json | Omit the property and ask the client. Incomplete true schema beats complete invented schema. |
