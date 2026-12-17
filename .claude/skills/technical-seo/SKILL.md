---
name: technical-seo
description: Audit and fix technical local SEO — crawlability, indexing, site structure, speed, mobile, redirects, canonicals, sitemap and robots — from checks actually run, with dates and sources. Use when the user asks "technical SEO", "technical audit", "site not indexing", "pages not showing on Google", "site speed", or "crawl errors".
---

# Technical SEO

Better Data. Better Skills. Better Answers. Technical work
makes real pages findable: if Google cannot crawl, render or
index a service page, no content or GBP work can save it in
local organic, and inconsistent facts weaken the relevance
and prominence signals behind the map pack. Every finding
here comes from a check actually run, dated and sourced —
never from a generic checklist assumed to apply.

## When to use it

After local-seo-audit inventories the site, before judging
content, and whenever pages are missing from search, a
redesign/migration happens, or Search Console reports errors.
Re-run after platform, theme, domain or URL changes. Page
copy belongs to on-page-seo, markup to schema-seo; this
skill owns whether search engines and AI crawlers can reach,
understand and index the pages at all.

## Inputs needed — do not guess

Read `data/business.json` first (format reference:
`data/business-example.json`) for the real domain, services
and areas, then:

- `data/seo-audit-templates/audit-checklist.md` — checks
  already recorded, with dates; unchecked = "not checked"
- Website URL, page inventory (home, service, location,
  hub, contact) and platform/CMS if the client confirms it
- Search Console access or client-supplied exports/
  screenshots with date ranges: coverage, queries, Core Web
  Vitals. None supplied = those areas are "not checked",
  never estimated traffic or impressions
- `data/keyword-research-templates/keyword-data-sheet.md`
  target URLs, so money pages are checked first
- `data/schema-templates/schema-examples.md` and
  `data/schema-templates/gbp-data-sheet.md` to confirm
  technical facts (NAP, hours, geo) match GBP exactly

Never invent crawl errors, speed scores, traffic, rankings
or index counts. A tool score is quoted only with tool name,
URL tested and date.

## Exact steps

1. **Crawlability.** Fetch robots.txt and the XML sitemap as
   they actually are today; record date/URL. Confirm
   Googlebot and Bingbot are not blocked from service/
   location pages, and note whether OAI-SearchBot is blocked
   (affects ChatGPT search visibility — client's choice,
   explained, not silently changed). Sitemap lists only
   canonical, indexable, live URLs; stale free Google
   website URLs (shut down 2024) are removed everywhere.
2. **Indexing.** Check money pages are indexable: no stray
   noindex, correct self-canonical, one URL per page (www/
   non-www, trailing slash, http→https unified). Compare
   against Search Console coverage if supplied; a page not
   checked in Search Console is "not checked", not "indexed".
3. **Site structure.** Service pages reachable in few clicks
   from home via clear hierarchy; "Areas we serve" hub links
   justified location pages only. Flag orphan pages, deep
   buried money pages and doorway city-swap URL sets —
   scaled doorway pages are spam-policy risk, recommended
   for removal/consolidation, never expanded.
4. **Redirects and errors.** Old/moved URLs 301 to the
   closest live equivalent; no redirect chains/loops, no
   soft-404s, real 404s return 404. After a move/rebrand,
   old NAP pages and listings are traced via
   local-citation-nap so stale facts stop resurfacing.
5. **Mobile and speed, measured.** Test key templates on a
   real tool/device check you actually ran: record tool,
   date, URL and result. Fix the measured causes (oversized
   images, render-blocking assets, layout shift, tap targets,
   text size) in impact order. Never quote a speed score,
   load time or Core Web Vitals pass nobody measured.
6. **HTTPS and trust basics.** Valid certificate, no mixed
   content, contact/booking forms actually submit (tested,
   dated), click-to-call works on mobile. Broken booking or
   phone links are conversion losses, logged as urgent.
7. **Structured-data plumbing.** Confirm schema is present
   where schema-seo specifies, valid, and matches visible
   page/GBP facts; flag self-serving AggregateRating/Review
   markup — ineligible for Google stars since 2019 and
   never to be added. Google says AI Overviews need no
   special schema; accuracy and crawlability are the job.
8. **Log and re-verify.** Every fix: issue, evidence (URL,
   date, source), change made, date, re-check result. A
   submitted fix is not a fixed issue until seen live.
   Verify output against
   `data/seo-audit-templates/output-quality-checklist.md`.

## Output

- A dated technical findings list: issue, affected URLs,
  evidence, severity and exact fix, unchecked areas marked
  "not checked" with what access would settle them
- A fix log with before/after re-checks, separating live
  fixes from merely submitted or proposed ones
- Inputs for reporting: only measured numbers, with tool
  and date, for `data/reporting-templates/audit-report-template.md`

## Quality bar

- Every finding traces to a check actually run, with URL,
  date and source; untested = "not checked".
- No invented scores, traffic, index counts or rankings,
  and no promise a technical fix guarantees ranking.
- Money pages first; doorway/fake-location URL sets are
  flagged for removal, never optimised into more of them.
- Facts in code match business.json, the visible page and
  GBP; no self-serving rating markup anywhere.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Pages missing from Google | Check robots/noindex/canonical first, then Search Console if supplied; report each URL's actual state. |
| No Search Console access | Audit publicly visible signals only, label them so, ask client for access/export by name. |
| Speed score quoted from memory | Re-run a named tool on the real URL and date it, or mark "not checked". |
| Migration planned | Map every old URL to its new equivalent before launch; verify redirects live after. |
| Hundreds of city pages found | Apply swap test; consolidate doorway pages into hub + justified pages, explain spam risk. |
