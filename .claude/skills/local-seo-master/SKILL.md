---
name: local-seo-master
description: Orchestrate the complete local SEO pack — read business data, audit completeness, decide which of the 16 skills run in what order, and refuse to proceed on guessed data. Use when the user asks "run local SEO", "start local SEO for this client", "local SEO plan", "what should we do first", "audit everything", or "complete local SEO".
---

# Local SEO Master

Better Data. Better Skills. Better Answers. This is the
orchestrator for all 16 skills: it reads the data, audits
completeness, sequences the right skills, and stops work
that would rest on guessed data. Google's local model is relevance, distance
and prominence; distance is largely uncontrollable, there
is no way to pay for better local ranking, and no skill in
this pack ever guarantees a ranking or result.

## When to use it

At the start of every engagement, on takeover, quarterly,
and after a move, rebrand or service change. Use it whenever the user asks for "local SEO"
without naming a part, asks what to do first, or wants
several skills run together. If the request is clearly one
specialist job and its data is already complete, hand
straight to that skill and say why.

## Inputs needed — do not guess

Read these exact paths first, before saying anything about
the business. Empty field = ask the client, never invent:

- `data/business.json` — canonical name, address or service
  area, phone, website, hours, categories, services, areas
- `data/business-example.json` — format reference only;
  sample values are never mixed into real data
- `data/keyword-research-templates/keyword-data-sheet.md`
- `data/keyword-research-templates/starter-prompt-list.md`
- `data/competitor-analysis-templates/competitor-data-sheet.md`
- `data/seo-audit-templates/audit-checklist.md`
- `data/seo-audit-templates/client-intake.md`
- `data/seo-audit-templates/output-quality-checklist.md`
- `data/seo-audit-templates/starter-prompts.md`
- `data/reporting-templates/audit-report-template.md`
- `data/reporting-templates/monthly-report-template.md`
- `data/reporting-templates/rank-tracker.md`
- `data/reporting-templates/review-tracker.md`
- `data/schema-templates/schema-examples.md`
- `data/schema-templates/gbp-data-sheet.md`
- `data/schema-templates/citation-tracker.md`

Never invent rankings, review counts, ratings, search
volume, traffic, results or statistics. Data counts only
from an actually checked source with date and source;
untested = "not checked"; no fake locations, ever.

## Exact steps

1. **Audit completeness first.** For each file above mark
   complete, partial, empty or not checked, with last date
   and source. Score by filled/total fields only, e.g.
   "citations 4 of 12 checked" — never an invented health
   score, grade or percentage without its count.
2. **Check business.json field by field.** Confirm name
   (real-world name only, no keyword stuffing), address or
   service area, phone, hours including special hours,
   categories and services match what the client confirms
   today, not an old listing. Contradictions between files
   are listed, not silently resolved.
3. **Apply the gate.** If business.json core fields are
   empty, stop: send the exact empty fields as questions
   using `data/seo-audit-templates/client-intake.md`. Do
   not fill them from a directory and call it confirmed,
   and do not run downstream skills on guessed data.
4. **Sequence the 16 skills by dependency.** Default order:
   local-seo-master → local-seo-audit → competitor-analysis
   → local-keyword-research → local-seo-strategy →
   google-business-profile → on-page-seo → technical-seo →
   schema-seo → local-landing-pages → local-content-seo →
   local-citation-nap → review-management →
   local-link-building → conversion-optimization →
   seo-analytics-reporting. Skip a skill only with a stated
   reason; move one earlier only if its inputs are complete.
5. **Map each skill to its data.** competitor-analysis needs
   the competitor sheet; local-keyword-research needs the
   keyword sheet plus GBP/Search Console/customer evidence;
   google-business-profile needs the GBP data sheet;
   review-management needs the review tracker; reporting
   needs dated rank and review rows. A skill whose sheet is
   empty is "blocked — collect data", not run from memory.
6. **Set the honest baseline.** Ranks only from checks
   actually run, dated, with source and search point/area,
   in `data/reporting-templates/rank-tracker.md`. Map pack
   and local organic are different mixes; proximity makes
   rank a range by searcher location, never one number.
7. **Run one skill at a time, verify each output** against
   `data/seo-audit-templates/output-quality-checklist.md`
   before the next starts. Log what changed, when, and who
   approved it, so before/after claims stay honest.
8. **Close with reporting.** Findings go into
   `data/reporting-templates/audit-report-template.md` or
   `data/reporting-templates/monthly-report-template.md`
   using only checked numbers; unavailable data is marked
   unavailable, never estimated.

## Output

- A completeness audit: every data file marked complete,
  partial, empty or not checked, with dates and sources
- A sequenced run plan naming which of the 16 skills run,
  in what order, which are blocked and on what data
- A missing-data list with an owner per item (client
  provides / you check / tool export needed)

## Quality bar

- Every number traces to a checked source with date;
  untested = "not checked"; empty = ask, never invent.
- No ranking guarantees, no paid-ranking claim, distance
  explained rather than promised away.
- No fake locations, stuffed names, bought/fake/gated reviews,
  or self-serving AggregateRating schema.
- Sample data is always labelled sample, never the client's.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| business.json mostly empty | Stop. Send exact empty fields as intake questions; run no downstream skill. |
| User wants recommendations now | Give only fixes proven by checked data; everything else waits for its data. |
| Sheets filled but undated | Treat rows as unverified; re-check or mark "date unknown". |
| Client quotes ranks from memory | Record "client-reported, not checked"; run a real dated check for the baseline. |
| Pressure to guarantee #1 | Refuse plainly; offer relevance/prominence work and honest range reporting. |
