---
name: local-content-seo
description: Plan and brief local SEO content from real customer questions, review themes and checked keyword data — service pages, justified city pages and question pages using only verified business facts. Use when the user asks "local content plan", "what should we publish", "blog topics for our area", "content calendar for local SEO", "service page content" or wants content that helps nearby customers choose the business.
---

# Local Content SEO

## When to use it

When a business needs content that helps local customers choose it, not filler with a
town name pasted in. Google's local model is relevance, distance and prominence; content
mainly serves relevance — a crawlable page per real service, answering real questions,
with facts consistent across website, Google Business Profile (GBP) and reviews. That
consistency is also what AI answers verify: Google says AI Overviews and AI Mode need no
special optimisation or schema, just accurate, crawlable facts. ChatGPT local answers
lean on web search, directories and reviews, so consistent facts matter there too. Hand
off profile work to google-business-profile, page structure to on-page-seo and local-
landing-pages, and measurement to seo-analytics-reporting.

## Inputs needed — do not guess

Read `data/business.json` first; compare its shape with `data/business-example.json`
only to see the format — example values are never client facts. Then gather, only from
sources that actually exist:

- Real customer questions: call notes, messages, emails, front-desk memory written down
  by the client. If none are recorded, say so — do not invent "typical" questions and
  present them as real
- Review themes from review-management and `data/reporting-templates/review-tracker.md`:
  what customers praise, complain about, or mention unprompted
- Keyword evidence from `data/keyword-research-templates/keyword-data-sheet.md` and
  prompts in `data/keyword-research-templates/starter-prompt-list.md`, with tool, date
  and source for any volume figure
- Service areas and tiers already decided with the client; content targets core areas
  first, never not-served towns
- Existing pages with URLs, so the plan fills gaps instead of duplicating pages that
  already rank or convert
- Competitor content gaps from `data/competitor-analysis-templates/competitor-data-
  sheet.md` only where rows are dated and sourced

Empty field = ask. No invented local claims, events, awards, prices, statistics or
search volume enter a brief.

## Exact steps

1. **Collect and cluster questions.** Group real questions by service and intent: cost,
   how it works, how long, comparisons, problems, "near me" needs. Keep the customer's
   own wording — it matches how people ask search and AI tools.
2. **Mine review themes.** List repeated praise (proof to feature), repeated complaints
   (questions to answer honestly) and services customers mention that the website barely
   covers. Quote themes, not invented ratings; any review count or score cited carries
   date and source. Never buy, fake, gate or incentivise reviews to create content proof
   — Google policy bans it and the FTC Consumer Reviews rule (effective October 21,
   2024) bans fake and sentiment-conditioned incentivised reviews.
3. **Cross-check keyword data.** Match clusters to rows in the keyword data sheet. Where
   data is missing, mark "not checked" and prioritise by customer evidence instead of
   guessed volume. Never present an estimate as measured.
4. **Build the content map.** Three page types only: service pages (one per real
   service, the backbone), city pages (only where local-landing-pages' test passes —
   real service, real proof, unique content), and question pages or sections. Check each
   planned page against existing URLs to avoid cannibalising a page that already works.
   Map pack and local organic are different mixes; content chiefly supports organic
   relevance and profile consistency, not distance.
5. **Write briefs from business.json facts only.** Each brief: target question or
   service, facts allowed, proof to include (real photos, real reviews with permission
   where needed), internal links, and what must not be claimed. A fact not in
   `data/business.json` is marked "ask client", never invented. The real business name
   only — no keyword-stuffed name.
6. **Set a realistic cadence.** Match output to who writes, photographs and approves.
   Two strong pages a month beat eight thin ones. Sequence: missing money-service pages
   first, then top customer questions, then core-area pages. Seasonal topics only where
   genuine seasonal demand is recorded, with its source.
7. **Add the distribution step.** Keep the GBP services list in sync and post to GBP
   linking the new page where relevant. Put answers in the description, services and
   website: public Q&A was retired in late 2025 and Ask Maps answers from profile,
   reviews, photos and website. Do not plan around removed features — profile chat and
   call history ended July 31, 2024, and free Google sites shut down in
   2024. Record publish dates for seo-analytics-reporting.

## Output

- A content map: service, city and question pages, each tied to its evidence (question
  source, review theme or keyword row)
- One brief per planned page, facts sourced from `data/business.json`, with internal
  links and banned claims
- A dated publishing sequence at a cadence the client can keep
- A "not checked / ask client" list for missing facts and data

## Quality bar

- Every topic traces to a real question, review theme or keyword row — or is labelled an
  untested idea.
- No invented local claims, events, statistics, rankings, review counts or search
  volume; no ranking guarantees.
- City content passes the swap test before it is briefed.
- Facts, hours (regular and special) and name match `data/business.json`, GBP and the
  visible page exactly.
- Cadence is honest about capacity; no plan needing a team the business does not have.
  Check output against `data/seo-audit-templates/output-quality-checklist.md`.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| No recorded customer questions | Start logging them today (calls, messages, front desk). Plan service pages meanwhile; mark question topics provisional. |
| Client wants town pages for everywhere | Apply the swap test; hub page for the rest. Explain doorway-page risk plainly. |
| Keyword sheet is empty | Prioritise by customer and review evidence, mark volume "not checked", fill the sheet before claiming demand. |
| Content published but nothing moves | Check indexing, internal links and whether page one answers the question; then measure with seo-analytics-reporting, not vibes. |
| Brief needs a fact nobody can confirm | Leave it out or mark "ask client". A missing detail beats a wrong claim a customer relies on. |
