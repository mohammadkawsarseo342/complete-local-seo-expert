# Worked Example: Expert Local SEO, Start to Finish

> **EXAMPLE — read this first.** Example Glow Med Spa is a
> fictional business. Every name, rating, review count,
> ranking, competitor and detail in this file is sample data,
> made up to show the workflow. No rankings, traffic or
> results are claimed for any real business. In real work,
> every number comes from a data sheet recording what was
> actually checked, with date and source.

This example follows the pack's architecture: the master
skill audits data completeness and sets the order
(`local-seo-master`), then competitor gaps
(`competitor-analysis`), keyword opportunities
(`local-keyword-research`), GBP fixes
(`google-business-profile`), a 30-day plan using the
remaining skills, and a report excerpt
(`seo-analytics-reporting`). Review, citation, content,
landing-page, link and conversion work is woven in where
the sample data points to it.

## The business (fictional)

From `data/business-example.json` — sample data:

- **Name:** Example Glow Med Spa
- **City:** Springfield, IL — serving Springfield, Chatham,
  Rochester and Sherman (sample areas)
- **Money services:** Botox, dermal fillers, medical weight
  loss, IV therapy, signature facial
- **Phone:** (555) 014-2200 · **Website:** example.com
- **Competitors named by the client:** Example Rival Spa,
  Sample Skin Studio (both fictional)

## Step 1 — Master data audit (`local-seo-master`)

Before any advice, the data sheets under `data/` are filled
from real checks (sample rows shown; in real work each row
carries its check date and source):

- **Competitor sheet**
  (`data/competitor-analysis-templates/competitor-data-sheet.md`):
  2 competitors recorded with category, rating, review
  count, services, areas, strengths, gaps.
- **Keyword sheet**
  (`data/keyword-research-templates/keyword-data-sheet.md`):
  8 keywords/questions. Search volume: "not checked" on
  every row — no keyword tool was used, so no volume is
  claimed. Priority comes from customer questions and
  competitor gaps instead.
- **Review tracker**
  (`data/reporting-templates/review-tracker.md`): Google
  row started; Facebook and Yelp marked "not checked" until
  someone opens those profiles.
- **Rank tracker**
  (`data/reporting-templates/rank-tracker.md`): first
  snapshot only — one check is not a trend, and the audit
  says so.
- **GBP sheet** (`data/schema-templates/gbp-data-sheet.md`):
  one 28-day performance row from the profile screen;
  bookings/messages "not shown", not estimated.
- **Citation tracker**
  (`data/schema-templates/citation-tracker.md`): core
  listings listed; two mismatches found (sample): old street
  format on Yelp, missing suite on Bing Places.

Audit findings (sample): `data/business.json` is complete
except special/holiday hours `[NEEDS]`; Saturday hours
differ between the website and one directory; no page
answers "how much does Botox cost in Springfield", the
question the front desk hears most. Skill order set by
`local-seo-master` for this client: competitor and keyword
decisions first, GBP fixes next, then on-page, content and
citation execution, conversion and reporting last.
Decisions we cannot make yet: which area to expand into —
no data yet on where work comes from. That question goes to
the client instead of being guessed. A full
`local-seo-audit` against
`data/seo-audit-templates/audit-checklist.md` follows in
Week 1, with anything untested marked "not checked".

## Step 2 — Competitor gaps (`competitor-analysis`)

Sample comparison, all figures as of the sample check date
2026-01-05:

| Business | Primary category | Rating + reviews (2026-01-05) | Notable |
| --- | --- | --- | --- |
| Example Glow Med Spa | Medical spa | 4.7, 148 reviews | No cost page; Saturday hours inconsistent |
| Example Rival Spa | Medical spa | 4.8, 212 reviews | Publishes price ranges; open Saturdays |
| Sample Skin Studio | Skin care clinic | 4.9, 96 reviews | Strong facial content; no weight-loss service |

Gaps split honestly:

- **Fixable:** publish Botox price factors (client-approved
  wording), fix Saturday hours everywhere, add the missing
  services to the Google profile, reply to the unanswered
  reviews in the tracker.
- **Structural:** Example Rival Spa's review lead (212 vs
  148 on the sample date) was built over years. Steady
  honest reviews close it slowly; nothing closes it this
  month, and no fake reviews are ever an option.

Note what is *not* claimed: no competitor traffic, no
"they rank #1 because…" certainty, no promised catch-up date.

## Step 3 — Keyword opportunities (`local-keyword-research`)

From the keyword sheet (sample), volume "not checked"
throughout, priority from evidence:

1. **"how much does botox cost in springfield"** — cost
   intent, no page exists, front-desk question log plus
   competitor publishes prices. New page
   (`local-content-seo` brief, `on-page-seo` structure).
2. **"botox springfield"** — book intent, service page
   exists, sample map-pack snapshot #3 from Springfield
   centre on 2026-01-05. Improve the existing page and
   profile; re-check monthly from the same areas.
3. **"medical weight loss springfield"** — book intent,
   sample snapshot "not in top 20" in the map pack from
   Chatham, recorded honestly. Page exists but is thin;
   competitor gap: Sample Skin Studio does not offer it.
4. **"medspa open saturday springfield"** — near-me intent.
   Fix hours accuracy first; being open at search time only
   helps if Google knows you are open.

Chatham, Rochester and Sherman stay on one "Areas we serve"
hub for now (`local-landing-pages`): the sample data shows
no steady work or reviews from those towns yet, so separate
town pages would fail the swap test. If real jobs and
reviews from a town appear in the sheets, that decision is
revisited with evidence.

## Step 4 — GBP fixes (`google-business-profile`)

From the sample GBP sheet and profile check, in priority
order:

1. **Primary category** confirmed as "Medical spa" — the
   tightest true category. Additional categories kept to two
   true ones. Business name left exactly as the real-world
   name; no city or service keywords added.
2. **Services list** completed from `data/business.json`,
   each with a plain description. No prices or phone numbers
   in custom service names.
3. **Hours** corrected to match `data/business.json`
   everywhere, Saturday 9:00 AM – 2:00 PM (sample), special
   holiday hours `[NEEDS]` from the client.
4. **Description** rewritten within 750 characters, no links,
   promos or prices, answering the common questions customers
   ask — profile details, reviews, photos and the website
   are what Google's AI answers and Ask Maps draw on now
   that public Q&A is retired.
5. **Photos:** real exterior, interior, team and treatment-
   room photos requested from the client `[NEEDS]` — no
   stock or AI images passed off as the real place.
6. **Posts:** one update post about Saturday hours; offer
   and event posts only for real, dated offers.
7. **Links:** booking link and WhatsApp/text chat link added
   where eligible (Google's built-in chat ended in 2024).
   The stale free Google website-builder link found on one
   listing is flagged for replacement.

Performance reading stays honest: the sample 28-day row
shows calls and direction requests as recorded; bookings
"not shown" stays "not shown". One period is a baseline,
not growth.

## Step 5 — The 30-day plan

- **Week 1:** intake gaps closed (`[NEEDS]` chased), sheets
  under `data/` completed, `local-seo-master` audit and
  skill order delivered, `local-seo-audit` run against the
  audit checklist.
- **Week 2:** `competitor-analysis`,
  `local-keyword-research`, `google-business-profile` fixes
  approved and applied, `review-management` reply templates
  and policy-safe asking started (ask every customer the
  same way; no incentives, gating or quotas).
- **Week 3:** `on-page-seo` fixes on core pages,
  `technical-seo` checks (checked findings only, the rest
  "not checked"), `local-citation-nap` mismatches fixed on
  core listings and verified live before dating them fixed,
  `local-content-seo` plan with the Botox cost page first,
  `schema-seo` LocalBusiness/Service/FAQ markup from real
  facts only.
- **Week 4:** `local-landing-pages` decision recorded (hub
  page, no town pages yet), `local-link-building` genuine
  local mention targets, `conversion-optimization` friction
  fixes on the booking path, `local-seo-strategy`
  30/60/90-day plan, same-conditions rank re-check and
  monthly report via `seo-analytics-reporting` using
  `data/reporting-templates/monthly-report-template.md`,
  buffer for approvals.

## Step 6 — Report excerpt (`seo-analytics-reporting`, sample data)

> **Summary (sample).** In the 28 days to 2026-01-28, your
> Google profile recorded 96 calls, 41 direction requests
> and 212 website clicks. You have 148 Google reviews at
> 4.7 as of 2026-01-31, with 9 new reviews this month and
> replies done 9 of 9. For "botox springfield" you were #3
> in the map pack from Springfield centre on 2026-01-05;
> that is one snapshot from one area, not a trend, and
> position will differ from other streets because distance
> is part of Google's model. Main gaps: no page answers
> Botox cost questions, Saturday hours were inconsistent
> across listings (now fixed), and Example Rival Spa leads
> on reviews, 212 to 148 as of 2026-01-05.
>
> **Honest limits.** No one can guarantee a map-pack
> position, and there is no way to pay Google for a better
> local ranking. This month's work makes the profile
> complete, the listings consistent and the content answer
> real questions. We re-check the same keywords from the
> same areas monthly and report exactly what we see,
> including when numbers go down.

## What made this example honest

- The business, competitors and every number are labelled
  fictional sample data at the top, before any figures appear.
- Search volume stayed "not checked"; priority came from
  recorded evidence instead of invented demand.
- Rank was one dated snapshot from a named area, "not in
  top 20" was recorded plainly, and distance was explained.
- Unverified facts are `[NEEDS]`, missing metrics are
  "not shown", and no ranking or result is promised.
