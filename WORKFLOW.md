# WORKFLOW — 30 Days to Expert Local SEO

A step-by-step plan using all 16 skills, for one client. It
assumes the pack is cloned or copied into the project so
`.claude/skills/` works directly (see README), and you work
a few focused sessions per week — not full days. Time
estimates are honest ranges for a typical local business; a
messy profile, large service area or broken website takes
longer, a small clean one less.

The idea of the month: **Week 1 collects real data and
audits, Week 2 decides, Week 3 executes, Week 4 converts,
measures and reports.** Skipping Week 1 is how generic
advice happens.

**Before Day 1:** send the client the intake questions in
`data/seo-audit-templates/client-intake.md`. Do not start
until the facts come back — guessing facts is how bad
output happens.

Golden rules for the whole month:

- Facts come from `data/business.json` and the data sheets
  under `data/`. Missing fact = `[NEEDS]`, then ask the
  client.
- Data is recorded only from what was actually checked,
  with date and source. Untested = "not checked".
- No invented rankings, review counts, ratings, search
  volume, traffic or results. No ranking guarantees.
- Run `data/seo-audit-templates/output-quality-checklist.md`
  on every output before you publish or send it.
- Use `data/seo-audit-templates/starter-prompts.md` — weak
  prompt, weak output. Better data = better answers.

---

## Week 1 — Data, master plan and audit: what do we actually know?

### Day 1–2: Intake and business.json
- **Skill:** none yet — `data/seo-audit-templates/client-intake.md`
- **Input:** client's answers (facts, GBP owner/access,
  services, real areas, competitors they name, review
  profiles, never-claim list, approver)
- **Output:** filled `data/business.json`, open questions list
- **Time:** 30–60 min once answers arrive

### Day 2–4: Fill the data sheets
- **Skill:** none yet — the sheets under `data/`
- **Input:** client's Google profile (performance screen
  screenshot or manager access), competitor profiles and
  websites, review profiles, core listings, manual searches
- **Output:** `data/competitor-analysis-templates/competitor-data-sheet.md`,
  `data/keyword-research-templates/keyword-data-sheet.md`,
  `data/reporting-templates/review-tracker.md`,
  `data/reporting-templates/rank-tracker.md` (first snapshot),
  `data/schema-templates/gbp-data-sheet.md`,
  `data/schema-templates/citation-tracker.md` — every row
  dated, every number sourced, gaps marked "not checked"
- **Time:** 2–4 hours spread over the week. This is the
  highest-value time in the month; do not rush it.

### Day 4–5: Master data audit and skill order
- **Skill:** `local-seo-master`
- **Input:** `data/business.json` + all data sheets
- **Output:** data completeness audit (complete / partial /
  missing), contradictions between files, prioritised list
  of checks still to run, the skill order for this client,
  and decisions we can and cannot make yet
- **Time:** 45–90 min

### Day 5–7: Full local SEO audit
- **Skill:** `local-seo-audit`
- **Input:** `data/business.json`, data sheets,
  `data/seo-audit-templates/audit-checklist.md`, the live
  website and Google profile as actually checked
- **Output:** full audit — profile, website, listings,
  reviews, competitors, technical basics — each finding
  marked checked (with date and source) or "not checked",
  fixes ranked by impact and effort
- **Time:** 2–4 hours

**End of Week 1:** you can say, with evidence, what is true
about this business online, what is missing, and what is
stale. No strategy yet — that is the point.

## Week 2 — Decisions: competitors, keywords, profile, reviews

### Day 8–9: Competitor analysis
- **Skill:** `competitor-analysis`
- **Input:** competitor data sheet, `data/business.json`
- **Output:** comparison table with dated ratings and review
  counts, gaps split fixable vs structural, top gaps to
  close first
- **Time:** 1–2 hours

### Day 9–10: Local keyword research
- **Skill:** `local-keyword-research`
- **Input:** keyword data sheet, competitor gaps, customer
  questions from intake and reviews
- **Output:** prioritised opportunity table (intent, real
  area, target page, evidence). Volume only from a real
  tool, named with its date, else "not checked" and
  priority set by customer value
- **Time:** 1–2 hours

### Day 10–12: Google Business Profile fixes
- **Skill:** `google-business-profile`
- **Input:** GBP data sheet, review tracker,
  `data/business.json`
- **Output:** what the performance data shows; profile fix
  list with exact text — primary category first (the
  strongest controllable map-pack factor, per practitioner
  surveys), few true additional categories, services with
  descriptions, true attributes only, 750-character
  description with no links/promos/prices, accurate regular
  and special hours, real photos, posts, booking/chat links.
  Client approves; edits go live only on a verified profile.
- **Time:** 1–3 hours including approval round

### Day 12–14: Review management setup
- **Skill:** `review-management`
- **Input:** review tracker
- **Output:** trend by platform, theme counts from reviews
  actually read, service and content actions, reply
  templates, policy-safe asking plan (ask every customer
  the same way; no incentives, gating, quotas or fake
  reviews — Google policy and FTC rules)
- **Time:** 45–90 min

**End of Week 2:** decisions are made from data, not
opinions: which gaps, which keywords, which profile fixes,
which review actions.

## Week 3 — Execution: pages, technical, citations, content, schema

### Day 15–16: On-page SEO for core pages
- **Skill:** `on-page-seo`
- **Input:** keyword opportunities, `data/business.json`,
  the live service and homepage as actually checked
- **Output:** page-by-page fixes — title, headings, direct
  answer first, real services and areas, internal links,
  call/booking path — with exact replacement text where
  facts allow and `[NEEDS]` where the client must confirm
- **Time:** 1–3 hours depending on page count

### Day 16–17: Technical SEO checks
- **Skill:** `technical-seo`
- **Input:** the live website, `data/business.json`
- **Output:** checked findings only — indexability, mobile
  usability, page speed basics, broken links, duplicate
  pages, sitemap/robots — each marked checked with date and
  source or "not checked", fixes ranked by impact
- **Time:** 1–2 hours

### Day 17–18: Citations and NAP consistency
- **Skill:** `local-citation-nap`
- **Input:** citation tracker, canonical NAP from
  `data/business.json`
- **Output:** core listings corrected to identical NAP
  (Google profile, own website, Apple Business Connect,
  Bing Places, Facebook, key review/industry sites),
  duplicates flagged. Accuracy over volume — not hundreds
  of generic directories.
- **Time:** 1–3 hours depending on how messy listings are;
  some fixes wait on platform verification

### Day 18–20: Local content plan and first briefs
- **Skill:** `local-content-seo`
- **Input:** keyword opportunities, review themes, customer
  questions, `data/business.json`
- **Output:** 8-week content plan (title, exact customer
  question, intent, target keyword, internal links,
  evidence) and writing briefs for the first 1–2 pages —
  direct answer first, real facts only, `[NEEDS]` where the
  client must confirm. Client approves before publishing.
- **Time:** 1–2 hours to plan; 1–2 hours per brief/page

### Day 20–21: Schema from real facts
- **Skill:** `schema-seo`
- **Input:** `data/business.json`, visible page content,
  `data/schema-templates/schema-examples.md`
- **Output:** LocalBusiness, Service and FAQ schema that
  matches the visible page and profile exactly, with no
  self-serving star-rating markup and no facts the page
  does not state
- **Time:** 45–90 min

**End of Week 3:** the profile, pages, listings and schema
say the same true things everywhere, technical blockers are
named, and content answers real customer questions.

## Week 4 — Landing pages, links, conversion, strategy, report

### Day 22–23: Local landing pages decision
- **Skill:** `local-landing-pages`
- **Input:** `data/business.json` areas, keyword sheet,
  where work and reviews actually come from
- **Output:** keep/add/remove per area with evidence; which
  towns earn a page (steady work + town-specific proof)
  and which go on one "Areas we serve" hub; page briefs for
  towns that earn one. No fake locations; city-swap pages
  fail the swap test and count as doorway abuse.
- **Time:** 1–2 hours, plus 1–2 hours per page built

### Day 23–24: Local link building plan
- **Skill:** `local-link-building`
- **Input:** competitor sheet, `data/business.json`,
  existing mentions as actually checked
- **Output:** genuine local link and mention targets —
  local organisations, suppliers, community, press,
  sponsorships the business really has — with outreach
  angles. No bought links, no link schemes.
- **Time:** 1–2 hours

### Day 24–25: Conversion optimization
- **Skill:** `conversion-optimization`
- **Input:** core pages as actually checked,
  `data/business.json`, analytics/call data only where the
  client actually provided it (otherwise "not checked")
- **Output:** friction list and fixes that turn local
  visitors into calls and bookings — visible phone/booking
  path, trust proof that is real, clear next step, form
  and mobile checks — ranked by likely impact and effort
- **Time:** 1–2 hours

### Day 25–27: 30/60/90-day strategy
- **Skill:** `local-seo-strategy`
- **Input:** audit findings, competitor gaps, keyword
  opportunities, all data sheets
- **Output:** 30/60/90-day plan from the data — what happens
  in each window, which skill owns it, what evidence will
  show whether it worked, and what is deliberately not
  being done yet and why
- **Time:** 1–2 hours

### Day 27–29: Analytics and client report
- **Skill:** `seo-analytics-reporting`
- **Input:** all data sheets, refreshed same-conditions rank
  check, work-done list mapped to skills
- **Output:** report from
  `data/reporting-templates/audit-report-template.md` or
  `data/reporting-templates/monthly-report-template.md` —
  summary, data status, GBP numbers, rank table with dates,
  reviews, citations, competitor snapshot, next plan, honest
  limits paragraph. One month is a baseline plus one
  snapshot — not a trend, and the report says so.
  Quality-check before sending.
- **Time:** 1–2 hours including the manual re-check

### Day 29–30: Buffer and approvals
- Chase client approvals, publish anything still waiting,
  fix `[NEEDS]` items as answers arrive, re-check any
  listing fix to confirm it is live before dating it fixed.
- **Time:** as needed — this buffer is why the plan is
  30 days and not 20.

**End of Week 4:** the client has an honest report and a
30/60/90-day strategy built on recorded data, you have a
repeatable monthly system, and nothing published contains
an invented fact or a promised result.

---

## Monthly repeat cycle (from Month 2)

Same rhythm every month, roughly 5–9 hours total:

1. **Refresh the data** (Week 1 habit): re-check competitor
   rows, review counts, GBP performance for an equal-length
   range, and rank checks from the same areas under the
   same conditions. Date every row. Re-run
   `local-seo-master` if data gaps or priorities changed.
   *(1.5–2.5 hours)*
2. **Re-run the decision skills** on the fresh data:
   `competitor-analysis`, `local-keyword-research`,
   `review-management` — what changed, what gap is next.
   *(1–1.5 hours)*
3. **Execute the next fix:** one more content page
   (`local-content-seo`), one landing-page decision
   (`local-landing-pages`), on-page or technical fixes
   (`on-page-seo`, `technical-seo`), citation corrections
   (`local-citation-nap`), profile posts and photos
   (`google-business-profile`), one genuine local mention
   (`local-link-building`), schema updates when facts change
   (`schema-seo`), one conversion fix
   (`conversion-optimization`). *(1.5–2.5 hours)*
4. **Analyse and report:** `seo-analytics-reporting` on the
   rank and performance trend (3+ same-conditions checks
   before calling it a trend) and the monthly report,
   quality-checked. *(1–1.5 hours)*
5. **Quarterly:** full `local-seo-audit` re-check, citation
   re-check, service-area review against where work
   actually came from, conversion review, and a refreshed
   `local-seo-strategy` for the next 30/60/90 days. Check
   that hours, categories and services still match reality.
   If check conditions or keyword wording change, start a
   new baseline — old and new rounds are not comparable.

That is the whole system: real local data in, decisions
from evidence, honest measurement out. No tricks, no
guarantees — just removing every reason Google, customers
and AI answers would skip your client.
