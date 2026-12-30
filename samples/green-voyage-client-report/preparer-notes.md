# Preparer notes: Green Voyage Canoes, December 2026

For Orchestra Agency only. Do not send to the client.

- **Client:** Green Voyage Canoes (greenvoyagecanoes.com), property `cmmndwhf9000004l7zlnwpj72`,
  organization Orchestra Agency (`iL04LDTfM4k4nTDmbbL8CbGcZBcHd0OW`).
- **Profile read:** `samples/orchestra-agency/agency-profile.md`. Services `[pr, seo]`, so the
  report has both an earned media and a website section. Cadence monthly, comparison
  previous-equal-window, sign-off "The Orchestra Agency team". Fonts not on file, so the Word
  file uses Arial.
- **Data read on:** December 20, 2026, around 13:44 UTC, in one session.

## Windows

| | Window | How it was set |
|---|---|---|
| Period | November 20, 13:44 UTC to December 20, 13:44 UTC, 2026 | `windowDays: 30` / `days: 30` count back from the moment of the call |
| Comparison | October 21 to November 20, 2026 | the equal window before it |

The brief for this sample named November 20 to December 19. The windowed tools
(`get_competitor_share_of_voice`, `get_recommendation_categories`, `get_site_consultations`)
cannot take an end date and include the nightly run of December 20 (06:30 UTC). To keep every
number in the client document on one window, the period runs to December 20.
`get_citation_intelligence` was called with `startDate 2026-11-20`, `endDate 2026-12-20` to
match. Cutting the December 20 run out would change the headline to 17 of 76 answers (22%)
and the counts to Wenonah 46, Esquif 24, Northstar 23, Nova Craft 22, Old Town 19, Green Voyage
17, and Clipper 1 (Northstar moves ahead of Nova Craft; Green Voyage stays sixth). See "Open
questions".

## The measurement check

`get_metrics_history` (`startDate 2026-06-01`, `endDate 2026-12-20`, 114 points, saved and parsed; then `startDate 2026-12-14`, `endDate 2026-12-21` to add the December 20 run):

| Dates | Source | Questions per night | Assistants |
|---|---|---|---|
| June 1 to September 14 | nightly | 14 (one night, August 13, ran 9 on ChatGPT only) | ChatGPT, Gemini, AI Overviews (Perplexity also July 26 to 29) |
| July 21 | full report | 5 | five |
| **September 15 to December 14** | **none** | | |
| December 15, 13:44 | nightly | 1 (first run of the new project) | ChatGPT, Gemini |
| December 15, 13:55 | full report `greenvoyagecanoes-com-6249` | 5 | ChatGPT, Gemini, AI Overviews, Claude, Perplexity |
| December 16 to 20 | nightly | 4 | ChatGPT, Gemini, AI Overviews |
| December 19, 22:01 | full report `greenvoyagecanoes-com-vhqq` (v2) | 5 | five |

Findings:

1. **The comparison window is empty.** No runs between September 14 and December 15. Every
   windowed tool reports the earlier window as null or zero (`brandPreviousShareOfAnswers: null`,
   `previous: null` on recommendation categories, `previous: {own 0, competitor 0, thirdParty 0}`
   on site consultations). Site consultations shows `delta: competitor +13, thirdParty +8`:
   that is the empty window, not a change, and it is not reported as one.
2. **The question set changed.** The summer project (`cmn7ge439000004l4x1wn2w7q`, March 26 to
   September 14) ran 14 questions; the current SEO project (`cmxor5rlp000408lca3kab3r7`, from
   December 15) runs 4. Only one question ran in both: "Which canoe manufacturers use
   sustainable materials like recycled carbon fiber and FSC-certified wood?"
   (`cmmnov8sf000m04l8hxczpldr`). On September 14 it named Green Voyage in 3 of 3 answers, the
   same pattern as December. I did not tally August 16 to September 14 for that question (it
   would take 30 day-by-day drill-downs) and the window is not the comparison window anyway.
3. **Decision:** December is the baseline. The client document says tracking restarted with
   a new set of questions and that January will be the first like-for-like comparison. It does
   not compare with the summer: summer share ran 0% to 20% a night on 14 questions, December
   25% to 36% on 4, and most of that gap is the denominator.

## Two measurement types inside the period

The pooled 30-day figures (`get_competitor_share_of_voice`) take one row per day, and on a day
with a full report the row is the report run. The 88 answers are:

| Day | Row used | Answers | Green Voyage named |
|---|---|---|---|
| Dec 15 | full report (5 questions, 5 assistants) | 22 | 2 |
| Dec 16 | nightly | 10 | 3 |
| Dec 17 | nightly | 12 | 3 |
| Dec 18 | nightly | 11 | 4 |
| Dec 19 | full report (5 questions, 5 assistants) | 21 | 5 |
| Dec 20 | nightly | 12 | 3 |
| **Total** | | **88** | **20** |

The December 15 and December 19 nightly runs (1 answer and 11 answers, 0 and 4 named) are not
in the pool. Daily tracking alone (December 15 to 20) is 17 named, 58 answers by the metrics
history's opportunity counts, 29%. The client document uses the pooled 88 because it is the
basis the competitor ranking uses, and explains the two measurement types in "How we measured".

Within the period, the two full checks are like for like (same 5 questions, same 5 assistants):
2 of 22 on December 15, 5 of 21 on December 19. Four days apart and tiny samples; the
difference is Gemini and Claude naming Green Voyage on the sustainable materials question on
the 19th. Not reported to the client as a change.

## Where every number comes from

| Client document | Value | Tool and arguments | Field |
|---|---|---|---|
| Named in 20 of 88 (23%) | 20 / 88 | `get_competitor_share_of_voice` `windowDays 30`, `includeSeries true` | `brandAnswersNamedIn`, `answersAnalyzed`, `brandShareOfAnswers 22.7` |
| Sixth of seven | rank 6 | same | `brandRank`; competitors' `rank` and `verdict` |
| Wenonah 53 (60%), Esquif 28, Nova Craft 26, Northstar 23, Old Town 21, Clipper 1 | | same | `competitors[].answersNamedIn`, `shareOfVoice` |
| 17 of 22 on sustainable materials; 3 of 66 elsewhere; per-question table | | `get_answer_drilldown` `date` 2026-12-15, 16, 17, 18, 19, 20 (no other filters) | count of `executions` and `mentioned`, and `brandsNamed` for Wenonah, per `queryId`. Totals reconcile to 88 / 20 / 53 |
| By assistant: Gemini 8/26, AI Overviews 6/16, ChatGPT 5/26, Claude 1/10, Perplexity 0/10 | | same six drill-downs | `platformKey` per execution |
| 12 recommendations, 10 best for sustainable materials | | `get_recommendation_categories` `windowDays 30` | `summary.counts` (top choice 4, one of many 8), `bestForThemes` base 12, "Sustainable materials" count 10 |
| Three answers questioned its claims; one on contact details | 3 | same | `cautionThemes`: "Unverified business and product claims" 3 of 3; "Unreachable contact details" 1 (its description mentions a 555 phone number) |
| Gemini said founded in 2017; site says 2003 | | `get_ai_visibility_report` `greenvoyagecanoes-com-vhqq` | `accuracy.errors[0]`, source `/our-story` |
| 14 pages about an unrelated Australian business | 14 | same | `verdict`. The verdict names the sole trader who holds that business name; the client document leaves the name out |
| 1,054 citations across 86 answers; 22 own (2%), 133 competitor, 899 other | | `get_citation_intelligence` `startDate 2026-11-20`, `endDate 2026-12-20` (685 KB, saved and parsed) | `summary`, `topCitationSources[].ownerType` summed |
| No third-party page mentioned Green Voyage | 0 | same | `summary.earnedMedia.thirdPartySourcesMentioningBrand 0`; no third-party row has `mentionsOurBrand: true` |
| Paddling Magazine 31 citations, all five assistants, mentions all five competitors | | same | `topCitationSources` row `paddlingmag.com`: `citations 31`, `platforms` (5), `contentMentions` (5 competitors) |
| ChatGPT searched within Northstar 6, Wenonah 6, Esquif 1; never Green Voyage; 59 answers that searched | | `get_site_consultations` `days 30` | `domains`, `current.own 0`, `totalExecutions 59` (excludes questions that name the brand) |
| Site open to all assistants; no-JavaScript check; WebSite and Product data missing | | `get_ai_visibility_report` `greenvoyagecanoes-com-vhqq` | `siteAccess.assistants`, `siteAccess.checks` (`website` fail, `product` fail on `/shop`, `nojs` ratio 1) |
| Company facts in "What we need from you" | | same | `accuracy.factSheet` (Ownership, Location) |

`get_message_tracking` (`startDate 2026-10-21`, `endDate 2026-12-20`) returned no messages:
no key messages are tracked for this client, so the report has no message section.
`list_prompt_tags`: no tags, so no theme slices.

## Thin samples and things that did not reconcile

- **Six days of data.** `daysMeasured 6`. The tool does not flag it `thin` (88 answers is above
  its 20-answer floor), but every per-question count is small: 8 to 22 answers.
- **Claude and Perplexity** appear only in the two full checks, 10 answers each. AI Overviews
  answered only 1 of 5 questions in the December 19 check (the report is marked `partial`,
  4 answers not collected).
- **Answer counts differ by tool:** 88 pooled answers (competitor share), 86 answers with
  citations (citation intelligence), 63 daily-tracking answers judged (recommendation
  categories), 58 daily-tracking opportunities (metrics history), 59 answers that searched
  (site consultations). Each sentence in the client document uses one tool's own numerator and
  denominator.
- **Own-site citations differ by tool:** citation intelligence counts 22 of 1,054 for the
  period; the December 19 report counts 38 of 365 for that one check, including answers to
  "What is Green Voyage Canoes?". The client document uses the period figure only.
- **Recommendation categories** cannot take an end date; its 30 days match the period used.
- **The site audit** (`greenvoyagecanoes-com-06te`) is from March 2026. Not quoted, and not
  re-run (a new audit spends credits).
- **"Carbon neutral since 2018"** is a claim on the site that no assistant repeated in the
  December 19 check (`messages[].repeatedBy` empty). Left out of the client document to keep it
  short; useful context for action 3.

## What the skill asked the agency for

"What did you do for this client in this period: pitches, placements, published pages, site
changes, or anything else? Notes, a list, or a link to your tracker all work."

Green Voyage Canoes is a demo brand with no agency activity, so the section is a marked
fill-in. Replace it before sending.

## Open questions before sending

1. **Period end date.** Keep November 20 to December 20 (matches every windowed tool), or cut
   to December 19 and recompute from the drill-downs (17 of 76; Northstar moves ahead of Nova Craft)?
2. **Custom hull page.** Action 2 says "add or expand" because I did not check whether the site
   already has a page on hull options and build times.
3. **The unrelated Australian business.** Worth a sentence in a pitch or on the About page to
   make clear which company Green Voyage Canoes is? The client document only reports it.
4. **Tracked questions.** The four nightly questions leave out custom builds, lead times, and
   materials comparisons that the summer set covered. Confirm with the client (item 5 of
   "What we need from you") before changing anything.
