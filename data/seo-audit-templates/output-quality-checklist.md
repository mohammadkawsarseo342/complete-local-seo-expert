# Output Quality Checklist — Check Before You Use or Send

Run this on **any** output from these skills before you
publish it, send it to a client, or act on it. Two ways:

1. **Yourself:** read the output with this list open, tick
   each box.
2. **With Claude:** paste the output back with this file and
   say "Check this output against every box. List each
   failure with the exact sentence quoted. Do not rewrite yet."

A box you cannot verify is a failed box. Fix it or mark it
"not checked" — never ship it as fact.

---

## Facts

- [ ] Every business fact (name, address, phone, hours,
      services, prices, areas) comes from `data/business.json`
      or a filled data sheet — or is marked `[NEEDS]`.
- [ ] No invented ranking, map-pack position or organic
      position. Every position shown was actually checked,
      with date, area checked from, and conditions.
- [ ] No invented search volume. Volume appears only with
      the tool name and date, or as "not checked".
- [ ] No invented review count, rating, GBP metric, traffic
      figure or result. Counts match the tracker sheets.
- [ ] Competitor facts come from the competitor sheet, with
      the date they were seen — not from memory.
- [ ] Staff names, qualifications, photos and testimonials
      are real and the client approved using them.
- [ ] Sample or example data is clearly labelled as sample.

## Honesty

- [ ] No sentence guarantees or promises a ranking, map-pack
      place, review count or result. Words to hunt for:
      *guarantee, will rank, #1 in [city], ensure, boost by
      X%, dominate*.
- [ ] Every number carries its date and source. Counts carry
      a denominator where one exists ("replies done 9 of 9",
      "mentioned in 4 of 30 answers").
- [ ] Rank movement is described as snapshot vs trend
      honestly: same keyword, same area, same conditions,
      or the rounds are called not comparable.
- [ ] Distance is explained where it limits results, not
      hidden. No promise to overcome proximity.
- [ ] Nothing suggests buying, faking, gating or
      incentivising reviews, stuffing keywords into the
      business name, or creating fake locations.
- [ ] Anything not actually checked is marked "not checked",
      not quietly assumed.

## NAP and local accuracy

- [ ] Name, address and phone are identical everywhere they
      appear in the output, matching `data/business.json`
      character for character.
- [ ] The business name is the real-world name only — no
      added city or service keywords.
- [ ] Only real service areas are named. No fake locations,
      virtual offices or areas the business does not serve.
- [ ] Hours include special/holiday hours where relevant,
      and match the Google profile.
- [ ] Schema / JSON-LD, if present, matches the visible page
      and the Google profile, with no self-serving
      AggregateRating or Review markup and no copied Google
      rating.
- [ ] City or service-area pages pass the swap test: real
      local proof, not town-name-swapped copy.

## Clarity

- [ ] The direct answer is in the first 2 lines.
- [ ] Headings are real customer questions or clear labels,
      not clever slogans.
- [ ] No filler phrases. Hunt and delete: *in today's
      fast-paced world, look no further, we pride ourselves,
      state-of-the-art, cutting-edge solutions, your one-stop
      shop, nestled in the heart of, when it comes to, it is
      important to note, unlock, elevate, delve, landscape,
      game-changer*.
- [ ] Specific beats vague: real service names, real city,
      real dates and numbers from the sheets.
- [ ] One clear next step (call, book, visit) with the real
      phone number or link from `data/business.json`.
- [ ] A business owner with no SEO knowledge can understand
      every sentence. Jargon is explained or removed
      .

---

## If any box fails

Do not fix it silently and do not send it anyway. Send the
output back to Claude with the failed item quoted:

```text
This output failed the quality checklist:
- [quote the failed checklist item]
- The problem sentence is: "[exact sentence]"
Fix only that. Keep everything else unchanged. If the fact
is not in data/business.json or the data sheets, replace it with
[NEEDS] or "not checked" — do not invent a replacement.
```

Repeat until every box passes. That loop — generate, check,
quote the failure, fix — is what turns average AI output
into output you can put your name on.
