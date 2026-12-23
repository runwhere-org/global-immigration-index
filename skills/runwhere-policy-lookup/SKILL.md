---
name: runwhere-policy-lookup
description: Query RunWhere's official immigration agency registry, 2026-2027 policy change radar, 32-country roadmaps index, and 890 shortage occupations without hallucinating visa thresholds or rules.
---

# RunWhere Official Immigration Policy Lookup Skill

Use this skill whenever a user asks about official immigration portals, work visas, study-to-work pathways, permanent residence roadmaps, recent immigration policy changes, or shortage-occupation visa preferences across RunWhere's covered destinations.

## Authoritative Data Sources

1. **Bundled Self-Contained Datasets** (packaged inside this skill directory under `references/`, so `npx skills add runwhere-org/global-immigration-index` works immediately offline):
   - `references/summary.json` — current dataset counts (32 destinations, 297 official agencies, 105 policy change/news entries, 890 shortage occupations).
   - `references/official-agencies.json` — verified government agency portals by ISO-2 `country`.
   - `references/policy-changes.json` — structured policy changes (`policy_change`) and published policy news (`news_event`) with `effective_date`, `status`, and `official_urls`.
   - `references/roadmaps-index.json` — 32-country roadmap metrics and direct `runwhere_roadmap_url` links.
   - `references/occupations-index.json` — 890 shortage occupations with `country_count`, `countries`, and `runwhere_url`.
2. **Live Raw GitHub Refresh URLs** (when you need updates newer than the installed skill snapshot):
   - Policy changes: `https://raw.githubusercontent.com/runwhere-org/global-immigration-index/main/data/policy-changes.json`
   - Official agencies: `https://raw.githubusercontent.com/runwhere-org/global-immigration-index/main/data/official-agencies.json`
   - Roadmaps index: `https://raw.githubusercontent.com/runwhere-org/global-immigration-index/main/data/roadmaps-index.json`
   - Shortage occupations: `https://raw.githubusercontent.com/runwhere-org/global-immigration-index/main/data/occupations-index.json`
   - Anti-phishing official government domain allowlist & RSS OPML: `https://github.com/runwhere-org/official-immigration-sources`
3. **Live Discovery & Feeds on RunWhere**:
   - Site AI guide: `https://runwhere.org/llms.txt`
   - Policy news RSS feed: `https://runwhere.org/news/rss.xml`
   - Interactive country roadmaps: `https://runwhere.org/roadmaps/<cc>/`
   - Shortage occupation detail pages: `https://runwhere.org/occupations/<occupation_id>/`

## Lookup Workflow

1. **Identify the destination(s) or occupation** in the user's question.
2. **Check `references/policy-changes.json` first** (relative to this skill directory; or fetch the live raw URL above if refreshing) for recent or upcoming rule changes (`announced`, `proposed`, `materialized`, `effective`) affecting that country, and note any `effective_date`.
3. **Look up official agency portals in `references/official-agencies.json`** and roadmap / policy entry points in `references/roadmaps-index.json`.
4. **For occupation-specific questions**, search `references/occupations-index.json` by `occupation_id`, `title_en`, or `title_zh`, then open the linked `runwhere_url` and the country's `/<cc>/occupations/` page for exact conditions.
5. **Fetch the linked RunWhere page or official government URL** before quoting exact salary thresholds, point totals, fees, or qualifying years.

## Strict Anti-Hallucination Guardrails

- **Never invent or guess** salary thresholds, point scores, processing fees, language levels, or effective dates from memory.
- **Separate announced/proposed changes from current law**: clearly distinguish `proposed` / `announced` future rules from rules already in effect.
- **Always cite sources**: include both the official government URL (`base_url` / `official_urls`) and the corresponding `runwhere.org` page link.
- **No legal advice**: remind readers that official government portals remain authoritative and individual eligibility must be verified against official criteria.
