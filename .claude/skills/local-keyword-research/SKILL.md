---
name: local-keyword-research
description: Find local keyword opportunities from real search data — GBP search terms, Search Console queries, real customer questions and competitor pages — mapping intent and city to pages, volume only from a real tool. Use when the user asks "local keyword research", "find local keywords", "what should we rank for", "keywords for [city]", or "which pages should we build".
---

# Local Keyword Research

Better Data. Better Skills. Better Answers. A keyword list
invented from imagination is not research. This skill builds
opportunities from data the business already generates —
profile search terms, Search Console, customer questions —
plus competitor pages from competitor-analysis. Volume comes
from a real tool or stays "not checked".

## When to use it

After local-seo-master, local-seo-audit and
competitor-analysis; before google-business-profile services,
on-page-seo, local-landing-pages and local-content-seo. Use
it when the client asks what to target, which city pages are
worth building, or why a page gets no local traffic. Re-run
when new GBP or Search Console data is supplied. Map-pack
terms and local-organic terms are planned separately: the
pack rewards relevance/distance/prominence, organic rewards
the page itself.

## Inputs needed — do not guess

Read `data/business.json` first (format reference:
`data/business-example.json`), then:

- `data/keyword-research-templates/keyword-data-sheet.md` —
  existing rows with source, date and volume status
- `data/keyword-research-templates/starter-prompt-list.md` —
  prompts for collecting terms from real sources
- GBP search terms and Search Console queries only if the
  client provides them or grants access, with date range
  and property/profile they came from
- Real customer questions: call notes, messages, review
  text. Ask the client; do not invent "typical" questions
  and present them as real
- `data/competitor-analysis-templates/competitor-data-sheet.md`
  competitor pages with URLs and check dates, and existing
  website pages with URLs
- `data/reporting-templates/rank-tracker.md` dated rows for
  terms already tracked, pack and organic kept separate

Volume, difficulty and traffic only from a real tool export,
named with its date; otherwise "not checked". No ranking
guarantees for any keyword.

## Exact steps

1. **Collect from each real source separately.** GBP terms,
   Search Console queries, customer questions and competitor
   topics in their own groups, each with source and date
   range. Do not merge sources so their origin is lost.
2. **Clean without inventing.** Remove duplicates (brand
   misspellings kept as their own row) and terms for
   services or areas not in business.json. Note removals: a
   term for a service not offered is information, not a target.
3. **Classify intent.** Tag each term hire/buy ("[service]
   near me", "[service] in [city]"), cost, compare, or
   learn/how-it-works, using the customer's wording where
   you have it. Note pack intent vs organic intent.
4. **Map intent + city to one target.** An existing page
   URL, a GBP service entry, or a missing page worth
   building — one clear target per term, no two pages
   chasing the same term. A town earns a city page only
   with steady work there plus town-specific proof (jobs,
   reviews from there, local conditions, permits, travel
   time); apply the swap test — replace the town name and
   if every sentence still holds, it is doorway/scaled-
   content abuse. Other areas go on one "Areas we serve"
   hub. No fake locations, ever.
5. **Record volume honestly.** Fill volume only from a named
   tool export with date. No export = "not checked" in the
   keyword sheet, and the term is judged on other signals.
6. **Score from observed signals.** Relevance to a money
   service, intent strength, and competition actually
   observed (dated competitor pages/profiles and rank rows).
   Show the reasoning per term; no fake volume-based score
   and no invented difficulty or traffic figures.
7. **Prioritise a short list** the business can act on now:
   page exists but weak, service unlisted on GBP, question
   unanswered. State what data would change the order. For
   AI answers: Google says AI Overviews/AI Mode need no
   special optimisation or schema — crawlable site, a page
   per service, complete GBP, accurate facts. ChatGPT local
   answers lean on web search, websites, directories and
   reviews, so consistent facts matter. Test AI answers
   manually with fixed prompts, record date/platform, judge
   trends over months — one answer is a snapshot.
8. **Write back to the sheet.** Every term, source, date,
   intent, city, target page and volume status goes into
   `data/keyword-research-templates/keyword-data-sheet.md`
   so rank checks can measure it later as a range by area.

## Output

- An opportunity list grouped by intent, each term with
  source, date range, city, target page and next action
- A short priority list with observed-signal reasoning shown,
  volume marked real-tool or "not checked"
- An updated keyword data sheet that later rank checks in
  `data/reporting-templates/rank-tracker.md` can measure

## Quality bar

- Every term traces to a named real source with a date;
  invented terms are labelled ideas, never data.
- Volume, difficulty and traffic only from a real tool
  export; otherwise "not checked", never an estimate.
- Targets map to real services and really served areas in
  business.json — no fake locations or services.
- Scoring reasoning is visible; no promise any term will
  rank, convert or bring traffic.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| No GBP/Search Console data | Build from customer questions and competitor pages, label partial, ask for exports by name. |
| Client demands search volume | Ask which tool export to use, or mark "not checked". Never estimate from gut feel. |
| Terms target unserved cities | Remove or park with a note; pages for unserved areas are fake-location SEO — refuse plainly. |
| Two pages target one term | Pick one target, note the other as supporting, record the decision in the sheet. |
| High-volume term, wrong intent | Intent wins: cost/learn terms get a helpful answer, not a sales page. |
