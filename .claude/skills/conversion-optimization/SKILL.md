---
name: conversion-optimization
description: Turn local search visitors into calls, bookings and visits — clear next steps, tap-to-call, booking and chat links, trust proof, accurate hours and friction removal — measured only with real data. Use when the user asks "more calls from Google", "website visitors don't convert", "improve booking rate", "conversion optimization for local business", "why no enquiries" or wants profile and pages to produce enquiries.
---

# Conversion Optimization

## When to use it

When visibility exists but enquiries do not follow, or before spending on more traffic.
Local conversion happens in two places: the Google Business Profile (GBP) — call,
directions, booking and chat-link actions — and the website pages those clicks land on.
Google's local model (relevance, distance, prominence) decides who is seen; clarity,
trust and friction decide who gets contacted. Reviews drive both prominence and
conversion, which is why they must stay genuine: never buy, fake, gate or incentivise
them — Google policy bans it and the FTC Consumer Reviews rule (effective October 21,
2024) bans fake and sentiment-conditioned incentivised reviews. Profile fixes belong to
google-business-profile, page copy to on-page-seo and local-landing-pages, measurement
to seo-analytics-reporting.

## Inputs needed — do not guess

Read `data/business.json` first; `data/business-example.json` shows format only. Then
collect, only what actually exists:

- Real contact routes: phone, booking link, WhatsApp or text chat number if the client
  wants one shown, email, address or service area, regular and special hours — client-
  confirmed
- GBP performance figures from `data/schema-templates/gbp-data-sheet.md` only if access
  or exports were actually read, with date range and source
- Website analytics and call or booking logs only if provided; no access means
  conversion rate is "not checked", never estimated or benchmarked from invented
  statistics
- Review proof from `data/reporting-templates/review-tracker.md`: real themes and counts
  with dates, usable with permission
- Current pages and profile as seen, with URLs and date checked, plus where enquiries
  actually arrive today (calls, forms, messages, walk-ins) from client records

Empty field = ask. No invented conversion rates, traffic, lead counts, prices, offers or
testimonials enter the plan.

## Exact steps

1. **Fix the facts that block contact.** Canonical NAP and the real business name only
   (no keyword stuffing) identical on GBP, website and core citations; accurate regular
   and special hours — a profile showing "closed" when open loses the call, and
   practitioner consensus treats hours accuracy as ranking-relevant too. Primary GBP
   category correct, since it shapes who sees the profile at all (practitioner
   consensus, not published Google weights).
2. **Use current contact features, not removed ones.** Add booking link and a
   WhatsApp/text chat link where eligible: Google's built-in Business Profile chat and
   call history ended July 31, 2024. Public Q&A retired in late 2025, so answer common
   questions in the description, services and website where Ask Maps and AI Overviews
   can read them. Remove links to free Google sites shut down in 2024.
3. **Make the next step unmissable on every page.** One primary action per page (call,
   book, visit) with tap-to-call on mobile, the real phone number from
   `data/business.json`, and the action visible without hunting. Forms ask only for what
   the business needs to respond; every extra field is friction the client must justify.
4. **Put proof where doubt happens.** Real photos of the team, premises and work; real
   review themes with date and source; genuine credentials, memberships and service
   guarantees the client can evidence. No stock-photo "team", no invented awards,
   ratings or "rated #1" claims, and no self-serving AggregateRating schema to fake
   stars (ineligible since 2019; see schema-seo).
5. **Answer the deciding questions.** Cost factors or real prices if the client
   publishes them, how it works, how long, areas genuinely served, what happens next
   after enquiring. Draw questions from real customer questions and review themes via
   local-content-seo; mark missing answers "ask client" rather than inventing
   reassurance.
6. **Remove friction and dead ends.** Test every call, booking, chat, directions and
   form route actually works, on mobile, and record date tested. Fix slow or broken
   pages with technical-seo. Check the journey a map-pack click takes: profile to page
   to contact in as few steps as possible, with NAP and hours consistent at each step.
7. **Measure honestly, change one thing at a time.** Baseline from real GBP actions,
   calls or bookings over a named period, then compare equal-length periods under
   similar conditions, noting seasonality. Report counts with denominators and dates via
   seo-analytics-reporting; small numbers are reported as small, not dressed as
   percentages. No promised lead increases — distance, demand and competitors are
   outside anyone's control.

## Output

- A friction audit: profile and page blockers quoted exactly, with URL, date checked and
  the fix for each
- Revised contact setup: booking/chat links, tap-to-call, primary action per page,
  shortened form fields
- A proof and answers list sourced from real reviews, photos and `data/business.json`
  facts, with gaps marked "ask client"
- A measurement plan: baseline period, metrics actually available, comparison rules and
  what stays "not checked"

## Quality bar

- Every contact route tested live and dated; broken routes are reported, not assumed
  working.
- NAP, name and hours identical across GBP, pages and citations; only real services,
  areas and offers claimed.
- Proof is real and permissioned; no fake reviews, ratings, testimonials, statistics or
  ranking/lead guarantees.
- Numbers carry date, source, period and denominator; missing analytics are "not
  checked", never benchmarked by invention.
- Changes are sequenced so their effect can be read honestly.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Plenty of profile views, few calls | Check category, hours accuracy, phone correctness and photo/proof quality before buying more visibility. |
| Client wants a discount-for-review offer | Refuse: incentives breach Google policy and the FTC rule. Ask every customer the same neutral way via review-management. |
| Booking or chat link broken or outdated | Replace with the real current link, test it, date the test; remove dead Google-site and old chat references. |
| No analytics or call tracking exists | Start with GBP action counts and a simple enquiry log; report activity honestly until real baselines exist. |
| Enquiries rose after several changes at once | Report the rise with its period and conditions; do not attribute it to one change without evidence. |
