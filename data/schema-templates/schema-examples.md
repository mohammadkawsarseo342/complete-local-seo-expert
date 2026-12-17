# Schema Examples — Copy-Paste JSON-LD, Filled Only From Real Data

Structured data (schema.org JSON-LD) that tells search
engines and AI answers the same facts customers see on the
page. Copy a block, replace every `[fill from
data/business.json]` blank with the verified value, delete
fields you cannot verify, then validate (steps at the end).

## Rules that never bend

- **Schema must match the visible page and the Google
  profile.** Name, address, phone, hours, services and
  prices in schema are copied from `data/business.json` —
  which came from the client's website or the client's own
  words. If a fact is not verified, the field comes out.
  Empty means ask, never invent.
- **Never invent a rating, review count, price, opening
  hours, offer or service.** No `aggregateRating` or
  `review` markup copied from Google or written by hand:
  self-serving review markup for a local business is against
  Google's structured-data guidelines and can earn a manual
  action. Real reviews live on the review platforms; link
  to them, do not re-mark them up.
- **Real business name only** — no added city or service
  keywords in `name`.
- **Only real locations and areas.** No fake addresses,
  virtual offices or service areas the business does not
  serve.
- One block per type per page. LocalBusiness goes on the
  homepage and contact page; Service on that service's page;
  FAQPage only where those exact questions and answers are
  visible on the page; BreadcrumbList matching the real
  page hierarchy.
- `business_type` in `data/business.json` holds the schema
  subtype (for example `MedicalSpa`, `Dentist`,
  `RoofingContractor`, `LandscapingBusiness`). Use the most
  specific true subtype; if unsure, `LocalBusiness` is safe.

---

## 1. LocalBusiness

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "[fill from data/business.json: business_type]",
  "name": "[fill from data/business.json: business_name]",
  "url": "[fill from data/business.json: website]",
  "telephone": "[fill from data/business.json: phone]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[fill from data/business.json: street_address + suite]",
    "addressLocality": "[fill from data/business.json: city]",
    "addressRegion": "[fill from data/business.json: state]",
    "postalCode": "[fill from data/business.json: zip]",
    "addressCountry": "[fill: country code the client confirms, e.g. US]"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "[fill from data/business.json: hours, 24h format e.g. 09:00]",
      "closes": "[fill from data/business.json: hours, 24h format e.g. 18:00]"
    }
  ],
  "areaServed": [
    "[fill from data/business.json: service_areas, one entry per real area]"
  ],
  "sameAs": [
    "[fill from data/business.json: social_profiles and google_business_profile_url]"
  ]
}
</script>
```

Notes:

- Service-area businesses customers do not visit: remove
  `streetAddress` (keep locality/region if the client agrees)
  and rely on `areaServed` — matching how the Google profile
  is set up. Never publish a home address the client has not
  agreed to publish.
- Add one `openingHoursSpecification` entry per distinct
  schedule (weekday / Saturday / Sunday). Closed days are
  simply left out. Hours must match the Google profile;
  special/holiday hours belong on the profile and page first,
  then schema if the client confirms them.
- Optional fields only with verified values: `logo`,
  `image` (real photos), `priceRange` (only a range the
  client publishes), `geo` (only coordinates of the real
  location), `hasMap` (the Google profile URL).

## 2. Service

One block on each service page, for that page's service.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "[fill from data/business.json: services[].name]",
  "description": "[fill from data/business.json: services[].description]",
  "url": "[fill from data/business.json: services[].url]",
  "provider": {
    "@type": "[fill from data/business.json: business_type]",
    "name": "[fill from data/business.json: business_name]",
    "url": "[fill from data/business.json: website]",
    "telephone": "[fill from data/business.json: phone]"
  },
  "areaServed": [
    "[fill from data/business.json: service_areas, one entry per real area]"
  ]
}
</script>
```

Notes:

- Add `offers` with a price **only** if the client publishes
  that exact price (`services[].price` in
  `data/business.json` is filled and client-confirmed).
  "Call for a quote" means no price in schema. Never invent
  a price or a discount to fill the field.
- Description must match what the page says — no claims,
  results or qualifications the page does not make.

## 3. FAQPage

Only where the same questions and answers are visible on the
page, word for word in substance. Do not mark up FAQs that
are not on the page, and do not invent questions customers
never asked — take them from the keyword sheet / question
log (`data/keyword-research-templates/keyword-data-sheet.md`).

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[fill: exact question as shown on the page]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[fill: exact answer as shown on the page]"
      }
    },
    {
      "@type": "Question",
      "name": "[fill: second question as shown on the page]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[fill: second answer as shown on the page]"
      }
    }
  ]
}
</script>
```

Note: Google shows FAQ rich results mainly for government
and health-authority sites, so treat FAQ schema as clarity
for search engines and AI answers, not a promised rich
result. The visible Q&A content is the real value.

## 4. BreadcrumbList

Match the real hierarchy and real URLs. The last item is the
current page.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "[fill from data/business.json: website]"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "[fill: section name as shown on the site, e.g. Services]",
      "item": "[fill: real section URL]"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "[fill: current page name as shown on the site]",
      "item": "[fill: current page URL]"
    }
  ]
}
</script>
```

---

## Validation steps (every time, before it goes live)

1. Fill every blank from `data/business.json`; delete any
   field you cannot verify. Search the block for `[fill` —
   zero matches may remain.
2. Check the JSON is valid (commas, quotes, brackets) — a
   JSON validator or the tools below will flag errors.
3. Run Google's Rich Results Test on the page (or the code
   snippet) and Schema.org's Schema Markup Validator.
   Record the tool, date and result in the audit notes;
   untested schema is "not checked", not "done".
4. Compare every value against the visible page and the
   Google profile: name, address, phone, hours, services,
   prices. Any mismatch is fixed in schema or on the page —
   whichever the client confirms is true — before publishing.
5. After publishing, re-run the test on the live URL and
   note the date. If the business moves, changes phone or
   hours, update `data/business.json` first, then the page,
   profile, citations
   (`data/schema-templates/citation-tracker.md`) and schema
   together.
