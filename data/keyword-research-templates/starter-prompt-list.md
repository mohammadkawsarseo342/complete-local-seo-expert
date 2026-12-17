# Starter Prompt List — Customer Searches to Test by Hand

A starting list of searches real customers plausibly type or
ask an AI assistant, by business type. These are **prompts to
test by hand**, not keyword data: there is no search volume,
ranking or demand figure attached to any line, and none may
be invented. A prompt earns a place on
`data/keyword-research-templates/keyword-data-sheet.md` only
when you have evidence for it — a customer actually asked it,
a review mentions it, a competitor page targets it, or a real
keyword tool (named, with date) reports it.

## How to use this list

1. Replace `[city]` with a real service area from
   `data/business.json` and `[service]` with a service the
   business actually offers. Never test a city the business
   does not serve to chase a result — no fake service areas.
2. Test each prompt by hand: search it on Google (note map
   pack and organic separately) and, for AI visibility, ask
   it in the AI assistants customers use. Record what you
   actually saw, the date, the area you searched from and
   the device — following
   `data/reporting-templates/rank-tracker.md`.
3. Anything you did not test stays "not checked". One test
   is a snapshot, not a trend.
4. Keep the intent label when you copy a prompt to the
   keyword sheet; intent decides the page type.
5. Delete business types that do not apply. Add the client's
   own customer questions at the top — those outrank every
   line here.

Intent labels: **Book / near me** (ready to buy), **Cost**
(price research), **How it works** (learning), **Comparison**
(choosing between options or providers), **Best of**
(shortlisting), **Problem / symptom** (has a problem, may
not know the service name), **Urgent** (needs help now).

---

## Generic local business

- [service] near me — Book / near me
- [service] in [city] — Book / near me
- best [service] in [city] — Best of
- [service] [city] reviews — Comparison
- how much does [service] cost in [city] — Cost
- [service] cost near me — Cost
- [service] open now near me — Urgent
- [service] open Saturday in [city] — Book / near me
- who is the best [service] provider in [city] and why — Best of (AI prompt)
- what should I look for when choosing a [service] provider in [city] — How it works (AI prompt)
- [business type] near [landmark or neighbourhood in city] — Book / near me
- [service] appointment [city] — Book / near me

## MedSpa / medical aesthetics

- med spa near me — Book / near me
- [service] in [city] (e.g. Botox, dermal fillers, laser hair removal) — Book / near me
- best med spa in [city] — Best of
- how much does [service] cost in [city] — Cost
- [service] price per unit [city] — Cost *(only if the client publishes prices)*
- [service] before and after [city] — Comparison
- is [service] safe / what are the side effects — How it works
- how long does [service] last — How it works
- [service] vs [alternative treatment] which is better — Comparison
- med spa open Saturday in [city] — Book / near me
- treatment for [concern: forehead lines / acne scars / unwanted hair] near me — Problem / symptom
- best place for [service] in [city] with good reviews — Best of (AI prompt)
- who offers [service] near [city] and what does it cost — Cost (AI prompt)

## Roofing

- roofer near me — Book / near me
- roofing company in [city] — Book / near me
- best roofing company in [city] — Best of
- roof repair [city] — Book / near me
- emergency roof repair near me — Urgent
- roof leaking what should I do — Problem / symptom / Urgent
- how much does a new roof cost in [city] — Cost
- roof replacement cost [city] — Cost
- metal roof vs shingle roof in [state climate] — Comparison
- how long does a roof last — How it works
- roofing company [city] reviews — Comparison
- free roof inspection [city] — Book / near me *(only if the client really offers it)*
- who can fix a leaking roof in [city] this week — Urgent (AI prompt)

## Landscaping / lawn care

- landscaping company near me — Book / near me
- landscaper in [city] — Book / near me
- lawn care service [city] — Book / near me
- best landscapers in [city] — Best of
- how much does [service] cost in [city] (e.g. yard cleanup, mulch installation) — Cost
- [service] near me (e.g. tree trimming, irrigation repair, hardscaping) — Book / near me
- lawn mowing service near me prices — Cost
- why is my lawn [problem: yellow / patchy / full of weeds] — Problem / symptom
- best time to [seasonal task] in [state] — How it works
- landscaping company [city] reviews — Comparison
- who does spring/fall cleanup in [city] — Book / near me (AI prompt)

## Dentist / dental clinic

- dentist near me — Book / near me
- dentist in [city] — Book / near me
- best dentist in [city] — Best of
- emergency dentist near me — Urgent
- tooth pain what should I do — Problem / symptom / Urgent
- how much does [service] cost in [city] (e.g. dental implant, braces, teeth whitening) — Cost
- [service] dentist [city] — Book / near me
- dentist accepting new patients [city] — Book / near me
- dentist open Saturday in [city] — Book / near me
- [service] vs [alternative] which is better — Comparison
- how often should I get a dental cleaning — How it works
- dentist in [city] that takes [insurance the client confirms] — Book / near me *(only insurers the client confirms)*

---

## Recording what you tested

For every prompt you actually test, add a row to
`data/keyword-research-templates/keyword-data-sheet.md`
(keyword, intent, city, target page, volume "not checked"
unless a named tool was used, position only if seen, source
+ date) and, for rank checks, a row in
`data/reporting-templates/rank-tracker.md`. Prompts you did
not test are not data — leave them here, untested, marked
by their absence from the sheets.
