---
name: local-seo-audit
description: Audit a local business's SEO data and presence before any decisions — business facts, Google Business Profile, website pages, citations, reviews, competitors, keywords and a rank baseline, scored by completeness only. Use when the user asks "local SEO audit", "audit our local presence", "what data do we have", "start local SEO for this client" or before running other skills in this pack.
---

# Local SEO Audit

## When to use it

At the start of any local SEO engagement, when taking over a client, and quarterly or
after a move, rebrand or service change. Expert answers come from skills plus real local
data, so this skill runs first: it inventories what exists, what is missing and what
nobody has checked yet. If data is not in a sheet with a date and source, it does not
exist yet. Google's local model is relevance, distance and prominence; the audit checks
the controllable inputs to each — category and pages (relevance), honest location and
areas (distance), reviews, links and citations (prominence) — without pretending
distance can be audited away. Route fixes to the specialist skills: google-business-
profile, on-page-seo, technical-seo, local-citation-nap, review-management and the rest
of the pack.

## Inputs needed — do not guess

Read `data/business.json` and the data sheets first, before saying anything about the
business. Use `data/seo-audit-templates/client-intake.md` to collect facts, `data/seo-
audit-templates/starter-prompts.md` to run checks, and `data/business-example.json` only
to see field format:

- `data/business.json` — name, address or service area, phone, website, regular and
  special hours, categories, services, areas. Empty field = ask the client, never invent
  it
- `data/schema-templates/gbp-data-sheet.md`, `data/schema-templates/citation-tracker.md`
  and `data/schema-templates/schema-examples.md` for profile, citation and markup state
- `data/keyword-research-templates/keyword-data-sheet.md`, `data/competitor-analysis-
  templates/competitor-data-sheet.md`, `data/reporting-templates/review-tracker.md` and
  `data/reporting-templates/rank-tracker.md` — which exist, which are empty, date and
  source on every filled row
- GBP access or client-supplied exports/screenshots with the date range they cover;
  website URL and page list
- Citation sources the client knows about, supplied not assumed

Never invent rankings, review counts, ratings, search volume, traffic or results. Never
create fake locations or areas the business does not really serve.

## Exact steps

1. **Check business.json field by field.** Mark each field complete, empty or unverified
   (filled but no source or date). Confirm name, address, phone and hours against what
   the client confirms today, not an old listing. The name must be the real-world name
   only — keyword-stuffed GBP names violate Google's guidelines and risk suspension.
2. **Inventory the GBP.** Primary and secondary categories (primary category is the
   strongest controllable map-pack factor per practitioner consensus, not published
   Google weights), services, attributes, photos counted only if actually counted,
   booking/chat links, accurate regular and special hours, and whether performance data
   was supplied. Flag removed features still in plans: profile chat and call history
   ended July 31, 2024; public Q&A retired late 2025 (Ask Maps now answers from profile,
   reviews, photos and website); free Google sites shut down in 2024. Anything not
   opened and seen is "not checked".
3. **Inventory website pages.** Home, service and location pages with URLs; services
   with no page; areas claimed with no page; city pages that would fail the swap test
   (doorway risk — see local-landing-pages). Check schema: real NAP/hours/geo/sameAs
   matching page and GBP, flagging self-serving AggregateRating or Review markup,
   ineligible for Google stars since 2019. Note whether robots.txt blocks Googlebot,
   Bingbot or OAI-SearchBot — AI Overviews need crawlable, accurate facts, no special
   schema.
4. **Inventory citations as core-set hygiene.** Hundreds of generic directories is
   outdated advice. Check GBP, own website (NAP matching GBP exactly), Apple Business
   Connect, Bing Places, Facebook, key review platforms and main industry directories.
   Bing/Yelp presence also supports ChatGPT local answers. Quote every NAP mismatch
   exactly, with date and source URL; duplicates risk suspension.
5. **Inventory reviews.** Count only reviews actually seen or supplied, per platform,
   with rating and date in the review tracker. Note asking process compliance: no
   buying, faking, gating or incentivising — Google policy and the FTC Consumer Reviews
   rule (effective October 21, 2024) ban it. If nobody counted, write "not checked".
6. **Inventory competitors and keywords.** Real dated rows or empty shells? Empty means
   competitor-analysis and local-keyword-research cannot run yet. Volume appears only
   from a named tool with date and source.
7. **Set the rank baseline.** Positions only from a check actually run, with date,
   source and search point, in the rank tracker. Map pack and local organic are
   different mixes and proximity spreads results, so record them separately and report
   rank as a range, not one number. No check run = no baseline. No ranking guarantees,
   ever.
8. **Score completeness and list gaps.** Per area give filled/total counts ("citations 4
   of 12 checked"), never an invented health score. Work through `data/seo-audit-
   templates/audit-checklist.md`; every gap gets an owner and the skill it unblocks.
   Present findings in `data/reporting-templates/audit-report-template.md` and check the
   output against `data/seo-audit-templates/output-quality-checklist.md`.

## Output

- An audit report: inventory per area, completeness counts with denominators, mismatches
  quoted exactly with sources
- Filled-sheets status: each sheet complete, partial, empty or not checked, with last
  date and source
- A missing-data list with owner per item and which skill it unblocks, plus fixes proven
  by checked data only

## Quality bar

- Every number traces to something actually checked, with date and source. Untested =
  "not checked".
- Empty field = a question for the client, never a guess; no fake locations, service
  areas or review data.
- Completeness scoring only — no invented metrics, scores, rankings, volume, traffic or
  results, no guarantees.
- Sample data, if shown, is labelled "sample" and never mixed with real rows.
- The report states which later skills can run now and which must wait for data.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| business.json mostly empty | Stop. Send the exact empty fields as questions via the client intake. Do not fill from a directory and call it confirmed. |
| Client quotes rankings from memory | Record as "client-reported, not checked" with date. Run a real check for the baseline. |
| Sheets exist but rows have no dates | Treat undated rows as unverified. Re-check or mark "date unknown"; do not present as current. |
| No GBP access | Audit only what is publicly visible and label it so. Performance data stays "not checked" until supplied. |
| Pressure for recommendations now | Give only fixes proven by checked data, such as a quoted NAP mismatch. Everything else waits for its data. |
