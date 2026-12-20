# Changelog

All notable changes to the Spyglasses Claude plugin are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.7.2]

### Added
- Keywords for the directory listing.

## [0.7.1]

### Changed
- The skill and its glossary now describe what each tool measures and returns.
- The documentation link opens the setup guide for each assistant.

## [0.7.0]

### Changed
- The plugin now focuses on reading and analyzing your Spyglasses data: reports,
  site audits, projects, trends, citations, placement scores, and pitch lists. One
  older skill outside that scope was removed.

## [0.6.4]

### Changed
- Plainer wording for how the tools take their inputs. The tools and the connector
  are unchanged.

## [0.6.3]

### Changed
- Plainer wording for opening a shared report and for signing in. The tools and the
  connector are unchanged.

## [0.6.2]

### Changed
- Clearer wording about how public reports are opened: with their share link.
- The icon moved into the manifest folder, where the directory looks for it.

### Added
- Documentation, support, privacy policy and terms links for the directory listing.

## [0.6.1]

### Fixed
- The connector now has a plain URL, so you can connect it from Claude on the web
  and in the desktop app. Those apps couldn't read the old address, so setup
  couldn't be finished.

### Added
- A Spyglasses icon for the plugin's directory listing.

### Removed
- The `SPYGLASSES_MCP_URL` override and `.env.example`. To test against a dev
  server, add it as a separate connector (see the README).

## [0.6.0]

### Added
- **Pitch lists** in the `spyglasses-reports` skill: three MCP tools for publisher
  target lists (per property or per organization).
  - `list_pitch_lists`, the lists for a property or an organization, with item,
    placed, brand and project-goal counts.
  - `get_pitch_list`, one list's rows: publisher basics (Est. Traffic, DataForSEO
    Domain Rank, AI policy), brand, status, note, citation counts for a 30/90/365-day
    window, placements, the "suggest Placed" flag, and optional AIPVS per row.
  - `add_pitch_list_publishers`, which **writes** inside the user's own account:
    adds up to 200 domains to a list by id, or by name within a property or an
    organization (creating the list when it does not exist). Spends nothing.
- A "Building a pitch list" workflow and a reference section explaining Domain
  Rank (a third-party reference, not an AIPVS input), citation counts and the
  Not tracked case.

## [0.3.0] to [0.5.0]

Releases of a skill that was removed in 0.7.0.

## [0.2.1]

### Fixed
- `spyglasses-reports` SKILL.md frontmatter: the `description` contained an
  unquoted `": "` (colon-space), which YAML parses as a mapping value and
  rejected the whole block. Rephrased so the description parses cleanly — fixes
  the plugin frontmatter error and lets skill loaders (e.g. `npx skills add`)
  read the skill's name and description.

## [0.2.0]

### Added
- **Account data tools** (read-only, scoped to the signed-in user's properties):
  - `list_properties` — discover the brands/sites on the account.
  - `list_projects`, `get_project_insights` — projects and their deep insights
    (metric deltas, weekly trends, goals, annotations).
  - `get_metrics_history`, `get_consistency_history` — AI-visibility and
    brand-consistency trend lines (with an optional `projectId` filter on the
    grounding-search trend).
  - `get_message_tracking` — key-message pull-through over time.
  - `get_answer_summaries` — per-query, week-bucketed full answer text for
    message-drift analysis.
  - `get_citation_intelligence` — citation mix over time, breakdowns, and top
    sources by owner.
- **Scoring tools**:
  - `score_publisher_value` — AI Placement Value Score (AIPVS) for one or more
    publishers, in a brand's context or in general (read-only; never enriches).
  - `score_placement_quality` — AI Placement Quality Score (PQS) for a
    prospective placement, optionally combined with AIPVS into a total
    placement value.
- **Prompts**: `analyze_project`, `track_message_drift`, `citation_mix_trends`,
  `evaluate_publishers`.
- `reference.md` glossary sections for projects/metrics, message tracking &
  drift, AIPVS, PQS, and the citation taxonomies; SKILL.md guidance on the
  property-scoped workflow and building visualizations client-side from the
  returned series.

## [0.1.0]

### Added
- `spyglasses-reports` skill — interpret AI Visibility reports and AI Site
  Readiness audits.
- `spyglasses` MCP connector (`.mcp.json`) pointing at
  `https://www.spyglasses.io/api/mcp`, with tools:
  - `get_ai_visibility_report`, `get_site_audit_summary`,
    `list_site_audit_pages`, `get_site_audit_page` (opened from a share link)
  - `list_reports` (for your organization)
- Plugin marketplace manifest so the plugin installs via
  `/plugin marketplace add orchestra-code/spyglasses-skills`.
