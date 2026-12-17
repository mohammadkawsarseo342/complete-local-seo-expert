---
name: seo-analytics-reporting
description: Measure and report local SEO honestly — same-conditions rank comparisons, map pack versus local organic, GBP and review data with dates, sources and denominators, declines shown beside gains. Use when the user asks "monthly local SEO report", "did our rankings improve", "why did we drop on Google Maps", "results summary", "analyse our rank tracker" or wants progress shown without invented numbers.
---

# SEO Analytics Reporting

## When to use it

At each reporting period, and whenever rank numbers are about to become a claim — to a
client, a boss or yourself. Local rank is easy to misread: Google's model weights
relevance, distance and prominence, so the same business ranks differently from
different streets, and the map pack (category, distance, reviews) is a different mix
from local organic results (on-page relevance, links). Primary GBP category is widely
treated by practitioners as the strongest controllable pack factor — practitioner
consensus, not published Google weights. This skill reads the trackers under strict
same-conditions rules, builds the report from real numbers only, and says "not enough
data" when that is the honest answer.

## Inputs needed — do not guess

Read `data/business.json` first for agreed services, areas and canonical details;
`data/business-example.json` shows format only and its values are never results. Then
pull only what exists, each figure with date, source and denominator:

- `data/reporting-templates/rank-tracker.md` rows as recorded: keyword, date, position,
  map pack or organic, search location or grid point, device, who recorded it and how
- `data/reporting-templates/review-tracker.md` for review counts, ratings and themes as
  recorded with dates
- `data/keyword-research-templates/keyword-data-sheet.md` and `data/competitor-analysis-
  templates/competitor-data-sheet.md` for demand or competitor figures, with tool, date
  and source
- Work logs: pages published with URLs and dates, GBP changes, citation fixes seen live
  in `data/schema-templates/citation-tracker.md`
- GBP or website analytics only if access was provided and the figures were actually
  read, with the period named
- Report shells: `data/reporting-templates/audit-report-template.md` and
  `data/reporting-templates/monthly-report-template.md`

Anything missing is "not checked". Empty fields are never filled with estimates
presented as facts, and sample data never appears as client results.

## Exact steps

1. **Validate before analysing.** Every rank row needs date, keyword, result type (map
   pack or organic), search location and method. Rows missing conditions are unusable
   for comparison — say so; do not reconstruct conditions. Keep pack and organic
   separate throughout; averaging them into one "position" hides both stories.
2. **Compare like with like only.** Same keyword, same search location or grid point,
   same device, same result type. A rank checked from the office cannot be compared with
   one from a customer's suburb; proximity alone explains most such "movement". Report
   rank as a range across tracked points, never one flattering number.
3. **Snapshot versus trend.** One check is a snapshot. Claim movement only on a trend:
   at least three comparable checks moving the same direction, or a sustained change
   held across two or more scheduled checks. Anything less is "within normal variation,
   keep watching".
4. **Check noise sources first.** Seasonality, algorithm volatility (many businesses
   moving at once suggests Google, not you), being open at time of search — practitioner
   consensus treats accurate regular and special hours as ranking-relevant, and a closed
   business can drop from the pack — and profile edits still processing. Rule each in,
   out, or "not checked" before crediting or blaming any work.
5. **Set period and baseline.** State the exact date range, comparison period and
   collection conditions. A first report is a baseline; movement claims start next
   period. Do not manufacture a "before".
6. **Report work done, mapped to skills.** Each item with its skill name, date and
   evidence: pages live (URL), GBP changes, citation fixes confirmed live (URL), review
   process changes. Submitted-but-unconfirmed work is labelled as such. Note removed
   features honestly — no profile chat (ended July 31, 2024), no public Q&A (retired
   late 2025); Ask Maps and AI Overviews draw on profile, reviews, photos and website.
7. **Report results with denominators, declines included.** "In the map pack for 6 of 18
   tracked terms from the three standard search points"; reviews recorded between named
   dates with rating as shown on a named date. Never cherry-pick dates, keywords or grid
   points; if a term left tracking, say when and why. No ranking guarantees or promised
   leads — Google states there is no way to pay for better local ranking.
8. **Write honest limits and next actions.** What was not checked, what data the client
   has not provided, what cannot be known and what would be needed to know it. Each next
   action names its skill, owner and date. Verify every number against its sheet row and
   `data/seo-audit-templates/output-quality-checklist.md` before sending; untraceable
   figures are deleted or marked "not checked".

## Output

- A movement summary per result type, with denominators, date range, search conditions
  and rank-as-range where relevant
- The client report: period, work done by skill with evidence, results with dates and
  sources, declines beside gains
- A noise check (seasonality, volatility, hours, proximity) and the honest-limits / "not
  checked" list
- Next actions with skill, owner and date for each

## Quality bar

- Every comparison is same keyword, place, device and result type; incomparable rows are
  excluded and the exclusion stated.
- No movement claimed from a single snapshot; no invented rankings, review counts,
  ratings, volume, traffic or results.
- Causes labelled hypothesis versus confirmed, with dates.
- Work claimed only where evidence shows it live or completed.
- A client reading the report could verify every claim.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Rank "dropped" after checking from a new location | Not a drop — a different search point. Re-check from standard points before reporting anything. |
| Everything moved at once, competitors too | Likely algorithm volatility. Record it, wait for the next scheduled check, change nothing in panic. |
| Client demands one rank number or score | Refuse the invented precision. Offer the range across tracked points, the trend and honest counts with denominators. |
| A month shows declines | Report them first, with the noise check and response plan. Hiding a bad month costs more trust than the month itself. |
| Data sheets are mostly empty | Report baseline and work done, mark the rest "not checked", make filling sheets a next action with an owner. |
