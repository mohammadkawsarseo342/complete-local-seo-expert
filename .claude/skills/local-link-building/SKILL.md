---
name: local-link-building
description: Earn genuine local links and mentions — chamber, associations, suppliers, sponsorships, local news and community pages — and keep citation hygiene in the core set, without paid schemes or invented memberships. Use when the user asks "local link building", "get local backlinks", "local mentions", "build local authority", "sponsorship links" or wants prominence improved honestly.
---

# Local Link Building

## When to use it

When a business needs prominence — the third part of Google's local model alongside
relevance and distance — earned from genuine local presence: links, articles,
directories and reviews. Citations today are a hygiene and trust factor, not a numbers
game: hundreds of generic directories is outdated advice and rarely moves the map pack,
while inconsistent name, address and phone (NAP) on major platforms hurts trust and can
create duplicates that risk suspension. Consistent facts are also what AI answers verify
before naming a business; ChatGPT local answers lean on web search, directories and
reviews. Citation cleanup itself belongs to local-citation-nap; this skill earns the
mentions and links beyond the core set.

## Inputs needed — do not guess

Read `data/business.json` first — it holds the one canonical NAP string and the real
business name. Then collect only what can actually be checked:

- Current citation and mention log in `data/schema-templates/citation-tracker.md`, with
  platform, URL, date checked and NAP as shown; unchecked = "not checked"
- GBP details in `data/schema-templates/gbp-data-sheet.md` and the website
  footer/contact NAP, copied exactly
- Real local connections: chamber, trade associations, sponsorships actually funded,
  suppliers, partners, schools, charities and community involvement the business
  genuinely has
- Competitor link and mention presence from `data/competitor-analysis-
  templates/competitor-data-sheet.md`, only where rows are dated and sourced
- Assets worth linking to: real service pages, guides answering real questions, genuine
  local data the business itself holds

Never invent a listing, mention, membership or sponsorship. Empty field = ask, and
sample rows stay labelled as sample.

## Exact steps

1. **Fix the canonical NAP first.** Agree one exact name, address and phone format from
   `data/business.json`. The business name is the real-world name only — adding city or
   service keywords to the GBP name violates Google's guidelines and risks suspension,
   however strongly practitioner surveys associate name keywords with ranking. Every
   earned listing must match this string exactly.
2. **Confirm the core set is clean.** Before chasing links, verify GBP, own website,
   Apple Business Connect, Bing Places, Facebook, key review platforms and main industry
   directories via local-citation-nap. Bing Places and Yelp matter beyond Google because
   ChatGPT local answers draw on them. Remove links to shut-down services — free Google
   website-builder sites closed in 2024 — and point every profile at the real website.
3. **Map real relationships to targets.** For each genuine connection, name the honest
   route: member directory listing, supplier "where to buy / installers" page, partner
   page, sponsored team or event page the business really funds, local news story about
   something real. No relationship, no target — do not manufacture one.
4. **Create link-worthy local content.** With local-content-seo, publish pages locals
   would reference: a genuinely useful local guide, answers to real customer questions,
   or the business's own real data with method and date stated. No invented statistics,
   awards or "best in town" claims.
5. **Do outreach like a neighbour, not a spammer.** Short, personal, specific: who you
   are, the real connection, the exact page suggested and why it helps their readers.
   Never buy links, join link schemes, offer fake sponsorships, or trade reviews for
   links — review incentives breach Google policy and the FTC Consumer Reviews rule
   (effective October 21, 2024).
6. **Value unstructured mentions too.** Name and town in a local article, podcast, event
   listing or community page — even without a link or formal citation — supports entity
   recognition and AI-answer visibility. Record them the same way; do not claim a link
   where only a mention exists.
7. **Record everything.** For each target and result: platform, URL, date contacted or
   checked, NAP as shown, status (live / requested / declined / not checked). A
   submitted request is not an earned link until seen live. This log feeds seo-
   analytics-reporting so reports claim only what was verified, with date and source.

## Output

- An authority target list from real local connections, each with the honest route to
  the mention and its owner
- An outreach log: target, contact route, date, reply, result
- A live-mentions log with URLs and dates seen, split into linked citations, unlinked
  mentions and pending requests
- A "not checked" list for platforms or competitors not examined

## Quality bar

- One canonical NAP everywhere, matching `data/business.json`, GBP and the website
  character for character.
- No fake addresses, P.O. box or virtual office presented as a storefront, and no
  keyword-stuffed business name.
- Every claimed link or mention has a URL and a date it was seen; pending work is never
  reported as earned.
- Authority is earned from real presence; nothing bought, swapped or invented, and no
  promised ranking effect — distance and competitors stay outside anyone's control.
- Hours shown on listings are accurate, regular and special.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client wants 200 directory submissions | Explain hygiene over volume; spend effort on the core set and genuine local mentions instead. |
| No local connections to earn mentions from | Start with chamber, associations and suppliers the business already uses; never invent a sponsorship to look established. |
| A site offers a paid "local link package" | Decline paid link schemes; earn the mention through a real relationship or useful content, or skip it. |
| Competitor has mentions we cannot match | Check the competitor sheet's dates and sources first; copy the honest route (real membership, real story), never the claim. |
| Listing shows old address or wrong phone | Fix through local-citation-nap, log submission and confirmation dates separately, re-check until seen live. |
