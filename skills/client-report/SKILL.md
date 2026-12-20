---
name: client-report
description: Write a recurring AI visibility report for one of an agency's clients from its Spyglasses tracking data, as a draft for the agency to review. Reads how often AI assistants named the client and its competitors in a reporting period, compares it with the period before, explains the change from the questions, assistants, sources, and site checks behind it, and lists next actions with owners. Writes a client document in the agency's branding and separate preparer notes. Use when an agency asks for a client report, a monthly or weekly AI visibility update, a client recap, or wants to schedule one.
---

# Client report

An agency uses this skill to turn a client's Spyglasses tracking data into a short, recurring
report the client can read. Each run writes a **draft** for the agency to review. Nothing is
sent to the client: the agency reads the draft, fills in what only it knows, and sends it
themselves.

Every run writes two things:

1. **The client document.** Presentation-ready, in the agency's branding, signed by the agency.
2. **Preparer notes.** A separate file for the agency only: method, windows, data caveats,
   thin samples, changes to the tracked questions, the source of every number, and open
   questions. Nothing from the preparer notes goes into the client document.

The skill reads data and writes files. It never starts a report, audit, or scoring run, never
adds or changes anything in the Spyglasses account, and never emails or posts anything.

## Before starting

1. **Read the agency profile** (`agency-profile.md`; the `agency-setup` skill says where it
   lives). Use `agency` (name, logo, colors, fonts), `services`, `clientReports`
   (`cadence`, `comparison`, `audience`, `signOff`), and from `engagement` the `neverSay`
   wording and the `outOfScope` work, which no action may propose. The agency sets these
   during setup and can change them by editing the file. If there is no profile, suggest running
   `agency-setup` first. If the user wants to go ahead without one, ask only for the agency
   name, the services (PR, SEO, or both), the cadence, and the sign-off name, and leave logo
   and colors plain.
2. **Find the client.** Call `list_properties` (with `organizationId` when the user belongs to
   several organizations; `list_my_organizations` lists them) and confirm the property with
   the user by name and domain.
3. **Set the period.** The period is the cadence counted back from today: 7 days for weekly,
   30 for monthly, 90 for quarterly. The comparison window is the period of equal length
   immediately before it. The windowed tools count back from the moment they are called, so
   make every call in one session and give `get_metrics_history` and
   `get_citation_intelligence` start and end dates that match. Write the period with dates
   ("November 20 to December 20, 2026"), never only "last month".
4. **Ask what the agency did this period**, once, in one question: "What did you do for this
   client in this period: pitches, placements, published pages, site changes, or anything
   else? Notes, a list, or a link to your tracker all work." If the user has nothing to give
   (or this is a scheduled run), leave the section as a clearly marked fill-in. Never invent
   activity and never infer it from the data.

## Check the measurement before comparing anything

This step decides what the "what changed" section is allowed to say. Do it before reading any
other tool.

Call `get_metrics_history` with dates covering both windows (and some days before them). Each
point carries `source` (nightly tracking or a full report), `totalQueries`, and
`measuredPlatforms`. Look for:

- **Gaps.** Days with no points. A window with no points has no data: it is not a zero.
- **A changed question set.** `totalQueries` differs between windows (for example 14 questions
  in one, 4 in the other). Fewer questions changes the denominator, so a share can jump with
  nothing else changing.
- **Changed assistants.** `measuredPlatforms` differs between windows.
- **Mixed sources.** Full report runs ask a different set of questions across more assistants
  than nightly tracking. On a day with a full report, the pooled share and the day's drill-down
  read the report run.

Then decide:

- **Same questions and assistants in both windows:** compare the two windows directly.
- **Questions changed, but some ran in both windows:** compare only those questions. Use
  `get_answer_drilldown` per day to count answers and mentions for each shared question, and
  say in the client document that the comparison covers those questions only.
- **The earlier window has no data, or nothing overlaps:** this period is the baseline. Say so
  plainly in the client document ("tracking restarted on December 15 with a new set of
  questions, so this month sets the starting line"), and put the details in the preparer
  notes. Do not compare with an older window of a different length or question set.

Any delta a tool returns against an empty earlier window (a `previous` of zero, a null
`shareOfAnswersDelta`) is not a change. Never report it as growth.

## Gather the data

Call these for the client's property. Read each tool's description and follow its rules on
thin samples, empty slices, `basis`, overlapping tags, and null versus zero.

| Purpose | Tool and arguments | What to take |
|---|---|---|
| Headline and competitors | `get_competitor_share_of_voice` with `windowDays` equal to the period and `includeSeries: true` | `brandAnswersNamedIn` of `answersAnalyzed`, each competitor's `answersNamedIn`, `rank`, `verdict`, `daysMeasured`, `thin`, `basis` |
| Measurement check and trend | `get_metrics_history` with `startDate` and `endDate` | points per day, `source`, `totalQueries`, `measuredPlatforms` |
| Per question and per assistant | `get_answer_drilldown` for each measured day (`date`) | each question's text and answers, `brandsNamed`, `mentioned` per assistant |
| How AI recommends the client | `get_recommendation_categories` with the same `windowDays` | top choice, one of many, cautioned, `cautionThemes`, `bestForThemes`, `citedNotRecommended` |
| Sites assistants searched directly | `get_site_consultations` with `days` equal to the period | own, competitor, and third-party counts; `totalExecutions`; `domains` |
| Sources cited | `get_citation_intelligence` with matching `startDate` and `endDate` | owner split, `topCitationSources`, sources that mention the client. The result is large: save it and read it with a script |
| Accuracy and site checks | `list_reports`, then `get_ai_visibility_report` on the latest report for the client inside the period | errors with quotes, recognition, concerns, site access checks |
| Key messages (if tracked) | `get_message_tracking` with matching dates | pull-through per message; an empty list means none are tracked |

Optional, when relevant: `list_projects` (project-level scope), `list_prompt_tags` (themes),
`get_site_audit_summary` for a site audit run inside the period. Do not quote an older audit
as current; mention its date in the preparer notes instead.

When `thin: true`, when `daysMeasured` is low, or when a slice has fewer than 20 answers, say
in the client document that the sample is small (for example "across six days of tracking"),
and give the counts so the reader can judge.

## The client document

Write for an executive who has five minutes, then a short detail section for the marketing
team. Use the agency's name, logo (on the cover), and colors. Use the agency's fonts if on
file; otherwise a plain sans-serif.

1. **Cover.** Agency logo, "AI visibility report: Client Name", the month or period label, the
   dates, and "Prepared by Agency Name".
2. **The short version.** Three or four sentences: how often assistants named the client, out
   of how many answers, over which dates; where that places it among the tracked competitors;
   the one or two findings that explain it; and whether it changed versus the comparison
   window (or that this period is the baseline).
3. **What changed.** The comparison decided above, with both windows' counts and dates. If
   the measurement changed, say so in one or two plain sentences and nothing more.
4. **Why: the evidence.** Each point says what was measured and how, then the finding, with
   counts and denominators:
   - questions where the client was named and where it was absent, and who was named instead;
   - differences between assistants;
   - how assistants described or cautioned against the client, in their words;
   - **Earned media** (when `services` includes `pr`): which third-party sources assistants
     cited, which of them mention competitors, and whether any mention the client;
   - **The client's website** (when `services` includes `seo`): how often the client's own
     pages were cited, sites assistants searched directly, site access and structured data
     checks, and factual errors with the source page that has it right.
5. **What we did this period.** From the agency's input, in its own words. With no input,
   write a marked fill-in, for example: "[TO FILL IN BEFORE SENDING: pitches, placements,
   site changes, and published pages this period.]"
6. **Next three actions.** Each has an owner (the agency or the client), what it is, and the
   finding it answers. State actions as what the data points to; never promise a result.
7. **What we need from you.** Specific requests: documents, facts to confirm, decisions,
   approvals.
8. **Detail.** One line on how it was measured (questions, assistants, days, answers), then
   tables: brands named, results by question, results by assistant.
9. **Sign-off** with `clientReports.signOff`.

Show PR material only when `services` includes `pr` and SEO material only when it includes
`seo`.

### Keep out of the client document

Tool names, the word Spyglasses or its branding, internal identifiers, notes about partial or
missing data collection, caveats about how a metric is computed, open questions for the
agency, and anything the agency has not approved to say. Those go in the preparer notes. Do
not name private individuals who turn up in sources.

### Writing rules

- American English. Plain, conversational, specific. No em dashes. Lists use the Oxford comma.
- Say what was measured and how before the finding: "Across 88 answers to the buying questions
  we track, assistants named Green Voyage in 20."
- Every number has its unit, denominator, and dates. A number and anything it points to use
  the same window.
- No coined labels or invented metric names. Say "named in 20 of 88 answers", not a score.
- Never fabricate an activity, quote, source, or number. Quote assistants only from tool output.
- Do not describe the report as a way to change what assistants say. Describe what was
  measured and what the agency and client will do next.

## The preparer notes

A separate Markdown file with:

- the period and comparison windows, as dates and as the exact tool arguments;
- the measurement check: points per day, question counts, assistants, sources, and the
  decision it led to;
- for every number in the client document, the tool, its arguments, and the field it came
  from;
- thin samples and anything that did not reconcile between tools;
- what the skill asked the agency for and what it received;
- open questions for the agency to settle before sending.

## Output files

Name the files with the client and period, for example
`green-voyage-canoes-2026-12-client-report.md` and
`green-voyage-canoes-2026-12-preparer-notes.md`. Write the client document as Markdown and,
when the profile's `formats.proposal` is `word` or the user asks, as a Word file built with the
docx skill (logo on the cover, agency colors for headings and table headers). With
`google-doc` and a Google Docs connector available, create it there instead.

## Scheduling

The report can run on the agency's cadence with the assistant's own scheduler: a scheduled
task in Claude, or a scheduled task in Claude Code. Help the user set it up with:

- **When:** the day after each period ends (for monthly, the first business day of the month).
- **What to run:** "Use the client-report skill for Client Name with the agency profile, and
  save the draft and the preparer notes to the reports folder."
- **Where it writes:** a folder or project the agency reviews.

Each scheduled run produces a draft and stops. It leaves "What we did this period" as a fill-in
unless the agency's notes are in a file the run can read (name that file in the scheduled
instruction). The agency reviews, edits, and sends. The skill never sends a report to a
client, and a scheduled run never emails, shares, or posts it.

If the Spyglasses tools are missing, ask the user to connect the Spyglasses connector from
their assistant's connector settings.
