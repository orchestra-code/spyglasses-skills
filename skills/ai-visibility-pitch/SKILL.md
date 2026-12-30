---
name: ai-visibility-pitch
description: Build a pitch package for an agency's prospect from Spyglasses data, in the agency's own identity. Reads the agency profile and the prospect's AI Visibility Report, works out who controls the pages AI assistants cited, checks the facts the assistants gave against the prospect's own site, and optionally adds search data from the DataForSEO connector. Produces findings notes, a proposal and a slide deck. Use when an agency wants to pitch a prospect, prepare a proposal or pitch deck from an AI Visibility Report, or asks what a report shows about a prospect before a sales meeting.
---

# AI visibility pitch package

An agency uses this skill to prepare a pitch for a prospect. Everything in the pitch comes
from data: the prospect's AI Visibility Report in Spyglasses, the pages the AI assistants
cited, the prospect's own website and, when connected, search data from DataForSEO. The
agency's identity and engagement terms come from its agency profile.

The skill produces three files:

1. **Findings notes** (internal): every number with its denominator and source, the
   source breakdown, the fact table with open questions, and the assumptions.
2. **Proposal** (client-facing): the findings that justify the work, a phased plan,
   deliverables, what will be measured, pricing as the profile says, and open questions.
3. **Deck** (client-facing): 10 to 15 main slides plus an appendix.

`reference.md` beside this file holds the source-type table, the proposal and deck outlines,
the DataForSEO calls and the verification checklist. Read it before Step 3.

## Before anything else: the agency profile

Read `agency-profile.md` (the format is in the `agency-setup` skill): in Claude Code, the
working folder or one level up; in a Claude project, the project file of that name.

The profile supplies the agency's name, logo, colors and fonts; its services (`pr`, `seo`
or both); how pricing appears (`include`, `blank` or `omit`); its engagement terms
(`minimumTerm`, `firstPhase`, `alwaysSay`, `neverSay`, `assumptions`, `outOfScope`); and
its document formats and templates. The agency sets all of these during setup and can
change them at any time by editing the file or running `agency-setup` again.

If there is no profile, tell the user the `agency-setup` skill creates one in a few
minutes, and offer to run it. If they want to go ahead without one, ask only for the
agency's name, logo, services and minimum term, and leave everything else out.

**All engagement language comes from the profile, in the agency's own words.** Use
`minimumTerm` and `firstPhase` as written, include every `alwaysSay` line in both the
proposal and the deck, never use anything in `neverSay`, list `assumptions` as written
under "Assumptions and exclusions", and never propose work listed in `outOfScope`. If a
field is empty, leave that part out rather than writing terms for the agency, and tell the
user which setup answer would fill it.

Services decide the sections. With `pr`, include the earned media and third-party pages
work. With `seo`, include the prospect's own pages, search data and technical checks.
With both, include both.

## Connectors

- **Spyglasses connector (required).** It reads the AI Visibility Report, the cited
  pages, the answer text and the account's credit balance. If a tool says the user is not
  signed in, ask them to reconnect Spyglasses from their assistant's connector settings.
- **DataForSEO connector (optional).** The user connects it themselves, from their
  assistant's connector settings, with their own DataForSEO account; its calls are billed
  by DataForSEO, not Spyglasses. It adds: organic traffic estimates and backlink rank for
  the prospect and benchmark domains, Google and AI search volume for brand and category
  searches, and a live Google results page for the prospect's name. Without it, drop the
  branded search section, the search volume table and the traffic comparison, and say in
  the findings notes that they were left out.

## Spending: quote first

Reading reports, pages and answers spends nothing. Three optional steps spend credits or
use a monthly allowance: running an AI Visibility Report when none exists
(`start_visibility_report`), an AI Site Readiness audit (`start_site_audit`) and an AI
Recommendation Report (`start_recommendation_report`, 45 credits when this was written;
read the current cost from `get_organization_profile`).

For each one:

1. Call it without any approval. That starts nothing and returns a quote: what runs, the
   cost, the balance before and after, and how long it takes.
2. Show the user that quote in full and wait for a clear yes to that cost.
3. Only then call again with `approveWith` exactly as the quote gave it.

Never fill in an approval yourself, never treat "go ahead" from earlier as approval of a
cost the user has not seen, and ask separately for each start. A cost of 0 still needs a
yes, because it uses the allowance. If the balance is too low, say so and that credits
are bought in the Spyglasses app. Do not call any other tool that writes to the account
(creating properties, saving buyers, adding to pitch lists) unless the user asks for it.

## Step 1: Find the data, then ask

Gather silently first, so the questions are specific:

- `list_my_organizations`, then `list_properties` with the organization to find the
  prospect's property (prospects may need `includeProspects`).
- `list_reports` for the organization: every AI Visibility Report and site audit for the
  prospect's domain, with their share links.
- `list_recommendation_reports` for the property, and `get_organization_profile` for the
  credit balance and costs.

If no AI Visibility Report exists, offer to run one (quote first, above). Then ask, in one
round of up to four questions, only what would change the work:

- **Audience:** who will be in the room, what they care about, live meeting or pre-read.
- **Thesis:** an opening line the user wants to lead with, and any source behind it.
- **Prospect facts:** where the prospect's official facts live (a fact sheet, FAQ or
  pricing page), if the user knows. If not, treat conflicts as open questions.
- **Scope and constraints:** products, markets or buyers to stress; claims to avoid; the
  deadline. Offer the optional paid steps here, each with its quote.

If the user says to go ahead without answers, use the defaults, list the assumptions at
the top of the findings notes, and repeat them in your final message.

## Step 2: Read the report and describe the baseline exactly

Call `get_ai_visibility_report` with the share link (the last part of the link after
`/reports/`). For reports with `reportVersion: 2`, describe the baseline from the report
itself, never from memory:

- **How many questions, of which kinds:** `method.questions` lists them with each
  question's type (for example segment-specific, budget-conscious, best in category, use
  case, solution comparison). State the count and the kinds.
- **Which assistants, and how many answers came back:** `method.roster`, and
  `mentions.answers.collected` and `notCollected`. A question an assistant did not answer
  is not a miss; leave it out of the denominator and say so.
- **The separate identity question** (`accuracy.question`, asked from memory and with web
  search) measures accuracy, not presence. Keep its answers apart from the buying
  questions.
- **Competitors** are the brands the assistants named most often for these questions, not
  the prospect's chosen competitors. Describe them that way.

Use one denominator for every share figure ("named in 19 of 23 answers"), and give the
same basis to every brand. `get_competitor_share_of_voice` with `windowDays: 30` gives the
pooled counts for the prospect and each competitor; for a single report it matches the
report's counts.

**Check the brand lists against the answers.** `get_answer_drilldown` with the report's
date and a `queryId` returns each assistant's full answer text, the brands detected and
every cited page. Read the answers behind the headline numbers, especially very short
ones, and check two things: that the brands detected match the brands the text names,
and that each competitor's aliases are covered (a product name such as "Workday" for
"Workday HCM"). If they disagree, report the counts as measured, give the corrected
reading in the findings notes, and tell the user. The proposal and deck always use the
report's own counts and denominator, every assistant included, so the client can match
each figure to the report.

Also read: `get_ai_visibility_citations` (cited pages and source types),
`get_ai_visibility_grounding` (the web searches the assistants ran) and
`get_ai_visibility_recommendations` (the report's actions). Large results save to a file;
parse them with Python.

## Step 3: Who controls the cited sources

This is the core of the analysis. Sort the pages the assistants cited by who controls
them, using the table in `reference.md`, for the prospect and two or three benchmarks:
one or two brands named most often, and if possible a comparable brand that was named
less.

- The report's `sources` sets give the totals by source type for the buying questions and
  for the identity question. `get_ai_visibility_citations` lists the most-cited pages with
  their type and whether each page mentions the prospect.
- `get_citation_intelligence` for the property gives citations by domain, with owner type
  and the brands each domain's pages mention. It runs to several hundred KB: let it save
  to a file and parse it with Python.
- Page-content mentions of brands other than the prospect can be incomplete. Before
  comparing brands on them, open two or three cited pages and check. If they undercount,
  compare benchmarks on what is reliable instead: citations of each brand's own domain,
  pages each brand publishes about the others, and the citations in the answers that
  named each brand.

Name each brand's pattern in one plain line, such as "its own comparison guides are cited
for category questions". Note brand-family effects (one name covering several products)
and name collisions.

Quote one or two answers that leave out or misdescribe the prospect, with the assistant
and question.

## Step 4: Facts

Start from the report's `accuracy` section: each error with the assistant's words, what
the prospect's site says, and the page it came from; the fact sheet; and the concerns the
assistants raised, grouped by theme.

Then open the prospect's own pages (fact sheet, FAQ, pricing, contact, about) and the top
third-party pages about the prospect. Build a table: claim, where it appears, what the
official source says, and status (correct, outdated, conflicting, or open question).

- A claim the report marks as wrong can match another of the prospect's own pages. That
  is a conflict on the prospect's own site, and the first thing to fix.
- Find where a wrong claim comes from: the identity answers' cited pages, and (with
  DataForSEO) the pages that rank for the prospect's name.
- A concern that the prospect's own pages confirm (for example, a feature sold as an
  add-on) is not an error. List it as a question buyers raise.
- Never resolve a conflict by guessing. Mark it as an open question for the first phase.

## Step 5: Search context (only with DataForSEO)

Use the calls in `reference.md`, at most 10 per pitch unless the user asks for more, and
only where a number answers a question in the story. Say which numbers are national
monthly estimates and which come from a live results page on a given date.

## Step 6: Technical readiness

The report's `siteAccess` section shows whether each assistant's crawler may read the
site, structured data on the home page, and whether the home page's text is in the raw
HTML. If an AI Site Readiness audit exists, use `get_site_audit_summary` and
`list_site_audit_pages` to find the weakest pages. If none exists, offer one (quote
first). Check any JavaScript-rendering finding on a few pages before reporting it;
consent banners can cause false findings. When everything checks out, say so in one line
and give the slide to something else.

## Step 7: Write the deliverables

Write the findings notes first; every number in the proposal and deck must trace to them.
Then the proposal, then the deck, using the outlines in `reference.md` as starting points.

- **Formats** come from the profile (`formats.proposal`, `formats.deck`, and any template).
  Read the format's skill (for a .pptx, the pptx skill) before building.
- **Identity:** the agency's logo on the cover or title slide, its colors, and its fonts
  (a plain sans-serif when none are on file). No Spyglasses branding.
- **Pricing** follows `pricing.mode`: the agency's lines and amounts, a blank table with
  the minimum term noted, or no pricing section.
- **Client-facing documents** carry no internal notes, no tool or product names, and no
  caveats about how the data was collected. Call the products by what they measure ("an
  AI visibility report", "a site readiness audit"). When a figure needs a caveat, state it
  as a fact about the data ("Google's AI Overviews returned answers to 3 of the 5
  questions").
- **The plan** describes the work and what each phase measures and delivers. It can say
  what the data suggests changing; it never promises how assistants will respond.
  Each measure is something to track and report, with today's value as the start.

For an AI Recommendation Report, use that name.

Render every slide to an image and fix overflow before delivering. Then run the
verification checklist in `reference.md`, and in your final message list the files, the
assumptions, the open questions, and any data you could not verify.

## Style

Plain, specific and short. American English. Numbers with units, dates and denominators.
Say what was measured and how before the finding. No em dashes in generated copy. Lists use
the Oxford comma. No coined labels. Never fabricate a statistic, date, quote or fact. Say
clearly when data is thin and what would firm it up.
