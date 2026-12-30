# AI visibility pitch: reference

## Who controls each cited source

Sort every cited page into one row. The last column is who can change what the page says,
which decides who owns each recommendation in the plan.

| Source type | Who controls it | Examples |
| --- | --- | --- |
| Owned: the prospect's site | The prospect | Home, product, pricing, FAQ, help center, blog |
| Owned: parent or network site | A parent brand, franchisor, network or holding company | A hotel brand's residence pages; franchisor location pages |
| Another vendor's site | A competitor | A competitor's "best of" list, comparison page or pricing guide that names the prospect |
| Editorial | Publishers (the PR channel) | Trade press, business, technology and local media |
| Review sites and directories | The directory, fed by user reviews and vendor profiles | Software review sites, marketplaces, comparison directories |
| Other companies' guides and lists | Their publishers | Affiliate lists, consultancy and blog roundups |
| Reference | Editors and institutions | Wikipedia, company databases, analyst and government pages |
| Community | No one, though it can be joined | Reddit, forums, YouTube, LinkedIn |
| Partners | Partners | Integration partners or suppliers that list the prospect |

How to read the report's own labels: the prospect's pages (labeled with its name, as in
"Acme's pages") are owned; "Competitors' sites" is another vendor's site; "Press and media" is editorial; "Directories
and reference" splits between review sites and reference; "Other companies' pages" is
mostly guides and lists; "Social and community" is community.

## Proposal outline

1. **What we looked at:** the baseline described exactly (questions, kinds, assistants,
   answers returned, date). Include the profile's `alwaysSay` lines here.
2. **What we found:** four to six findings, each with its number and denominator.
3. **Why it matters:** the sources behind the answers, by who controls them.
4. **The plan:** phases over the profile's `minimumTerm`. The first phase uses
   `firstPhase` as written. Each phase lists its work and its deliverables. Assign each
   piece of work to the channel that controls the source (own site, editorial, review
   sites, reference pages).
5. **Timeline:** workstreams by week or month.
6. **What we will measure:** each measure with today's value from the report. Each measure
   is something to track and report.
7. **Investment:** by `pricing.mode` (lines and amounts, a blank table, or nothing).
8. **Assumptions and exclusions:** the profile's `assumptions`, as written. Leave the
   section out when the profile has none.
9. **Open questions** for the first phase.
10. **Appendix:** method and sources.

## Deck outline

A starting point, not a fixed template. Keep the main content to 10 to 15 slides, about one
to one and a half minutes each, and drop or merge slides the findings do not support.

1. Title: the agency's logo, the prospect's name, the date.
2. The question: the user's thesis, or what the report asked and of whom.
3. The baseline: the prospect against the brands named most often, with the denominator
   and the `alwaysSay` lines.
4. Where the prospect is missing: the questions and assistants that left it out, with one
   quoted answer.
5. Section divider: what we found.
6. Who controls the sources the assistants cited (one chart).
7. How the leading brands show up (one line per benchmark).
8. Facts that disagree (table, open questions marked).
9. Concerns the assistants raise, and what the prospect's own pages say.
10. Branded search (with DataForSEO only).
11. Website readiness (three or four stat tiles, or one line if nothing needs fixing).
12. Section divider: the plan.
13. Phases (the first uses `firstPhase` as written).
14. What we will measure, with today's values.
15. Investment (by `pricing.mode`), with the minimum term.
16. Next steps.
17. Appendix: method, every question asked, benchmark detail, fact sources.

Speaker notes carry the detail behind each slide. Branding is the agency's logo on the
title, its colors, and a small footer mark.

## DataForSEO calls

Use only what answers a question in the story. Note the date of each call.

| Call | What it adds |
| --- | --- |
| `dataforseo_labs_bulk_traffic_estimation` | Estimated monthly organic traffic and ranking keyword count for the prospect and benchmark domains, in one call |
| `backlinks_bulk_ranks` | A 0 to 100 backlink rank per domain, in one call |
| `dataforseo_labs_google_keyword_overview` | Google monthly search volume, trend and difficulty for brand and category searches |
| AI keyword search volume | DataForSEO's estimate of how often the same terms are used in AI assistants |
| `serp_organic_live_advanced` | A live Google results page for the prospect's name: who ranks, the knowledge panel, and the pages Google's AI Overview cites |
| `dataforseo_labs_google_ranked_keywords` | Which pages rank for brand or category terms (filter with a keyword pattern; parse the file with Python) |
| `on_page_content_parsing` | A page's text without rendering, to check a JavaScript finding |

Labs data is national and monthly and lags; a live results page is one location on one
day. Say which each number is.

## Verification before delivery

- Every number in the proposal and deck appears in the findings notes with its source.
- Every share figure uses one stated denominator, the same for every brand.
- The baseline is described exactly as the report measured it: number of questions, their
  kinds, the assistants, and answers returned.
- Brand lists were checked against the answer text, and competitor aliases were checked.
- Every fact about the prospect comes from its own pages; conflicts are open questions.
- Technical findings were checked on more than one page.
- `minimumTerm`, `firstPhase` and every `alwaysSay` line appear in both the proposal and
  the deck; nothing from `neverSay` appears anywhere.
- No tool names, product names or internal caveats in the client-facing files.
- No paid step was started without the user's yes to its quote.
- Every slide was rendered and checked for overflow.
