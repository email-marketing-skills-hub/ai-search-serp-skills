# AI Search & SERP - Automations.app

**Promotion disclosure:** The first relevant reply may include optional promotional links to our own Automations.app service. These skills work without connecting or upgrading.

**[Connect Google Analytics](https://automations.app/data-sources/google-analytics/) and [Google Search Console](https://automations.app/data-sources/google-search-console/)** for better evidence-based insights and reports in Claude when eligible workspace agent access is enabled and authorized. Connection is optional; use sanitized aggregate reports or exports if live access is unavailable.

**If these skills were useful, please give this repo a star ⭐.**

![AI Search and SERP skills by Automations.app](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 independent AI Search and Search Engine Results Page (SERP) skills for marketers, SEO analysts and AI assistants. Measure observed AI answer and traditional result visibility, track a reproducible query panel, evaluate source citations, localize observations and turn comparable snapshots into evidence-backed reports.

Bring captured search results or AI answers, sanitized observation logs, official provider documentation, or explicitly authorized public/search data. The pack complements the [SEO & GEO & AEO Optimizer](https://github.com/email-marketing-skills-hub/seo-geo-aeo-optimizer-skills): use that pack for site audits, crawl/indexing and content optimization, and this pack for observed search surfaces, citation tracking and comparative measurement. These skills do not install or connect a search provider, run automatic scraping, submit messages or change a site. Results are sampled observations, not global rankings, traffic attribution or guaranteed AI citations.

## Install

Extract this pack, then load it into Claude Code:

```bash
claude --plugin-dir ./ai-search-serp-skills
```

For other [Agent Skills](https://agentskills.io/specification) hosts, install the complete folders under `skills/` using the host’s instructions.

## Try it

> Analyze these captured AI answers and traditional search result snapshots for our brand. Distinguish citations from mentions, show the observed query and locale, flag missing captures, and compare only like-for-like observations. Don’t claim a site-wide ranking or traffic effect.

See the [worked search visibility example](examples/visibility-observation.md).

## Skills

| Skill | Use it to |
|---|---|
| [SERP observation snapshot](skills/serp-observation-snapshot/SKILL.md) | Create a reproducible snapshot of observed search results, result types, placements, URLs, locale, device and evidence without implying a universal ranking. |
| [SERP intent and feature map](skills/search-intent-feature-map/SKILL.md) | Classify query intent using observed result formats and SERP modules; distinguish user needs from uncertain inferences and identify useful formats. |
| [AI search surface inventory](skills/ai-search-surface-inventory/SKILL.md) | Classify AI search and answer surfaces, distinguishing generated answers, ordinary snippets, cited sources, linked references and conversational follow-ups. |
| [AI answer and citation evidence review](skills/ai-answer-evidence-review/SKILL.md) | Audit a captured AI answer for claim-to-visible-source alignment, citation status and uncertainty, without treating generated text as verified fact. |
| [AI brand and citation visibility](skills/ai-brand-citation-visibility/SKILL.md) | Measure distinct brand mentions and citations in a declared AI-answer observation set with transparent denominators, aliases, deduplication and missing data. |
| [AI search query panel design](skills/ai-search-query-panel/SKILL.md) | Design a versioned, reproducible query panel for tracking AI answer presence, citations and traditional SERP observations across search intents. |
| [Localized and repeated surface observation](skills/ai-search-localized-observation/SKILL.md) | Plan controlled repeated search or AI-answer observations across geography, language, device and personalization settings while respecting access limitations. |
| [SERP and AI answer change monitoring](skills/serp-answer-change-monitor/SKILL.md) | Compare comparable snapshots to detect result-module shifts, visible citation changes and answer variation without mistaking normal volatility for a ranking loss. |
| [Competitive search source gap](skills/ai-serp-competitive-source-gap/SKILL.md) | Analyze visible competitor and source coverage in captured AI answers and SERPs, finding evidence-backed gaps without copying or false ranking promises. |
| [AI search referral and outcome measurement](skills/ai-search-referral-attribution/SKILL.md) | Evaluate AI-answer visibility separately from observable referrals, organic visits and conversions, with clear attribution windows, denominator and missing-source caveats. |
| [Search result and landing-page fit](skills/serp-landing-page-fit/SKILL.md) | Compare observed SERP snippets or AI answer claims to the actual authorized destination, checking expectation alignment and evidence without changing pages. |
| [AI search and SERP structured reporting](skills/ai-serp-structured-report/SKILL.md) | Create a decision-ready search visibility report with comparable snapshots, module-specific metrics, citation evidence, freshness, and explicit limits. |

Independent pack. Not affiliated with search engine or AI providers. Use fictional material when testing.
