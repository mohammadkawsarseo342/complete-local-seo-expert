# Client Intake — Collect This Before Running Any Skill

Expert output needs real local data. Collect everything
below from the client **before** you run a skill, put it
into `data/business.json` and the data sheets, and Claude will
never need to guess.

**The rule: an empty field means ask the client. It never
means invent.** If the client does not answer, leave the
field empty and let the skills mark it `[NEEDS]`.

Never ask for a password in chat or email. Profile access is
granted by the client through Google's own user-management
screen, or the client shares screenshots of the performance
data instead.

---

## 1. Business facts (go into `data/business.json`)

| Field | Client's answer |
| --- | --- |
| Exact business name (real-world name, as on the sign) | |
| Street address and suite | |
| City, state, ZIP | |
| Phone number (the one customers should call) | |
| Website URL | |
| Opening hours, each day | |
| Special / holiday hours coming up | |
| Year founded (only if the client confirms it) | |
| Owner / main provider name and title | |
| Short description in the client's own words | |
| Do customers visit this address, or do you go to them? | |

## 2. Google Business Profile ownership and access

| Question | Client's answer |
| --- | --- |
| Google Business Profile URL | |
| Who owns the profile (name + Google account)? | |
| Can they add us as a manager through Google? | |
| Is the profile verified? (Verification is often by video now; unverified edits do not show) | |
| Primary category currently shown | |
| Booking link, if any | |
| WhatsApp / text chat number, if they want one shown | |

## 3. Services and areas

| Service (exact name the client uses) | Price if public | Notes (who it is for, how long it takes) |
| --- | --- | --- |
| | | |
| | | |
| | | |

- Prices only if the client publishes them or agrees to
  publish. If prices are "call for a quote", write that —
  do not estimate.
- Areas really served, exactly as the client defines them.
  No area goes on this list to chase a keyword:

| City / area | Served? (yes/no) | Steady work there? Any proof (jobs, reviews from there)? |
| --- | --- | --- |
| | | |
| | | |

## 4. Competitors the client names

The ones they actually lose customers to — not a list you
invent. (You will add map-pack rivals you observe yourself
to the competitor sheet, labelled as observed.)

1.
2.
3.

- Questions customers actually ask, in their words — from
  calls, messages, front desk, reviews:
  1.
  2.
  3.
  4.
  5.
- What makes customers choose this business? (Client's
  words, specific — not "quality service".)

## 5. Review profiles

| Platform | Profile URL | Who controls it? | Review link / QR in use? |
| --- | --- | --- | --- |
| Google | | | |
| Facebook | | | |
| Yelp | | | |
| Industry site: | | | |
| Other: | | | |

- How are reviews asked for today? (Must be policy-safe:
  ask every customer the same way for an honest review.
  No incentives, no gating, no quotas — see
  `data/reporting-templates/review-tracker.md`.)

## 6. Website and listings

| Item | Client's answer |
| --- | --- |
| Website URL and who can edit it | |
| Service pages that already exist (URLs) | |
| Facebook / Instagram / other social profiles | |
| Apple Maps (Apple Business Connect) listing? | |
| Bing Places listing? | |
| Industry directories they are listed on | |
| Local associations, chamber, sponsorships, press | |

## 7. Rules and approvals

- What must **never** be claimed? (e.g. no prices, no
  before/after photos, no medical claims, no staff photos,
  a person who must not appear in content)
- Who approves content and profile changes before they go
  live? Name + how to reach them:
- How fast do they usually approve? (Same day / few days)
- Anything seasonal — offers, events, holiday hours — with
  exact dates? Only confirmed ones:

---

## Message to send the client

Copy, adjust the brackets, send as one message:

```text
Hi [name], before I start the local SEO work, I need a few
facts from you so everything we publish is accurate and
based on your real data.

Could you please confirm:
1. Exact business name, address, phone and opening hours
   (including any holiday hours coming up)
2. Your main services, and prices if you are happy to
   publish them
3. Cities/areas you really serve, and where most of your
   work comes from
4. A link to your Google Business Profile, and who owns it
   (I will ask you to add me through Google's own access
   screen — never send a password)
5. Links to your Facebook, Instagram, Yelp and any other
   listings you know of
6. Your top 3 competitors — the ones you lose customers to
7. The questions customers ask you most often
8. Anything we must never claim or publish
9. Who approves changes before they go live

If anything is easier by phone, we can do a 15-minute call
instead. Thank you!
```

## After the client replies

1. Fill `data/business.json` from the answers — copy
   facts exactly, do not "improve" names, hours or prices.
2. Start the data sheets: competitor, keyword, review,
   rank, GBP and citation. Record only what you check,
   with dates.
3. Anything still blank stays blank. Note it here as an
   open question; the skills will flag it `[NEEDS]`.
4. Only then start the local-seo-audit skill — see
   `data/seo-audit-templates/starter-prompts.md` for a
   copy-paste prompt for each skill.
