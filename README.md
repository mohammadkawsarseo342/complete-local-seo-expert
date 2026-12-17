# Complete Local SEO Expert

Better Data. Better Skills. Better Answers.

Save a skill once. Use it again for every client — MedSpa,
roofing, landscaping, or any local service business.

Claude already knows local SEO in general. What it does not
know is *your client's* local reality: their real services
and areas, who actually beats them in the map pack, what
their reviews say, where they rank from which streets, what
their Google profile recorded last month, and whether their
website turns visitors into calls. Generic prompts get
generic answers because the data is missing.

This pack fixes that. It has 16 skills in `.claude/skills/`
and a `data/` folder holding the client's real facts and
dated data sheets: `data/business.json` plus keyword,
competitor, audit, reporting and schema templates. Skills
plus your real local data equal expert answers: decisions
about this business, in this town, against these
competitors, from evidence.

The honesty rule runs through everything: **Claude never
invents the data.** No invented rankings, review counts,
ratings, search volume, traffic or results. Data is recorded
only from what was actually checked, with date and source.
Untested means "not checked". An empty field means ask,
never invent. Sample data is labelled sample. And no skill
here guarantees a ranking — Google decides local results by
relevance, distance and prominence, distance is largely
uncontrollable, and there is no way to pay for a better
local ranking. Anyone who promises #1 is guessing with your
client's money.

## The 16 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `local-seo-master` | Orchestrator: audits data completeness and decides skill order. |
| 2 | `google-business-profile` | Optimize the Google Business Profile with performance data. |
| 3 | `local-keyword-research` | Keyword research from real local data. |
| 4 | `competitor-analysis` | Find nearby competitor gaps and opportunities. |
| 5 | `on-page-seo` | Local on-page optimization for service and area pages. |
| 6 | `technical-seo` | Technical checks for local sites. |
| 7 | `local-citation-nap` | Citations and NAP consistency on core listings. |
| 8 | `review-management` | Reviews: generation, replies and insights, policy-safe. |
| 9 | `local-content-seo` | Local content planning and writing briefs. |
| 10 | `local-link-building` | Genuine local links and mentions. |
| 11 | `seo-analytics-reporting` | Analytics and honest client reporting. |
| 12 | `schema-seo` | LocalBusiness, Service and FAQ schema from real facts. |
| 13 | `local-landing-pages` | Service-area and location landing pages without doorway spam. |
| 14 | `conversion-optimization` | Turn local visitors into calls and bookings. |
| 15 | `local-seo-audit` | Full local SEO audit. |
| 16 | `local-seo-strategy` | 30/60/90-day local SEO strategy from data. |

## Architecture

```text
complete-local-seo-expert/
  .claude/skills/
    local-seo-master/SKILL.md
    google-business-profile/SKILL.md
    local-keyword-research/SKILL.md
    competitor-analysis/SKILL.md
    on-page-seo/SKILL.md
    technical-seo/SKILL.md
    local-citation-nap/SKILL.md
    review-management/SKILL.md
    local-content-seo/SKILL.md
    local-link-building/SKILL.md
    seo-analytics-reporting/SKILL.md
    schema-seo/SKILL.md
    local-landing-pages/SKILL.md
    conversion-optimization/SKILL.md
    local-seo-audit/SKILL.md
    local-seo-strategy/SKILL.md
  data/
    business.json
    business-example.json
    keyword-research-templates/
      keyword-data-sheet.md
      starter-prompt-list.md
    competitor-analysis-templates/
      competitor-data-sheet.md
    seo-audit-templates/
      audit-checklist.md
      client-intake.md
      output-quality-checklist.md
      starter-prompts.md
    reporting-templates/
      audit-report-template.md
      monthly-report-template.md
      rank-tracker.md
      review-tracker.md
    schema-templates/
      schema-examples.md
      gbp-data-sheet.md
      citation-tracker.md
  examples/
    local-seo-expert-example.md
  WORKFLOW.md
  GLOSSARY.md
  README.md
  LICENSE
```

## How to use

New here? Read `examples/local-seo-expert-example.md` once
to see the full workflow before starting. Beginners: follow
the 30-day plan in `WORKFLOW.md` and copy your prompts from
`data/seo-audit-templates/starter-prompts.md` — weak prompt,
weak output. Better data = better answers.

### 1. Clone or copy the pack into a project

Clone this repository, or copy the whole
`complete-local-seo-expert/` folder into your project, so
`.claude/skills/` sits at the project root. With Claude
Code, the 16 skills then work directly — no install step,
no copying skill folders around. Open the project in Claude
Code and ask for the work; the matching skill is read from
`.claude/skills/`.

**Claude.ai (Project) alternative:** create a Project for
the client, paste the skill text into the project
instructions (or upload the `SKILL.md` files as project
knowledge), and add the client's `data/business.json` and
filled data sheets too.

### 2. Fill in data/business.json and the data sheets first

For each client, fill `data/business.json` from the client's
website and their own words — name, address, phone, hours,
services, real areas. Never invent these. Use
`data/business-example.json` to copy the format; it is
sample data, labelled as such. Then start the data sheets
under `data/` (keyword, competitor, audit, reporting,
schema/GBP/citation), recording only what you actually
check, with date and source. Every skill reads
`data/business.json` and its sheet first. This step is the
whole point of the pack: it is what turns Claude into an
expert on this client instead of a generalist.

### 3. Start with the master skill, then follow the plan

Ask `local-seo-master` first. It audits data completeness,
names what is missing, and decides the skill order for this
client — the right order depends on what the data shows,
not on a fixed list. Then work through `WORKFLOW.md`, which
uses all 16 skills across 30 days, and repeat the monthly
cycle after that.

## Rules every skill follows

- **Real data only.** No invented rankings, review counts,
  ratings, search volume, traffic or results. Data is
  recorded only from what was actually checked, with date
  and source. Untested = "not checked". Empty field = ask,
  never invent. Sample data is clearly labelled.
- **No ranking guarantees.** Google's local model is
  relevance, distance and prominence. Skills improve
  relevance and prominence; distance is largely
  uncontrollable and is explained in reports, not hidden.
  There is no way to pay for better local ranking.
- **Google's rules, followed.** The business name is the
  real-world name only — never stuffed with city or service
  keywords (a suspension risk). Categories, services and
  attributes are few and true. Hours, including special
  hours, are accurate. No fake locations or service areas;
  virtual offices and PO boxes are not eligible unless
  staffed in business hours.
- **Honest reviews only.** Never buy or fake reviews, and
  no incentives, gating, quotas or staff reviews — Google
  policy and the FTC Consumer Reviews rule ban them. Ask
  every customer the same way for an honest review, share
  the link or QR code, reply to all.
- **Accuracy over volume.** Citations mean identical NAP on
  the core platforms (Google profile, own website, Apple
  Business Connect, Bing Places, Facebook, key review and
  industry sites, genuine local mentions) — not hundreds of
  generic directories. Schema matches the visible page and
  profile, with no self-serving star-rating markup.
- **No doorway pages.** A town earns its own page only with
  steady work and town-specific proof. If swapping the town
  name leaves every sentence true, the page has no local
  content and does not get built.
- **Business facts come from the client.** Name, city,
  services, prices and hours are copied from
  `data/business.json`, never invented. Never ask for a
  password in chat — profile access is granted through
  Google's own screen.

## FAQ

**Will this rank me #1?**
No one can promise that, and you should not trust anyone
who does. Google ranks local results by relevance (profile
match), distance (closeness to the searcher) and prominence
(links, mentions, review count and rating). These skills
strengthen the parts you control — a complete profile in
the right category, consistent listings, steady honest
reviews, pages answering real questions — and measure the
result honestly from defined areas. Distance still means a
competitor across the street from the searcher can outrank
you for that search. That is Google's model, not a failure
of effort, and the report templates explain it to clients
in plain words.

**Do I need Claude Code?**
No. Claude Code is the direct route — clone or copy the
pack into a project and `.claude/skills/` works as-is. You
can also use a Claude.ai Project: paste the skill text into
the project instructions or upload the `SKILL.md` files as
project knowledge, with `data/business.json` and the filled
data sheets added too. The skills are plain text
instructions; they work wherever Claude can read them. What
matters is attaching the real data, whichever route you
choose.

**Can I use this for clients?**
Yes. The pack is MIT licensed, so you can use it for your
own business or for client work, and adapt it as you like.
See `LICENSE`.

**Where does the data come from?**
From checks you actually run, recorded on the sheets with
date and source: the client's own facts and Google profile
performance screen, competitor profiles and websites you
open, review profiles you read, core listings you verify,
the client's own analytics where they give access, and
manual rank searches from defined areas under the same
conditions each month. Search volume only ever comes from
a real keyword tool, named with its date — otherwise the
sheet says "not checked" and priorities are set by customer
questions and competitor gaps. Claude reads the sheets; it
never supplies the numbers.

**How long until results?**
Honestly: it depends, and anyone giving you an exact date
is guessing. Profile and listing fixes (category, hours,
NAP) can show effect as soon as Google re-reads them.
Reviews, content and prominence build over months of steady
work. Distance caps what is possible in areas far from the
business no matter how good the profile is — a business
will usually be strongest near its own location. Judge by
the monthly sheets: same checks, same conditions, trend
over three or more months, not one good or bad week. The
30-day workflow builds the system and the baseline; the
monthly cycle is where movement is earned and proven.

## Licence

MIT — see `LICENSE`. Use it for your clients, share it,
improve it.
