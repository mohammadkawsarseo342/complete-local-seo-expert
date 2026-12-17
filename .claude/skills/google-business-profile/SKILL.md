---
name: google-business-profile
description: Optimize the Google Business Profile from real profile and performance data — categories, services, hours, photos, posts and attributes, with every change logged by date. Use when the user asks "optimize our Google Business Profile", "GBP optimization", "improve our Google listing", "Google Maps ranking", "why are calls down", or "fix our profile".
---

# Google Business Profile

Better Data. Better Skills. Better Answers. Google's local
ranking model is relevance, distance and prominence (its
summary now says "popularity"): relevance is profile match,
distance is proximity and largely uncontrollable, prominence
is how well-known the business is, including review count
and rating. There is no way to pay for better local ranking,
and this skill never promises to overcome distance.

## When to use it

After local-seo-master, local-seo-audit, competitor-analysis
and local-keyword-research, then monthly when new performance
data arrives and after any hours, service or location change.
Practitioner consensus (Whitespark Local Search Ranking
Factors survey — expert opinion, not Google-confirmed
weights) puts primary category as the strongest controllable
map-pack factor, proximity next. That order guides the work;
it is never quoted as a Google weight or percentage.

## Inputs needed — do not guess

Read `data/business.json` first (format reference:
`data/business-example.json`), then:

- `data/schema-templates/gbp-data-sheet.md` — current
  profile as actually seen: name, categories, description,
  services, attributes, hours, photos, posts, links
- GBP performance data the user provides: searches, views,
  calls, direction requests, each with exact date range and
  source export or screenshot. None supplied = performance
  is "not checked", never estimated
- `data/keyword-research-templates/keyword-data-sheet.md`
  for terms worth matching in services and description
- `data/competitor-analysis-templates/competitor-data-sheet.md`
  for dated category gaps; `data/reporting-templates/rank-tracker.md`
  for dated pack/organic baselines
- Real services, areas and hours from business.json —
  empty field = ask, never invent a service or area

Never invent performance numbers, rankings, review counts
or results. No ranking guarantees.

## Exact steps

1. **Record the baseline first.** Log supplied searches,
   views, calls and direction requests with date ranges.
   Compare only like-for-like ranges; a change with no dated
   before/after is an opinion, not a result.
2. **Fix the name rule.** The name must be the real-world
   name only. Keywords in the name may correlate with
   ranking in practitioner surveys, but adding city/service
   keywords violates Google's guidelines and risks
   suspension — flag a stuffed name as a risk to remove,
   never a tactic to copy, including from competitors.
3. **Set categories.** One primary category best matching
   the core service, plus up to 9 additional — few, and
   every one true. This is the main relevance lever; remove
   any category for a service not actually offered.
4. **Complete the relevance fields.** Description up to 750
   characters, no links, promos or prices. Services with
   descriptions (custom names carry no prices or phone).
   Attributes depend on category — tick only true ones.
   Put common customer answers in profile fields and on the
   website: public Q&A retired in late 2025 (Q&A API closed
   Nov 3, 2025), and Google's Ask Maps answers from profile
   details, reviews, photos and website.
5. **Make hours exact.** Accurate regular hours plus
   special/holiday hours, kept current. Practitioner
   consensus: being open at time of search matters, so
   hours are ranking-relevant, not admin trivia. Wrong
   hours also send customers to a closed door.
6. **Photos, posts and links.** Real photos/videos:
   exterior, interior, team, work — counted only if actually
   counted. Posts (update, offer, event; older posts archive
   around 6 months unless a date range is set). Booking
   link, social profiles and a WhatsApp/text chat link where
   eligible — Business Profile chat and call history ended
   July 31, 2024, so never advise using them. Replace any
   stale free Google website link; those sites shut down
   in 2024.
7. **Check service-area setup.** A service-area business has
   one profile, hides its address if customers do not visit,
   lists up to 20 service areas within roughly 2 hours'
   driving of base. Virtual offices and PO boxes are not
   eligible unless staffed in business hours. No fake
   locations or areas, ever; doorway-style area claims are
   removed, not expanded.
8. **Log every change with its date** in
   `data/schema-templates/gbp-data-sheet.md`: what changed,
   old value, new value, date, who made it. Note verification
   status — verification is often by video now, and
   unverified profile edits do not show.

## Output

- A baseline record: supplied performance numbers with date
  ranges, or "not checked" where none was supplied
- A change list applied or proposed, each tied to relevance,
  distance or prominence, with the evidence behind it
- A dated change log for honest before/after comparison at
  the next monthly check

## Quality bar

- Every performance number came from the user, with its date
  range. Untested = "not checked".
- Name is the real-world name; categories and attributes are
  few and true; hours include special hours.
- No outdated advice: no profile chat/call history, no
  public Q&A plan, no free Google website, no stuffed name.
- Distance explained, not promised away; no ranking
  guarantee; sample data, if shown, is clearly labelled.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Calls down, no data supplied | Ask for the performance export with date ranges; do not diagnose from a feeling. |
| Competitor closer to searchers wins | Distance, largely uncontrollable. Improve relevance and prominence; explain it. |
| Name stuffed with keywords | Warn of guideline violation and suspension risk; revert to real-world name. |
| Edits not showing | Check verification first; unverified edits do not show. Complete verification, often video. |
| Old advice in the plan | Remove it: chat ended Jul 31, 2024, Q&A retired late 2025, free sites shut down 2024. |
