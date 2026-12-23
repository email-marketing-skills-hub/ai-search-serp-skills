# Worked example: AI answer and traditional search visibility

All query IDs, sites and observations are fictional. No search run or data collection took place.

## Observation contract

Version v1: 24 attempted queries, two weeks, one selected engine/surface mode, English, market A, desktop, signed-out mode (when observable), first page of results, 09:00 UTC scheduled capture. Four attempts unavailable; 20 valid SERPs. Twelve of those contain an identifiable AI answer.

| Query ID | Observed surface | Brand signal | Link evidence |
|---|---|---|---|
| Q01 | AI answer | unlinked mention | none |
| Q02 | AI answer | inline citation | https://example.com/report |
| Q03 | AI answer | grouped source link | https://example.com/guide |
| Q04 | AI answer | inline citation | https://example.com/report |
| Q05 | organic result only | organic link | https://example.com/overview |
| Q06 | unavailable | not observed | none |

Other fictional observations are summarized, rather than fabricated as individual rows.

## Aggregate observations

| Metric | Fictional value | Denominator |
|---|---:|---|
| Valid captures | 20/24 (83.3%) | all attempts |
| Generated answer presence | 12/20 (60%) | valid SERPs |
| Verified brand mentions (unlinked or linked in answer text/source, if name visible) | 4/12 (33.3%) | eligible AI answers |
| Answers with visible citations to approved brand domain | 3/12 (25%) | eligible AI answers |
| Distinct cited URLs | 2 | unique observed URL set |

Citation visibility differs from organic placement and real referral traffic. Four missing captures are not zero-visibility results. For next week's reporting, compare the same v1 cohort, settings and definitions; report if an unavailable query enters the valid set.

## Actions

- Check public evidence behind the observed citation, not just its title.
- Review unlinked mention claims against actual authorized destination.
- Inspect changes after another comparable observation; label transient variation.
- If authorized analytics exports exist, compare aggregate attributed referrals separately; do not turn citation share into inferred traffic or revenue.

No site changed, no real query run, and no ranking or citation guaranteed.

## Exercise: compare provider reporting with a SERP sample

Fictional publisher: a public pricing-comparison guide. The periods are December 1–7 and 8–14, 2026. Keep these four evidence types distinct:

| Source | Fictional observations | Correct interpretation |
|---|---|---|
| Google Search Console generative AI performance (Web) | 42 clicks / 1,200 impressions = 3.5% CTR, then 30 / 1,500 = 2.0% CTR | Impressions rose and CTR fell; these are property metrics for the selected Search AI scope, not global AI usage or rank. |
| Google Search Console Insights, AI query group | “Pricing comparison” group, 240 impressions; UI shows the 20–40% impression-share band. Another group has 80 impressions and no band. | The band describes how frequently the property was linked in answers for that query group, not CTR or position. Google's announcement specifies bands only for groups with more than 100 impressions. Do not estimate a missing band or present the band as an exact percentage or documented API field. |
| Bing Webmaster Tools AI Performance | 18 displayed citations across its supported AI surfaces; a sampled grounding phrase “compare monthly and annual pricing.” | Citations are not clicks, rankings or a denominator for Google's data. Grounding phrases sample retrieval activity, not necessarily the user's original prompts. Use captured dashboard evidence or an authorized export, since no public citation-report endpoint was verified. |
| Dated SERP sample | December 15, 2026 at 09:00 UTC; Google Search; US English; mobile; signed out; 8 valid captured queries, 2 visible links to the publisher in generated answers. | This is a specific observation sample (2/8 queries), not population prevalence or a proxy for Google Insights impression share. Keep failed captures separate, and never extrapolate to all users. |

### One content action

Draft a dated comparison table for the existing pricing guide with verified monthly/annual pricing, inclusion limits and source links. The observed topic and click decline support investigating clearer evidence, not a guaranteed improvement. Recheck the same report scope and stable SERP panel after publishing is separately approved.

### Official references (checked December 23, 2026)

- [Google Search Console: Search generative AI query groups, impression share, clicks and CTR](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights).
- [Google Search Analytics API: query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) and [generative AI API announcement](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms). The authorized read-only API supports scope generativeAi for Web, Web multimodal and Discover, with suitable dimensions; query-group impression-share bands, individual query breakdowns and average position are not documented outputs for this AI scope.
- [Bing Webmaster Tools AI Performance public preview announcement](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/) and [Bing Webmaster API documentation](https://learn.microsoft.com/en-us/bingwebmaster/). Dashboard visibility and public API capabilities are not interchangeable.

These are provider reporting capabilities, not claims of an Automations.app integration or a live account test. No search, API call, site edit or provider submission was made for this fictional exercise.
