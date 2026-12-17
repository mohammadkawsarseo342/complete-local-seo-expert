# Keyword Data Sheet — Real Searches, Honest Numbers

One sheet per client. This feeds the local-keyword-research and
local-content-seo skills.

## The no-invented-volume rule (read first)

**Search volume comes from a real keyword tool, or it does
not exist in this sheet.** If no tool was checked, the volume
cell says "not checked" — never a guessed number, never a
range that "feels right", never a number Claude made up.
An invented volume quietly decides what you build first,
which means you build the wrong page with total confidence.

The same rule covers position: record a ranking only if
someone actually searched and saw it, with the date and the
conditions (see `data/reporting-templates/rank-tracker.md`). Otherwise the
cell says "not checked".

No volume data is not a dead end. Customer questions from
calls, messages and reviews are real demand evidence, and
the priority column below can be set from customer value
until a tool is checked.

## The sheet

Client: [business name] · Main city / area: [city]
Last updated: [date]

| Keyword / customer question | Intent | City / area | Target page (existing or planned) | Search volume (tool + date, else "not checked") | Current position (only if actually checked, with date) | Priority | Source + date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [sample — delete] botox springfield | Book / near me | Springfield | /services/botox (existing) | not checked | Map pack #3, checked 2026-01-05 from Springfield, mobile | High | Manual Google search, 2026-01-05 |
| [sample — delete] how much does botox cost in springfield | Cost | Springfield | No page yet — planned | not checked | not checked | High | Front-desk question log, 2026-01-05 |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

## How to fill each column

- **Keyword / customer question:** the words a customer would
  actually type or say. Keep real questions in question form —
  "how much does X cost in [city]" is a page waiting to be
  written.
- **Intent:** what the searcher wants. Use plain labels:
  *book / near me*, *cost*, *how it works*, *comparison*,
  *best of*, *problem / symptom*. Intent decides the page
  type; a cost question answered with a booking page fails.
- **City / area:** only areas the business really serves,
  from `data/business.json`. Never add a city to chase a keyword —
  no fake service areas, ever.
- **Target page:** the one page that should answer it, or
  "no page yet — planned". One keyword, one target page;
  two pages chasing the same search split the signal.
- **Search volume:** tool name, figure and date together
  ("[tool], 2026-01-05"), or "not checked". Tools disagree
  with each other, which is exactly why the source travels
  with the number.
- **Current position:** map pack and organic are different
  lists — say which one. Position also changes with the
  searcher's location, so note where the check was done
  from. Full rules in `data/reporting-templates/rank-tracker.md`.
- **Priority:** High / Medium / Low, set by customer value,
  competitor gaps (see `data/competitor-analysis-templates/competitor-data-sheet.md`)
  and whether a page already exists — not by invented volume.
- **Source + date:** where this row came from: a tool, a
  manual search, the client's question log, review themes.
  Every row, every time.

## Where keyword ideas honestly come from

- Questions customers ask on calls, messages and at the desk.
- Themes in the client's own reviews
  (`data/reporting-templates/review-tracker.md`).
- Services in `data/business.json` × real service areas.
- Competitor services and pages you actually saw.
- A keyword tool, if the client has one — recorded with its
  name and date.

If a row has no source, it is a guess. Delete it or go and
check.
