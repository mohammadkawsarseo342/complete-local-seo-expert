# Citation Tracker — Where the Business Is Listed, and Whether It Matches

One sheet per client. This feeds the local-citation-nap skill. A citation is any place the business
name, address and phone (NAP) appear online: directories,
maps, review sites, social profiles, local mentions.

## The modern rule: accuracy over volume

Citations today are a hygiene and trust factor, not a
numbers game. Hundreds of generic directory listings is
outdated advice and rarely moves the map pack. What hurts
is **inconsistent** NAP on major platforms: it confuses
customers, muddies which business is which, and can create
duplicate listings — a suspension risk on Google.

So this tracker covers a core set, checked properly:

- Google Business Profile
- The business's own website (NAP in footer and contact
  page, matching the Google profile exactly)
- Apple Business Connect (Apple Maps / Siri)
- Bing Places (also feeds other search and AI answers)
- Facebook and other real social profiles
- Key review platforms for the trade (Yelp and similar)
- Main industry directories the trade actually uses
- Genuine local mentions: local news, associations, chamber
  of commerce, sponsorships. A mention without a formal
  listing still counts — it helps customers and AI answers
  verify the business is real.

Data aggregators exist, but they sit below core accuracy in
priority. Fix the core set first; add a listing only where
real customers or the trade actually look.

## The one canonical NAP

Copy this from `data/business.json`. Every listing must match it
character for character — same name spelling, same street
format, same phone format. Decide once, use everywhere.

Canonical name: [exact business name]
Canonical address: [street, suite, city, state ZIP]
Canonical phone: [phone]
Canonical website: [website]

Never add city or service keywords to the business name on
any listing. The name is the real-world name only; keyword-
stuffed names break Google's guidelines and risk suspension.

## The tracker

Client: [business name] · Last full check: [date]

| Platform / directory | Listing URL | NAP shown there | Matches data/business.json? (yes/no) | Date checked | Fix status | Date fixed |
| --- | --- | --- | --- | --- | --- | --- |
| [sample — delete] Yelp | yelp.com/biz/example | Example Glow Med Spa, 123 Main St, (555) 014-2200 | No — old street format, suite missing | 2026-01-06 | Fix requested | |
| Google Business Profile | | | | | | |
| Own website (footer + contact) | | | | | | |
| Apple Business Connect | | | | | | |
| Bing Places | | | | | | |
| Facebook | | | | | | |
| | | | | | | |
| | | | | | | |

## How to use it

- **Check by opening the listing.** Record the NAP exactly
  as shown, not as you hope it is. Not opened = "not checked"
  in the date column, and no yes/no claimed.
- **Matches?** Yes only if name, address and phone all match
  the canonical NAP. One wrong digit is a no.
- **Fix status:** use plain states — *not started*, *fix
  requested [date]*, *waiting on platform verification*,
  *fixed*, *duplicate — merge/removal requested*,
  *cannot edit — no access*. Date fixed only when you have
  re-opened the listing and seen the correction live.
- **Duplicates:** if a second listing for the same business
  exists, add it as its own row and flag it. Duplicates
  split reviews and confuse customers; merging or removing
  them is real work, not admin trivia.
- **Stale links:** free Google website-builder sites shut
  down in 2024. If any listing still links to one, flag it
  for replacement with the real website.
- **Re-check quarterly**, and immediately after any move,
  phone change or name change — update `data/business.json`
  first, then every row here.

## What "done" looks like

Every core listing checked on a known date, NAP matching
exactly, duplicates flagged, fixes dated when verified
live. Not a count of listings — a state of accuracy.
