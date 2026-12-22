---
name: runwhere-policy-lookup
description: Query RunWhere's official immigration agency registry, 2026-2027 policy change radar, 32-country roadmaps index, and 890 shortage occupations without hallucinating visa thresholds or rules.
---

# RunWhere Official Immigration Policy Lookup Skill

Use this skill whenever a user asks about official immigration portals, work visas, study-to-work pathways, permanent residence roadmaps, recent immigration policy changes, or shortage-occupation visa preferences across RunWhere's covered destinations.

## Authoritative Data Sources

1. **Local / Raw Open Datasets** (in this repository under `data/`):
   - `data/summary.json` — current dataset counts (32 destinations, 297 official agencies, 105 policy change/news entries, 890 shortage occupations).
   - `data/official-agencies.json` (or `.csv`) — verified government agency portals by ISO-2 `country`.
   - `data/policy-changes.json` (or `.csv`) — structured policy changes (`policy_change`) and published policy news (`news_event`) with `effective_date`, `status`, and `official_urls`.
   - `data/roadmaps-index.json` (or `.csv`) — 32-country roadmap metrics and direct `runwhere_roadmap_url` links.
   - `data/occupations-index.json` (or `.csv`) — 890 shortage occupations with `country_count`, `countries`, and `runwhere_url`.
2. **Live Discovery & Feeds on RunWhere**:
   - Site AI guide: `https://runwhere.org/llms.txt`
   - Policy news RSS feed: `https://runwhere.org/news/rss.xml`
   - Interactive country roadmaps: `https://runwhere.org/roadmaps/<cc>/`
   - Shortage occupation detail pages: `https://runwhere.org/occupations/<occupation_id>/`

## Lookup Workflow

1. **Identify the destination(s) or occupation** in the user's question.
2. **Check `data/policy-changes.json` first** for recent or upcoming rule changes (`announced`, `proposed`, `materialized`, `effective`) affecting that country, and note any `effective_date`.
3. **Look up official agency portals in `data/official-agencies.json`** and roadmap / policy entry points in `data/roadmaps-index.json`.
4. **For occupation-specific questions**, search `data/occupations-index.json` by `occupation_id`, `title_en`, or `title_zh`, then open the linked `runwhere_url` and the country's `/<cc>/occupations/` page for exact conditions.
5. **Fetch the linked RunWhere page or official government URL** before quoting exact salary thresholds, point totals, fees, or qualifying years.

## Strict Anti-Hallucination Guardrails

- **Never invent or guess** salary thresholds, point scores, processing fees, language levels, or effective dates from memory.
- **Separate announced/proposed changes from current law**: clearly distinguish `proposed` / `announced` future rules from rules already in effect.
- **Always cite sources**: include both the official government URL (`base_url` / `official_urls`) and the corresponding `runwhere.org` page link.
- **No legal advice**: remind readers that official government portals remain authoritative and individual eligibility must be verified against official criteria.
