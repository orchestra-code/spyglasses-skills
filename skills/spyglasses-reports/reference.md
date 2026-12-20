# Spyglasses metrics reference

## AI Visibility Report

- **Queries analyzed** — the set of representative questions Spyglasses ran across the AI platforms for this subject.
- **Brand mentions** — count of analyzed answers that mention the brand.
- **Share of voice (SOV)** — % of analyzed queries where the brand is mentioned. Reported overall and per platform.
- **Citations** / **citation rate** — citations is the count of answers that link the brand's own domain; citation rate is citations ÷ mentions. High SOV with a low citation rate means answers name the brand but link to other sites.
- **Per-platform breakdown** — mentions / SOV / citations for ChatGPT, Gemini, Claude, Perplexity, and Google AI Overview.
- **Brand consistency score (0–100)** — how consistently the platforms describe the brand against its source-of-truth identity (tagline, category, ICP, features). A low score means the platforms' descriptions differ from that identity or from each other.
- **Competitor share of voice** — SOV/mentions/citations for competitors, with **gap queries**: questions where a competitor appears and the brand does not.
- **Technical readiness** — overall + structure/accessibility/readability/performance sub-scores for the brand's site (a lighter-weight cousin of the full site audit).
- **Recommendations** — the report's prioritized recommendations, grouped by role.

## AI Site Readiness Audit

Overall score is a weighted average of seven dimensions (0–100 each). Pages are
scored individually; the summary aggregates them and flags priority issues.

| Dimension | Weight | What it measures | What a low score shows |
| --- | --- | --- | --- |
| Static Content Ratio | 22% | How much content is visible without JavaScript | Much of the content loads only with JavaScript |
| Citation Readiness | 20% | How the content is structured: headings, and passages that stand on their own | Few headings, or passages that depend on the text around them |
| Structured Data | 18% | Whether the right JSON-LD schemas are present and complete | Expected schema.org markup is missing or incomplete |
| Performance for AI | 14% | How fast and efficiently content is delivered to AI crawlers (TTFB, HTML size) | Slow time to first byte or a large HTML payload |
| E-E-A-T Signals | 14% | Trust and authority signals at brand and page level | Little author attribution, organizational context or credibility information |
| Readability | 10% | Whether content is written at an appropriate reading level | Prose above the target reading level |
| Accessibility | 10% | Whether the page meets core accessibility standards | Gaps in semantic HTML, alt text or heading hierarchy |

### Per-page detail (`get_site_audit_page`)
- **Findings** — specific issues with severity (`high`/`medium`/`low`), status (`red`/`yellow`/`green`), and a recommendation.
- **Technical metrics** — performance (TTFB, HTML size), text length, content stats.
- **Chunk analysis** — how the page splits into chunks: chunk quality score, the most self-contained chunk, **structural deserts** (long stretches with no headings or structure), and each chunk's length against the amount of text AI systems read at once.

### Status bands
Scores map to **red** (low), **yellow** (middle) and **green** (high) bands.

## Projects & historical metrics

- **Property** — a brand/site the user tracks (the unit of account-scoped data). Get a `propertyId` from `list_properties`.
- **Project** — a bundled, time-bound tracking effort over a set of tracked queries ("prompts") with **goals** (page-group or publisher citations). `get_project_insights` returns:
  - **Metric deltas** — start vs. current for consistency, SOV, mentions, citations, citation rate (each with a change and direction).
  - **Weekly trend** — a per-week series of consistency / SOV / mentions / citations for charting.
  - **Goals** — type (`PAGE_GROUP` / `PUBLISHER`), status (pending / hit / missed), and first-hit details (date, citation, platform).
  - **Annotations** — a timeline of events (manual or auto-generated when a goal is first hit).
- **`get_metrics_history`** — one trend point per report / nightly run: overall SOV, mentions, citations, citation rate, plus a per-platform breakdown. With a `projectId`, also returns grounding-search ranking trends scoped to that project's queries (brand vs. best-competitor SERP position, gap flag).
- **`get_consistency_history`** — overall brand-consistency score over time, plus per-platform scores.

## Message tracking & drift

- **Key message** — a tracked phrase/claim with an intended **sentiment**. `get_message_tracking` returns, per message, the **mention rate** (% of scanned AI executions that pulled the message through) over time, plus first/latest values and the change in percentage points.
- **Answer summary** — the LLM's main answer text for one tracked query on one platform in one run. `get_answer_summaries` returns the **full** text for one query, bucketed by week (one representative answer per week per platform). Compare weeks to detect **message drift** — how the wording, claims, or framing AI uses for the brand changes over time. (The MCP returns raw text; you do the comparison and summary.)

## AI Placement Value Score (AIPVS) — `score_publisher_value`

A composite **0–100** score for a publisher domain, built from three layers (weights):

- **OAB — Organic Authority Baseline (40%)** — the domain's search authority (PageRank percentile, estimated traffic value, top-position quality, commercial value, category relevance to the brand).
- **ACA — AI Citation Accessibility (35%)** — the share of AI crawlers the domain allows vs. blocks, weighted by each crawler's market share.
- **ATI — AI Training Influence (25%)** — an estimate of the domain's presence in AI training data, with a brand-domain uplift when scored in a brand's context.

Outputs: composite **AIPVS** (0–100), **tier** + label (**Premium / Strong / Moderate / Limited**), **AI impact multiplier** (~0.40–1.00, the citation/training multiplier applied to organic authority), **confidence** (`exact` | `estimated`) with a reason, and per-layer detail. `needsEnrichment: true` means the publisher's organic metrics haven't been fetched yet, so the score is an estimate. Scored **in general** (publisher only) or **in a brand's context** (with `propertyId`, which adds category relevance + ATI uplift).

## AI Placement Quality Score (PQS) — `score_placement_quality`

A **0–100** score for a *placement* (where and how a brand appears on a page), independent of the publisher. Weighted sub-scores (prospective default weights): **position 30%**, **chunk 20%**, **type 20%**, **editorial 15%**, **link 15%**; then multiplied by a **sentiment multiplier**.

- **Position** — where on the page (nearer the top scores higher): top <10% → 1.0 down to ≥90% → 0.20.
- **Type** — `dedicated_article` 1.0, `roundup_top` 0.85, roundup top/middle/bottom third 0.75/0.60/0.45, `passing_mention` 0.40, `sidebar_widget_biobox` 0.30, `quote_only` 0.25.
- **Editorial control** — `full_authorship` 1.0, `collaborative` 0.85, `quoted` 0.70, `mentioned` 0.50, `unpredictable` 0.35.
- **Link attribute** — `dofollow` 1.0, `nofollow` 0.6, `sponsored` 0.5, `ugc` 0.4, `no_link` 0.3.
- **Sentiment multiplier** — strongly negative 0.0–0.2, mildly negative 0.5, neutral 1.0, mildly positive 1.15, strongly positive 1.3. (Prospective scoring assumes neutral chunk 0.7 and neutral sentiment 1.0.)

**Total placement value** = AIPVS × PQS ÷ 100, combining the publisher score and the placement score.

## Citation taxonomies (`get_citation_intelligence`)

Each cited source is classified along several axes (counts roll up into the breakdowns):

- **Media type** — `owned`, `earned_press`, `earned_mention`, `review_platform`, `social_community`, `reference`, `video_platform`, `third_party`, `unclassified`.
- **Authority type** — `academic`, `government`, `major_media`, `trade_media`, `analyst`, `professional_org`, `review_aggregator`, `encyclopedia`, `company`, `unclassified`.
- **Content format** — `listicle`, `how_to_guide`, `review`, `research_data`, `case_study`, `video`, `podcast`, `news`, `reference`, `standard`, `unclassified`.
- **Owner type** (of a citation source domain) — `brand` (the property's own domain), `competitor` (a tracked competitor), or `third_party`.

`historicalData` is the trend series — one point per report/day with total/owned/listicle counts and per-axis breakdowns — use it to chart how the citation mix shifts over time. A high **listicle rate** or a low **share of owned** means more of the cited pages are third-party roundups than the brand's own pages.

## Pitch lists (`list_pitch_lists`, `get_pitch_list`, `add_pitch_list_publishers`)

A **pitch list** holds publishers *before* the story runs (the outlets a PR team intends to pitch); a coverage group holds placement URLs *after* it runs. Property lists belong to one brand; organization lists span an agency's clients and each row may name a brand or none.

Per row: `publisher` (`name`, `organicEtv` = Est. Traffic, `domainRank` = DataForSEO Domain Rank 0–100, `aiPolicyStatus`, `enrichmentPending`), `brand` (organization lists), `status` (`TARGET` | `PITCHED` | `PLACED` | `DECLINED`), `statusChangedAt`, `note`, `citations` (`total`, `byPlatform`, `lastCitedAt`, `truncated`), `citationsTracked`, `placements`, `suggestPlaced`, and with `includeAipvs` an `aipvs` (`score`, `tier`, `tierLabel`).

- **Domain Rank** is a backlink-based authority score from DataForSEO, shown beside Est. Traffic because PR teams know that shape (Domain Authority / Domain Rating). It is **not** part of AIPVS: a high Domain Rank site that blocks AI crawlers can still carry a low AIPVS.
- **Citations** count answers from the brand's tracked prompts that cited a page on the publisher in the window (default 90 days). `citationsTracked: false` (and `citationsDisplay: "Not tracked"`) means the row's brand is a hidden scoring-only brand with no tracked prompts; rows with no brand count across every tracked brand in the organization. `truncated: true` means the count is a floor.
- **`suggestPlaced`** is true when a scored placement on that publisher landed after the row was added while the row is still Target or Pitched; it never changes the status by itself.
- **Sharing**: `shareIncludesDeclined` says whether the list's public share page shows Declined rows. The share link itself is never returned.
