# Local SEO Audit Checklist — Check, Date, or Mark "Not Checked"

The full audit checklist for the local-seo-audit skill. Work
top to bottom. For every box, one of three states only:

- **Checked** — you opened the page/profile/listing yourself
  (or the client supplied the data) and recorded the date
  and source.
- **Not checked** — write "not checked" next to the box and
  why (no access, no data, not yet). Never tick a box you
  did not actually verify, and never fill a gap with a
  guessed ranking, review count, rating, search volume,
  traffic figure or result.
- **Not applicable** — write "n/a" and why (e.g. no physical
  storefront, service not offered).

Empty means ask the client (`data/seo-audit-templates/client-intake.md`),
never invent. Findings go into
`data/reporting-templates/audit-report-template.md`; run
`data/seo-audit-templates/output-quality-checklist.md`
before sending anything.

Client: [business name] · Audit date: [date] · Checked by: [name]

---

## 1. Data completeness (check this first)

- [ ] `data/business.json` filled from the client's website
      or the client's own words; empty fields listed as
      questions for the client, not guessed
- [ ] Business name is the real-world name (no added city or
      service keywords)
- [ ] Address, phone, website, hours verified against the
      Google profile and the website
- [ ] Services list matches what the client actually offers;
      prices present only if the client publishes them
- [ ] Service areas are real areas the client serves — no
      fake locations, no keyword-chasing cities
- [ ] Data sheets exist and are dated: keyword
      (`data/keyword-research-templates/keyword-data-sheet.md`),
      competitor (`data/competitor-analysis-templates/competitor-data-sheet.md`),
      GBP (`data/schema-templates/gbp-data-sheet.md`),
      citation (`data/schema-templates/citation-tracker.md`),
      review and rank (`data/reporting-templates/`)
- [ ] Contradictions between files (NAP, hours, services,
      areas) listed, with which source the client confirmed

## 2. Google Business Profile (GBP)

- [ ] Profile exists, is verified, and the client controls
      ownership; manager access granted through Google (never
      a shared password) — or "not checked — no access yet"
- [ ] Primary category is the tightest true category for the
      main service; additional categories few and all true
- [ ] Business name exactly the real-world name
- [ ] Address / service-area setup correct: storefront shown
      only if customers visit; service areas within a
      realistic drive of base
- [ ] Phone number is the number customers should call and
      matches `data/business.json`
- [ ] Website link goes to the real website (not a dead
      Google website-builder link)
- [ ] Hours correct for every day, including special /
      holiday hours
- [ ] Services listed with descriptions matching
      `data/business.json`; prices only if published
- [ ] Attributes set, and every attribute is true
- [ ] Description accurate, no keyword stuffing, no claims
      the client cannot support
- [ ] Real photos of the place, team and work; recent, not
      stock passed off as real
- [ ] Posts recent and useful, or marked "not checked /
      none posted"
- [ ] Booking link / chat link works, if the client uses one
- [ ] No duplicate profiles for the same business (or
      duplicates flagged for merge/removal)
- [ ] GBP performance numbers recorded in
      `data/schema-templates/gbp-data-sheet.md` with date
      range, or "not checked — no access yet"

## 3. Website / on-page SEO

- [ ] Homepage states who, what and where (real city/area)
      in the title, H1 and opening text
- [ ] One page per money service, targeting one search
      intent each; no two pages chasing the same keyword
- [ ] Title tags and meta descriptions unique, accurate, no
      stuffed city/service lists
- [ ] Headings answer real customer questions where the page
      is informational
- [ ] NAP in footer and contact page matches
      `data/business.json` character for character
- [ ] Phone number is click-to-call on mobile; booking /
      contact path visible without hunting
- [ ] Service pages name real service areas only
- [ ] Prices, offers and claims match what the client
      confirmed; nothing invented
- [ ] Images are real or clearly illustrative, with
      descriptive alt text; no fake before/after
- [ ] Internal links connect service, area and supporting
      content pages sensibly

## 4. Technical SEO

- [ ] Site loads over HTTPS with no certificate warnings
- [ ] Pages are indexable (no accidental noindex / robots
      blocks on money pages) — or "not checked" if no access
      to Search Console / site backend
- [ ] Mobile layout usable: text readable, tap targets work,
      no horizontal scrolling
- [ ] Page speed checked with a named tool + date, or
      "not checked" (no invented scores)
- [ ] No broken key pages (404s on service/contact pages),
      redirect chains or dead menu links found in checks
- [ ] Sitemap exists and lists the real pages; submitted in
      Search Console if access exists, else "not checked"
- [ ] One canonical version of each page (www/non-www,
      trailing slash) — duplicates noted, not assumed
- [ ] Analytics / Search Console access confirmed, or
      recorded as missing (no traffic numbers without it)

## 5. Citations / NAP consistency

- [ ] One canonical NAP taken from `data/business.json`
- [ ] Core listings checked by opening each one and recorded
      in `data/schema-templates/citation-tracker.md` with
      dates: Google profile, own website, Apple Business
      Connect, Bing Places, Facebook, key review and
      industry sites for the trade
- [ ] Every mismatch listed with the exact wrong text
- [ ] Duplicates flagged as their own rows
- [ ] Stale links (old phone, old address, dead website)
      flagged
- [ ] Listings not opened are marked "not checked" — no
      yes/no claimed for them

## 6. Reviews

- [ ] Rating and review count per platform recorded with
      date checked in
      `data/reporting-templates/review-tracker.md`
- [ ] Reply rate recorded as X of Y; unanswered reviews
      listed, especially negative ones
- [ ] Review themes tallied from actual reviews (praise and
      complaints, with counts)
- [ ] How reviews are asked for today is policy-safe: every
      customer asked the same way; no incentives, gating,
      quotas, or fake/bought reviews — ever
- [ ] Review link / QR code exists and points to the right
      profile (`google_review_link` in `data/business.json`)
- [ ] Competitor review counts compared only from dated
      competitor-sheet rows

## 7. Content

- [ ] Content maps to real customer questions and keyword
      rows with evidence (question log, reviews, tool data
      with name + date) — volume "not checked" where no tool
      was used
- [ ] Cost, how-it-works and comparison questions answered
      honestly where the client allows (price factors if
      exact prices are not published)
- [ ] No page claims a service, price, area, qualification
      or result not in `data/business.json`
- [ ] Content is specific to this business (real staff, real
      process, real photos) — not generic filler
- [ ] Outdated pages (old offers, old hours, departed staff)
      listed for update or removal
- [ ] Each content item has one clear next step (call, book,
      visit) with the real phone/link

## 8. Links / local authority

- [ ] Existing genuine mentions recorded (associations,
      chamber, local news, sponsorships, suppliers) — only
      ones actually found, with URLs and dates
- [ ] Industry directories the trade actually uses checked
      for presence and accuracy
- [ ] No bought link schemes, fake mentions or invented
      partnerships recommended or present
- [ ] Social profiles in `data/business.json` are real,
      current and link back to the website
- [ ] Link opportunities listed are real and relevant to
      this business and area, or marked "not checked"

## 9. Schema / structured data

- [ ] LocalBusiness (or correct subtype) schema present on
      homepage/contact page, matching visible page content
      and `data/business.json` — or absent and noted
- [ ] Service, FAQPage and BreadcrumbList schema used only
      where the visible page supports them (see
      `data/schema-templates/schema-examples.md`)
- [ ] No self-serving AggregateRating/Review markup, no
      copied Google rating, no invented price/hours/offers
      in schema
- [ ] Schema validated with a named tool + date, or
      "not checked"
- [ ] Opening hours in schema match the Google profile,
      including special hours where stated

## 10. Local landing pages

- [ ] Each service-area page passes the swap test: replacing
      the town name does not leave every sentence true
- [ ] Area pages exist only where there is steady work plus
      town-specific proof (jobs, reviews from there, local
      details) — otherwise one "Areas we serve" hub
- [ ] No doorway pages, no fake locations, no pages for
      areas the business does not serve
- [ ] Each landing page has unique, useful content, the real
      NAP, and a clear call/booking step
- [ ] Landing pages linked from relevant service pages and
      the areas hub

## 11. Conversion

- [ ] A visitor can call, book or message within seconds on
      mobile and desktop
- [ ] Contact/booking forms tested end to end (test sent,
      received, date recorded) or "not checked"
- [ ] Trust signals are real: actual reviews (linked, not
      copied counts), real photos, real qualifications
- [ ] Offers shown are current and client-confirmed, with
      dates where they expire
- [ ] GBP actions (calls, direction requests, website
      clicks) read from the GBP sheet with date ranges — not
      turned into invented revenue
- [ ] Friction found (slow pages, hidden phone, broken
      booking) listed with the page URL

## 12. AI search visibility

- [ ] Starter prompts for the business type tested by hand
      in the AI assistants customers use (from
      `data/keyword-research-templates/starter-prompt-list.md`),
      with date, prompt wording and what was actually
      returned — or "not checked"
- [ ] Whether the business was mentioned, and which
      competitors/sources were cited, recorded exactly as
      seen (counts with denominators, e.g. "mentioned in 2
      of 10 prompts tested on [date]")
- [ ] Facts AI answers state about the business checked
      against `data/business.json`; wrong facts listed with
      the likely source listing to fix
- [ ] Website content answers key questions directly and
      extractably (clear headings, direct first lines,
      accurate service/area facts)
- [ ] Core listings (Google, Bing Places, Apple, industry
      sites) consistent, since AI answers draw on them
- [ ] No claim that AI visibility can be guaranteed or
      bought; untested prompts stay "not checked"

---

## Audit close-out

- [ ] Every box above is checked (with date/source),
      "not checked" (with why), or "n/a" (with why)
- [ ] Findings split into: fixable now / needs client facts
      or access / structural (distance, extra competitor
      locations, years of reviews)
- [ ] Priority order set by customer impact and evidence,
      not invented volume or scores
- [ ] No ranking guarantee, score without a denominator, or
      statistic without a source anywhere in the findings
- [ ] Report built from
      `data/reporting-templates/audit-report-template.md`
      and passed through
      `data/seo-audit-templates/output-quality-checklist.md`
