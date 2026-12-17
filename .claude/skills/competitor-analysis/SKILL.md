---
name: competitor-analysis
description: Analyze nearby competitors from the competitor data sheet to find real, fixable gaps — categories, services, areas, dated reviews and content — separating fixable gaps from structural advantages. Use when the user asks "competitor analysis", "analyze our competitors", "why do competitors rank above us", "what are competitors doing better", or "find local SEO gaps".
---

# Competitor Analysis

Better Data. Better Skills. Better Answers. Competitor
advice is only as good as the competitor data behind it.
This skill compares the business against nearby competitors
using recorded data only, then separates gaps the business
can actually fix from structural advantages it cannot.
Run local-seo-master/local-seo-audit first; feed findings
into local-keyword-research, google-business-profile and
review-management.

## When to use it

After the data audit, when a client asks why a competitor
shows first, before building service or location pages, and
quarterly to refresh the picture. Use it to choose where to
compete, not to copy a competitor. If the competitor sheet
is empty or undated, collect the data first — analysis on
empty rows is guessing. Compare map pack and local organic
separately; they are different mixes with different winners.

## Inputs needed — do not guess

Read `data/business.json` first (format reference:
`data/business-example.json`), then:

- `data/competitor-analysis-templates/competitor-data-sheet.md`
  — 3–5 named competitors the client actually loses work
  to, same city/service area. No invented competitors
- Per competitor, only what was actually checked, with date
  and source: GBP categories, services, areas named, review
  count and rating on the date checked, website service/
  location pages, visible content topics
- The business's own baseline from business.json and
  `data/schema-templates/gbp-data-sheet.md`
- `data/reporting-templates/review-tracker.md` and
  `data/reporting-templates/rank-tracker.md` rows if they
  exist, so comparisons carry their dates and search area
- `data/keyword-research-templates/keyword-data-sheet.md`
  if filled, for terms competitors visibly target

Never invent competitor numbers: no guessed review counts,
ratings, rankings, traffic, volume or results. A field
nobody checked stays "not checked" in the sheet.

## Exact steps

1. **Verify the sheet before analysing.** Every row needs a
   date checked and source. Undated/unsourced rows are
   marked unverified and excluded from conclusions until
   re-checked. Note where ranks were searched from —
   proximity means a competitor's rank from their doorstep
   says little about yours; report rank as a range.
2. **Compare categories.** Each competitor's primary and
   secondary GBP categories beside the business's own.
   Practitioner consensus (Whitespark survey, expert
   opinion, not Google weights) ranks primary category the
   strongest controllable map-pack factor. A relevant
   category the business qualifies for but lacks is a
   fixable gap — only if it really offers that service.
3. **Compare services and areas.** Map services/areas on
   competitor profiles and pages against business.json.
   Flag services offered but never listed, areas really
   served but never named. Never recommend fake locations,
   virtual offices, or areas not genuinely served.
4. **Compare reviews with dates.** Counts and ratings
   exactly as recorded, with check dates. Themes only from
   review text actually read. Do not estimate review
   velocity unless dated counts support it. A competitor
   with far more reviews is structural for now; the answer
   is a policy-safe ask process, never bought/fake reviews.
5. **Compare content and prominence.** Competitor service,
   location and guide pages actually seen, with URLs, plus
   visible links, articles, directory and local mentions.
   Topics customers ask about with no page here become
   keyword candidates, not automatic pages. Copy-paste
   city-swap competitor pages are doorway/scaled-content
   abuse, not a model to follow.
6. **Separate fixable from structural** using Google's
   relevance, distance, prominence model. Fixable: missing
   category, unlisted service, no page for a real service,
   unanswered reviews, thin photos, wrong hours. Structural:
   competitor closer to the searcher (distance, largely
   uncontrollable — never promise to overcome it), older
   profile, years of reviews. A keyword-stuffed competitor
   name is a guideline/suspension risk to note, never copy:
   the name must be the real-world name only.
7. **Rank opportunities by evidence.** Order fixable gaps
   by how directly data supports them and how cheap they
   are to close. No invented impact scores, traffic
   promises or ranking guarantees.
8. **Update the sheet.** Write every newly checked fact back
   into `data/competitor-analysis-templates/competitor-data-sheet.md`
   with today's date and source for the next comparison.

## Output

- A comparison table: business vs each competitor on
  categories, services, areas, dated reviews and content
- Two lists: fixable gaps with evidence, and structural
  advantages to compete around, not chase
- An updated competitor data sheet with dates and sources
  on every row used, unchecked fields marked "not checked"

## Quality bar

- Every competitor number was actually checked, dated and
  sourced. Untested = "not checked", never a guess.
- Gaps claimed only where the business really offers the
  service or serves the area in business.json.
- Fixable and structural advantages never blurred to make
  the plan sound easier than it is.
- No invented rankings/traffic/volume/results, and no
  promise closing a gap beats a named competitor.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Competitor sheet empty | Stop and collect: open each profile/site, record facts with date/source. |
| Competitor has far more reviews | Structural for now; policy-safe ask process via review-management, never fake reviews. |
| Competitor lists a service you lack | Not a gap. Record and move on; never add services/areas not really offered. |
| Data is months old | Re-check before concluding; label old rows and say comparison may be stale. |
| Client wants competitor traffic | Refuse invented numbers; offer checked categories, services, reviews, pages, dated ranks. |
