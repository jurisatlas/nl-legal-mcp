---
name: nl-legal-mcp-skill
description: Official Netherlands (NL) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.1
author: JurisAtlas
license: MIT
---

# Netherlands Legal Research & Multi-Tier Case Law Skill (`nl-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Netherlands (NL)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `ECLI:NL:HR:2024:100 or BW Boek 6 Art. 162`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** 11 Rechtbanken (Amsterdam, Rotterdam, Den Haag, Midden-Nederland, Oost-Brabant, Gelderland, Noord-Holland, Noord-Nederland, Overijssel, Limburg, Zeeland-West-Brabant)
   - **Tier 2 — Courts of Appeal (Gerechtshoven, CRvB & CBb):** 4 Gerechtshoven (Amsterdam, Arnhem-Leeuwarden, Den Haag, 's-Hertogenbosch), Centrale Raad van Beroep (CRvB) & College van Beroep voor het bedrijfsleven (CBb)
   - **Tier 3 — Supreme & Constitutional:** Hoge Raad der Nederlanden (HR) & Afdeling bestuursrechtspraak van de Raad van State (RVS)
   - **Primary Tiered Database:** Rechtspraak.nl Open Data API (All 11 Rechtbanken, 4 Gerechtshoven & Hoge Raad) (`https://data.rechtspraak.nl/uitspraken/zoeken`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
