# Starter Prompts — Copy, Paste, Get Expert Output

Weak prompt = weak output. "Do local SEO for my client"
gives you generic advice anyone could write without knowing
the business. The prompts below force expert output: they
make Claude read `data/business.json` and the relevant data
sheet first, refuse to invent numbers, and mark unknowns
"not checked" or `[NEEDS]`.

**Better data = better answers.** The same skill with empty
sheets gives you a checklist. The same skill with a month
of real competitor, keyword, review and rank data gives you
decisions. Fill the sheets; the answers improve on their own.

**How to use:** copy one prompt, replace the `[bracket]`
blanks with your client's real details, paste it into Claude
(with the skill installed or pasted, and `data/business.json`
plus the data sheets attached or in the project). One skill
at a time.

Every prompt below states this rule inside itself so it works
even on its own: *facts come from `data/business.json` and
the data sheets I give you — never invent a ranking, review
count, rating, search volume, traffic figure, statistic or
result; anything not in the data is "not checked" or
`[NEEDS]`; no ranking guarantees, ever; never buy or fake
reviews; no fake locations.*

---

## 1. Local SEO Master (local-seo-master)

```text
Use the local-seo-master skill for [business name] in [city].
First read data/business.json and every data sheet I have
provided (keyword, competitor, GBP, citation, review, rank).
Tell me which skill to run first and why, based only on what
data exists, how fresh it is, and what is missing or stale.
Do not invent any ranking, review count, rating, search
volume, traffic figure or result. Anything not in the files
is "not checked"; any missing business fact is [NEEDS] —
ask, never invent.
Output: (1) data inventory: sheet | last updated | complete /
partial / missing, (2) contradictions between files (NAP,
hours, services, areas), (3) the recommended order of skills
with one line of reasoning each, (4) the exact checks I must
run by hand first, in priority order. No ranking guarantees.
```

## 2. Google Business Profile (google-business-profile)

```text
Use the google-business-profile skill for [business name].
First read data/business.json, then
data/schema-templates/gbp-data-sheet.md as filled, plus
data/reporting-templates/review-tracker.md. Use only the
numbers recorded there, with their date ranges. A metric
marked "not shown" stays "not shown"; no access means
"not checked" — never estimate a metric.
Check the profile against Google's relevance signals:
primary category, additional categories (few, all true),
services with descriptions, attributes (only true ones),
description, hours including special hours, real photos,
posts, booking and chat links.
Output: (1) what the performance data actually shows,
(2) profile fixes in priority order with exact text to use,
(3) anything waiting on client facts, marked [NEEDS].
Never suggest adding keywords to the business name, and
never invent a rating, review count or result.
```

## 3. Local Keyword Research (local-keyword-research)

```text
Use the local-keyword-research skill for [business name]
in [city]. Main services: [service 1, service 2, service 3]
First read data/business.json, then
data/keyword-research-templates/keyword-data-sheet.md,
data/keyword-research-templates/starter-prompt-list.md and
data/competitor-analysis-templates/competitor-data-sheet.md.
Search volume may only come from a real tool recorded on
the sheet with its name and date — where the sheet says
"not checked", keep it "not checked". Never invent a volume
or a current position.
Output: (1) opportunity table: keyword/question | intent |
city (real service areas only) | target page | evidence
(question log, reviews, competitor gap, tool data) |
priority, (2) which opportunities need a new page vs fixing
an existing one, (3) starter prompts I should test by hand
next, (4) what data would change this order.
```

## 4. Competitor Analysis (competitor-analysis)

```text
Use the competitor-analysis skill for [business name] in [city].
First read data/business.json, then
data/competitor-analysis-templates/competitor-data-sheet.md
as filled for this client. Use only competitor facts recorded
there, with their dates. If a competitor fact is not on the
sheet, mark it "not checked" — do not fill it from memory.
Output: (1) comparison table: us vs each competitor
(category, rating + review count with dates, services,
areas, hours), (2) gaps split into "fixable by us" vs
"structural" (extra locations, years of reviews), (3) the
3 highest-value gaps to close first and why, (4) what to
re-check next month.
No traffic estimates, no invented rankings or statistics,
no guarantees.
```

## 5. On-Page SEO (on-page-seo)

```text
Use the on-page-seo skill for [business name] in [city].
Page to work on: [URL]. Target search: [keyword from the
keyword sheet].
First read data/business.json, then
data/keyword-research-templates/keyword-data-sheet.md.
Every fact on the page (services, prices, areas, hours,
claims) must come from data/business.json; anything missing
is [NEEDS], never invented. Search volume and current
position only as recorded on the sheet, else "not checked".
Output: (1) title tag and meta description options,
(2) heading structure answering real customer questions,
(3) exact copy fixes in priority order, (4) internal links
to add, (5) NAP and call/booking check. No keyword stuffing,
no fake locations, no ranking guarantees.
```

## 6. Technical SEO (technical-seo)

```text
Use the technical-seo skill for [business name].
Website: [URL]. Access I have: [Search Console / analytics /
site backend / none].
First read data/business.json so you know the real services,
areas and money pages. Report only issues actually checked,
each with how it was checked and the date; anything you
cannot check with the access listed is "not checked" — do
not invent speed scores, traffic figures, index counts or
error counts.
Output: (1) issue table: issue | page(s) | evidence |
customer/SEO impact | fix, in priority order, (2) indexation
and sitemap status as checked, (3) mobile and speed findings
with tool name + date or "not checked", (4) what access or
facts you need from the client, marked [NEEDS].
```

## 7. Local Citation & NAP (local-citation-nap)

```text
Use the local-citation-nap skill for [business name].
First read data/business.json and state the one canonical
NAP (name, address, phone) exactly as it must appear
everywhere. Then read data/schema-templates/citation-tracker.md
as filled.
Output: (1) mismatch table from the tracker: platform |
NAP shown | what is wrong | exact corrected text,
(2) fix order: core listings first (Google profile, own
website, Apple Business Connect, Bing Places, Facebook,
key review and industry sites), (3) genuine local authority
ideas that fit this business (associations, chamber, local
news, sponsorships) — real ones only, no invented mentions,
(4) duplicates to merge or remove, (5) anything not yet
checked, marked "not checked".
Accuracy over volume: do not recommend hundreds of generic
directories, and never add keywords to the business name.
```

## 8. Review Management (review-management)

```text
Use the review-management skill for [business name].
First read data/business.json, then
data/reporting-templates/review-tracker.md as filled. Use
only the ratings, counts, dates and themes recorded there.
Do not invent review text, counts or ratings.
Output: (1) review trend by platform with dates (count,
rating, new reviews, replies done as X of Y), (2) theme
analysis: what customers praise and complain about, with
counts from the tracker, (3) service or content actions
each theme points to, (4) reply templates for the common
positive and negative themes, (5) a policy-safe plan to ask
every customer the same way for an honest review.
Never suggest buying, faking, gating or incentivising
reviews — those break Google policy and FTC rules.
```

## 9. Local Content SEO (local-content-seo)

```text
Use the local-content-seo skill for [business name] in [city].
First read data/business.json, then
data/keyword-research-templates/keyword-data-sheet.md and
the themes in data/reporting-templates/review-tracker.md.
Plan content from real customer questions and recorded
keyword data — not from invented search volumes. Where
volume is "not checked", say so and rank by customer value
instead.
Output: (1) content plan table: page/post title | exact
customer question it answers | intent | target keyword from
the sheet | existing page it links to | evidence, (2) an
8-week publishing order, quality over volume, (3) for each
item, the real facts needed from the client, marked [NEEDS]
where missing. No page may claim a service, price, area or
result that is not in data/business.json.
```

## 10. Local Link Building (local-link-building)

```text
Use the local-link-building skill for [business name] in [city].
First read data/business.json, then
data/schema-templates/citation-tracker.md and
data/competitor-analysis-templates/competitor-data-sheet.md
as filled. Base ideas only on real local connections:
associations, chamber, suppliers, sponsorships, local news
and community groups this business genuinely fits. Do not
invent mentions, partnerships, traffic figures or link
counts; anything not recorded is "not checked".
Output: (1) genuine mentions already found, with URLs and
dates, (2) realistic link/mention opportunities in priority
order, each with why it fits and the honest way to earn it,
(3) what to avoid (paid link schemes, fake directories),
(4) facts needed from the client, marked [NEEDS].
No ranking guarantees.
```

## 11. SEO Analytics & Reporting (seo-analytics-reporting)

```text
Use the seo-analytics-reporting skill for [business name],
report month [month year].
First read data/business.json and all filled data sheets
(GBP, review, rank, citation, keyword, competitor). Build
the report from
data/reporting-templates/monthly-report-template.md using
only recorded numbers, each with its date and source.
Anything not recorded is "not checked", stated plainly.
Output: (1) summary in plain words a business owner
understands, (2) work done this month, GBP actions, reviews,
rank snapshot table with dates and areas checked from,
citations, content/links, (3) next month's plan, (4) the
honest limits paragraph, kept in full.
No invented rankings, volumes, review counts, traffic or
results. No ranking guarantees. No score without a
denominator. Rank movement is a trend only with the same
keyword, area and conditions over 3+ checks — otherwise
call it a snapshot.
```

## 12. Schema SEO (schema-seo)

```text
Use the schema-seo skill for [business name].
Pages: [homepage / service page / FAQ page URLs].
First read data/business.json, then
data/schema-templates/schema-examples.md. Fill schema only
from data/business.json and facts visible on the page.
Never invent a rating, review count, price, opening hours,
offer or service; never add aggregateRating or review
markup copied from Google. Any unverified field comes out
and is listed as [NEEDS].
Output: (1) ready-to-paste JSON-LD per page (LocalBusiness,
Service, FAQPage, BreadcrumbList as applicable), (2) a
field-by-field note of where each value came from,
(3) validation steps with tool names, and what result to
record with its date. Untested schema is "not checked".
```

## 13. Local Landing Pages (local-landing-pages)

```text
Use the local-landing-pages skill for [business name].
Areas under consideration: [area 1, area 2, area 3].
First read data/business.json (real service areas only),
then data/keyword-research-templates/keyword-data-sheet.md
and data/competitor-analysis-templates/competitor-data-sheet.md.
Rules: no fake locations or service areas, ever. A town
earns its own page only with steady work plus town-specific
proof (jobs done there, reviews from there, local details).
Copy-paste city-swap pages are doorway abuse — apply the
swap test: if replacing the town name leaves every sentence
true, the page has no local content. Search volume and
positions only as recorded, else "not checked".
Output: (1) page / hub / no-page recommendation per area
with evidence, (2) outline for each approved page with the
real local proof it will use, (3) Google profile
service-area settings to match, (4) [NEEDS] items only the
client can confirm. No ranking guarantees.
```

## 14. Conversion Optimization (conversion-optimization)

```text
Use the conversion-optimization skill for [business name].
Pages/profiles to review: [URLs]. Goal action: [call / book /
message / visit].
First read data/business.json, then
data/schema-templates/gbp-data-sheet.md and
data/reporting-templates/review-tracker.md as filled. Use
only recorded numbers with dates and sources; do not invent
conversion rates, traffic figures or revenue. Anything not
tested (forms, booking flow, click-to-call) is "not checked"
until someone tests it and records the date.
Output: (1) friction list per page/profile with the exact
spot and why it loses customers, (2) fixes in priority
order with exact text/placement, using the real phone and
links from data/business.json, (3) trust signals that are
real and usable, (4) tests I should run by hand next.
No fake urgency, fake reviews or invented offers.
```

## 15. Local SEO Audit (local-seo-audit)

```text
Use the local-seo-audit skill for [business name] in [city].
First read data/business.json and every data sheet provided,
then work through data/seo-audit-templates/audit-checklist.md
section by section: data completeness, GBP, website/on-page,
technical, citations/NAP, reviews, content, links, schema,
landing pages, conversion, AI search visibility.
Every finding needs evidence (what you saw, where, date) or
is marked "not checked" with the reason. Do not invent any
ranking, review count, rating, search volume, traffic figure
or statistic. Empty data means ask the client — list it as
[NEEDS], never fill it in.
Output: (1) findings table: area | finding | evidence |
impact | fix, (2) fixable now vs needs client facts/access
vs structural, (3) priority order by customer impact,
(4) the audit report built from
data/reporting-templates/audit-report-template.md.
No scores without denominators, no ranking guarantees.
```

## 16. Local SEO Strategy (local-seo-strategy)

```text
Use the local-seo-strategy skill for [business name] in [city].
Timeframe: [e.g. next 90 days]. Capacity: [hours/week, who
does the work].
First read data/business.json and all filled data sheets
(keyword, competitor, GBP, citation, review, rank). Build
the strategy only on recorded evidence with dates and
sources; where data is missing, the first step is collecting
it, and the gap is marked "not checked" or [NEEDS]. Never
invent rankings, volumes, review counts, traffic, statistics
or results, and never guarantee a position or a number of
leads.
Output: (1) where we stand, from the data, (2) the 3 highest-
value priorities and the evidence for each, (3) a week-by-
week plan mapped to skills with owners, (4) how we will
measure (same rank checks, GBP actions, reviews — with
dates), (5) honest limits: distance, competitor strength
and anything structural we cannot control.
```

---

## Follow-up prompts (use after any output)

**Make it shorter**

```text
Same content, half the length. Keep every fact, number, date,
source and [NEEDS] / "not checked" marker. Cut filler and
repetition only. Do not add anything new.
```

**Show me only what is missing**

```text
List only what is missing, wrong, or unverified in that
output: missing facts ([NEEDS]), anything marked
"not checked", any number without a date and source, any
claim the data sheets do not support. One line each, in
priority order. Nothing else.
```

**Turn this into a client report**

```text
Turn that output into a client report using
data/reporting-templates/monthly-report-template.md (or
data/reporting-templates/audit-report-template.md for a
first audit). Plain words a business owner understands. Keep
every number exactly as recorded, with dates, areas and
sources. Keep the honest limits paragraph. No new claims,
no guarantees, no invented scores.
```
