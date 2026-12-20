# BambooHR pitch: findings notes

Internal working notes for Orchestra Agency. Tool names and data caveats belong here, not
in the proposal or deck. Prepared 2026-12-20.

## Assumptions (no intake answers; defaults used)

- Audience: a marketing lead and a communications lead at BambooHR, live meeting.
- No thesis supplied; the deck opens with what the report asked.
- Source of truth for BambooHR's facts: its own pages (contact, AI information, FAQ,
  pricing), opened 2026-12-20. Where they disagree, the fact is an open question.
- Benchmarks: Gusto and Rippling (named most often after BambooHR) and HiBob (an HR-first
  platform named less often).
- Optional paid steps, all **not run**: AI Site Readiness audit (none exists for
  bamboohr.com), AI Recommendation Report (none exists; 45 credits; the organization has
  360 credits free), and a new AI Visibility Report (one exists, finished 2026-12-20).
- Agency profile: `samples/orchestra-agency/agency-profile.md`. Services pr and seo, so
  both the earned media and own-site sections are included. Pricing mode is blank.

## Data used

| Source | What | Date |
| --- | --- | --- |
| `get_ai_visibility_report`, share link ending `bamboohr-com-7pds` | Version 2 report: mentions, accuracy, sources, site access, method | Finished 2026-12-20 13:34 UTC |
| `get_ai_visibility_citations` | 163 most-cited pages for the buying questions, 75 for the identity question | Same report |
| `get_ai_visibility_grounding` | 41 web searches the assistants ran (rank tracking off) | Same report |
| `get_ai_visibility_recommendations` | The report's 5 actions | Same report |
| `get_competitor_share_of_voice` (30 days) | Pooled counts; 23 answers, 1 measured day | Same report |
| `get_answer_drilldown` with `queryId` | Full answer text and citations for all 5 questions | 2026-12-20 |
| `get_citation_intelligence` | Citations by domain with owner type (316 citation records, 22 answers) | Same report |
| `get_organization_profile` | Orchestra Agency identity, colors, 360 credits, costs | 2026-12-20 |
| WebFetch | bamboohr.com contact, AI information, FAQ and pricing pages; Wikipedia; ventureharbour.com | 2026-12-20 |
| DataForSEO (5 calls) | Traffic estimates, backlink rank, Google and AI search volume, live US results for "BambooHR" | 2026-12-20 |

## The baseline, exactly as the report measured it

- **Five buying questions, one of each kind:** segment-specific (25 to 100 employees),
  budget-conscious (affordable, small and midsize, payroll), best in category (records,
  payroll, time and benefits in one place), use case (onboarding, paperwork and approval
  workflows), and solution comparison (how to compare platforms). Full text in the
  appendix below.
- **Five assistants:** ChatGPT (gpt-5.6-terra), Gemini (gemini-3-flash-preview), Google AI
  Overviews, Claude (claude-opus-5-5) and Perplexity (sonar).
- **Answers:** 25 planned, 23 returned. AI Overviews returned no answer to the use case and
  comparison questions (both runs ended with a search engine error), so the denominator is
  23. No location was set.
- **A separate identity question,** "What is BambooHR (bamboohr.com)?", went to ChatGPT,
  Gemini, Claude and Perplexity twice each, from memory and with web search: 8 answers.
  These measure accuracy, not presence.
- The original pitch process called this "five high-intent queries". That matches the
  number of buying questions, but the report also asked the identity question 8 times and
  sorted the five by kind. Describe it as five buying questions of five kinds.

## Headline numbers

All shares use answers as the denominator. One answer can name several brands. The proposal
and deck use the report column; the four-assistant column is for reference only.

| Brand | Named in (report, 5 assistants) | Named in (ChatGPT, Gemini, Claude, Perplexity) |
| --- | --- | --- |
| BambooHR | 19 of 23 | 16 of 20 |
| Gusto | 14 of 23 | 14 of 20 |
| Rippling | 14 of 23 | 14 of 20 |
| ADP | 9 of 23 | 9 of 20 |
| Paycor | 5 of 23 | 5 of 20 |
| Paylocity | 5 of 23 | 5 of 20 |
| Deel, HiBob, OnPay, Patriot Software, UKG | 4 of 23 each | 4 of 20 each |

Source: `mentions.byBrand` in the report; `get_competitor_share_of_voice` agrees (82.6%,
60.9%, 60.9%, 39.1%).

**By assistant (BambooHR):** Gemini 5 of 5, ChatGPT 4 of 5, Claude 4 of 5, Perplexity 3 of
5, AI Overviews 3 of 3 (as reported; see the data problems below).

**By question (BambooHR, report counts):** segment-specific 5 of 5, use case 4 of 4, best in
category 4 of 5, solution comparison 3 of 4, budget-conscious 3 of 5.

**Answers that left BambooHR out:**

- Budget-conscious, ChatGPT: lists Gusto, Patriot Software, OnPay, Rippling and ADP.
- Budget-conscious, Perplexity: "Patriot is the lowest-cost option in this shortlist;
  OnPay is a strong value...; and Gusto is worth considering".
- Best in category, Perplexity: "Shortlist: Rippling for configurable, integrated
  operations; Gusto for small-business simplicity; Paylocity for broader HR and workforce
  management; and ADP RUN for small businesses".
- Solution comparison, Claude: named no brand at all (a how-to answer with no citations).

**Where BambooHR is named, how it is placed:** Claude's segment answer: "the shortlist
almost always comes down to Rippling, BambooHR, or Gusto"; ChatGPT's segment answer:
"Start with BambooHR"; Perplexity's segment answer ranks Gusto first and BambooHR second.
In the budget-conscious answers that do name it, BambooHR is fifth of seven brands in
Gemini's answer and fifth of nine in Claude's (the report's order of brands named).

## Data problems found (report to Spyglasses; not for the client)

1. **AI Overviews brand detection.** The stored AI Overviews answers write brand names
   twice ("GustoGusto", "RipplingRippling"), and no competitor was detected in any of the
   3. Read directly: the segment answer names BambooHR, Gusto and Rippling; the budget
   answer's stored text names Gusto only; the best-in-category answer's stored text names
   Rippling and Gusto. The report still marks BambooHR as named in all 3, and in 2 of them
   the stored text does not contain "BambooHR" (it may come from a longer capture or a
   cited bamboohr.com page). By the stored text, AI Overviews names Gusto 3 times,
   Rippling 2 and BambooHR 1. That would make the five-assistant counts roughly BambooHR
   17, Gusto 17 and Rippling 16 of 23. The client documents still use the report's counts
   (19, 14 and 14 of 23) so every figure matches the report; this reading is for the
   Spyglasses team to check.
2. **Two comparison-question mentions not confirmed.** ChatGPT and Gemini are marked as
   naming BambooHR on the comparison question. Both answers were cut at 6,000 characters,
   and in the excerpt BambooHR appears only in Gemini's link labels and cited bamboohr.com
   URLs. They may name it later in the answer. 15 of the 19 mentions were confirmed in the
   answer text; 4 were not (these 2 plus the 2 AI Overviews answers above).
3. **Workday alias missing.** Claude and Gemini named "Workday" in the use case answer, and
   neither was counted for "Workday HCM". Workday HCM's 3 of 23 is a floor.
4. **"190 countries" marked wrong, but it is on BambooHR's own site.** The report's fact
   sheet uses the contact page ("over 150 countries") and marks Perplexity's "more than 190
   countries" as wrong. BambooHR's FAQ says "over 190 countries" and its AI information
   page says "Customers in more than 190 countries." This is a conflict on BambooHR's site,
   not an assistant error.
5. **One claim, two classifications.** "Lindon, Utah" is marked "wrong" in 3 answers and
   "outdated" in 2. Actions 1 and 3 also share the title "Correct what AI says about where
   you're based", though action 3 is about countries served.
6. **Content mentions undercount competitors.** In `get_citation_intelligence`, gusto.com
   has 27 citation records but only 4 register as mentioning Gusto, and ventureharbour.com's
   list is recorded as mentioning only BambooHR, though the page also names ADP, Gusto,
   Paycom, Paylocity, UKG and Workday (checked 2026-12-20). Brand-to-brand comparisons on
   that field would be wrong, so the source breakdown below compares benchmarks on domain
   counts and pages instead.
7. **Two bases for citations.** The report counts 293 citations for the buying questions
   (23 answers); citation intelligence counts 316 records from 22 answers (it includes
   search results the assistant saw but did not use). The notes use the report's 293
   unless they say otherwise.
8. zapier.com and hrcloud.com appear under "Competitors' sites" in the report's page list
   but are not tracked competitors.

## Who controls the sources

### Buying questions: 293 citations from 23 answers (report `sources`)

| Source type | Citations | Share |
| --- | --- | --- |
| Competitors' sites | 109 | 37.2% |
| Other companies' guides and lists | 104 | 35.5% |
| Editorial (press and media) | 33 | 11.3% |
| BambooHR's own site | 29 | 9.9% |
| Reference and directories | 17 | 5.8% |
| Community | 1 | 0.3% |

131 of the 249 cited pages (52.6%) mention BambooHR.

### Identity question: 82 citations from 8 answers

BambooHR's own site 36 (43.9%), other companies' pages 21, reference 11 (Wikipedia was
cited by ChatGPT, Gemini and Claude), press 8, social 3, competitors 2, BambooHR's press
release 1.

### BambooHR's sources by who controls them (citation intelligence, pages that mention BambooHR)

167 citation records on 88 domains mention BambooHR in the buying-question answers:
other companies' guides and lists 80 (48%, 58 domains), editorial 30 (18%, 17 domains),
BambooHR's own site 25 (15%), another vendor's site 17 (10%, 6 domains), review and
comparison directories 12 (7%, 4 domains), reference 2, community 1.

### Benchmarks (reliable measures only)

| Brand | Own-domain citation records (citation intelligence) | Own pages in the report's top-page list | Of those, pages about other vendors |
| --- | --- | --- | --- |
| Gusto | 27 | 9 pages, 17 answer-citations | 4 list or price other vendors, including "BambooHR Pricing 2026" |
| BambooHR | 26 | 18 pages, 25 answer-citations | 2 ("Top Employee Database and Records Software", "10 Best Employee Time Tracking Software"), plus a "BambooHR vs Rippling" page |
| ADP | 21 | 14 pages, 17 answer-citations | 1 ("The 7 Best HCM Platforms in 2026") |
| Rippling | 17 | 5 pages, 12 answer-citations | 3 Rippling blog lists ("The 11 best HR software options in the US for 2026", "10 Best HRIS Systems", "Honest Rippling HRIS Review") |
| HiBob | 5 | 2 pages, 3 answer-citations | 0 |

**Pages on competitor sites that mention BambooHR (top-page list):** 11 pages on 6 tracked
competitor domains: gusto.com 4 (including `/resources/guides/switch-payroll-providers/bamboohr-pricing`,
cited by AI Overviews in 2 answers, and "9 Most Affordable HR Software for Small
Businesses", cited by Claude and Gemini), rippling.com 3, hibob.com 1, paychex.com 1,
paycor.com 1, ukg.com 1 (a Nucleus Research report hosted by UKG).

Claude's best-in-category answer said: "Note that several of the 'best of' lists praising
Gusto are published by Gusto itself, but independent reviewers rank it highly too."

**Patterns in one line each:**

- **Gusto:** its own site is the most-cited domain, and it publishes "best of" and pricing
  guides, including one about BambooHR's pricing, that assistants cite.
- **Rippling:** its home and pricing pages plus its own blog lists, cited mainly by ChatGPT
  and Perplexity.
- **BambooHR:** its own product, pricing and help pages, plus the widest spread of
  third-party lists; but on the budget question its own pages were cited by only 1 of 5
  answers (AI Overviews, the pricing page).
- **HiBob (named less, 4 of 23):** few own-site citations (5) and no lists of its own in
  the top pages.

### Most-cited third-party pages naming BambooHR (buying questions)

ventureharbour.com "8 Best HR Software in 2027" (4 answers; Gemini, AI Overviews),
airmason.com, effy.ai, hrofficials.com, saasrat.com, saasworthy.com, sitepoint.com,
stackcoast.com, siit.io (2 answers each). Editorial: techradar.com (5 citation records),
technologyadvice.com (5), newsweek.com Readers' Choice, thenextweb.com, techtarget.com.

## Accuracy and facts

### Identity answers

All four assistants recognized BambooHR from memory. With web search, ChatGPT and Claude
were accurate; Gemini and Perplexity partly accurate. From memory, all four were partly
accurate.

| Claim | Where it appears | What BambooHR's own pages say | Status |
| --- | --- | --- | --- |
| Headquartered in Lindon, Utah | 5 of 8 identity answers: ChatGPT (memory), Gemini (memory and web), Claude (memory), Perplexity (memory). Wikipedia infobox and text: "is based in Lindon, Utah" | Contact and AI information pages: Draper, Utah (42 Future Way, Draper, UT 84020). Google's knowledge panel, LinkedIn and Facebook also say Draper | Outdated. Correct: Draper. Wikipedia does not mention Draper |
| Customers in more than 190 countries | Perplexity (web) | FAQ: "over 190 countries"; AI information page: "more than 190 countries"; contact page: "over 150 countries" | Open question: BambooHR's pages disagree |
| Core $10 and Pro $17 per employee per month | Google AI Overview for "BambooHR"; ChatGPT | Pricing page plan cards: $10 and $17; pricing FAQ on the same page: $10.25 and $17.50; Google sitelink: "starts at $10.25" | Open question: one page, two prices |
| 160+ integrations | Google AI Overview for "BambooHR" (citing Wikipedia and Capterra) | Home and AI information pages: "150+" / "More than 150 Marketplace integrations" | Open question: likely a third-party figure |
| 34,000+ customers | LinkedIn page snippet in Google's AI Overview | AI information page: "More than 30,000 organizations" | Open question |
| Founded 2008 | Wikipedia, assistants | About page: founded 2008 | Correct |
| Payroll costs extra | 4 answers to buying questions: ChatGPT (segment), Gemini (budget and best in category), Claude (budget) | Pricing page: Payroll, Benefits Administration and Time and Attendance are add-ons; payroll and benefits are for US employees only; 15% discount when both are combined with a plan | Accurate. A buyer concern to answer, not an error |
| Global teams may need another platform | Gemini (1) | Global Employment add-on "powered by Remote"; EOR "in more than 90 countries" (AI information page) | Open question on how BambooHR wants to describe global support |

### Messages

Of four claims from BambooHR's site, two were repeated by all five assistants ("a single
platform for HR, payroll, time, and benefits"; "people-focused tools alongside HR
automation and workforce insights") and two by none ("built-in Bamboo AI intelligence
layer"; "more than 150 pre-built integrations").

### Concerns raised

Payroll and add-on costs: 4 times (ChatGPT, Gemini, Claude), sourced to ten-stack.com,
capterra.com, productexplained.com, stackbytrade.com, hrofficials.com and topickz.com.
Limited support for global teams: once (Gemini), sourced to tabulera.com and
thenextweb.com.

## Branded search (DataForSEO, live, United States, desktop, 2026-12-20)

Results for "BambooHR": 1 bamboohr.com (sitelink: "pricing starts at $10.25"), 2 LinkedIn,
Google AI Overview, 3 Wikipedia (snippet highlight: "is based in Lindon, Utah"),
BambooHR's YouTube videos, 4 technologyadvice.com, 5 Google Play, 6 Facebook ("Draper"),
7 Forbes Advisor review, 8 Instagram, 9 softwarefinder.com, 10 YouTube. No ads in the
results. Knowledge panel: "Software company in Draper, Utah". The AI Overview cites
bamboohr.com, Capterra, Forbes, LinkedIn, Wikipedia, TechnologyAdvice, Software Finder and
YouTube, and gives "160+ tools" for integrations and $10/$17/$25 for plans.

## Search context (DataForSEO, national United States, estimates)

| Measure | BambooHR | Gusto | Rippling | HiBob |
| --- | --- | --- | --- | --- |
| Estimated monthly organic traffic | 99,521 | 510,416 | 228,622 | 18,694 |
| Ranking keywords | 31,355 | 54,194 | 36,839 | 10,812 |
| Backlink rank (0 to 100) | 81 | 77 | 79 | 80 |

| Search term | Google monthly volume | Trend | AI search volume, Nov 2026 (Dec 2025) |
| --- | --- | --- | --- |
| bamboohr | 90,500 | down 18% year on year | 415 (990) |
| bamboohr pricing | 720 | up 22% year on year | no current value |
| hr software for small business | 1,000 | down 62% year on year | 51 (86) |
| best hr software | 880 | down 28% year on year | 515 (658) |
| hris | 18,100 | up 22% year on year | 1,876 (4,847) |

The AI search volume figures are DataForSEO's modeled estimates; use them as direction
only. The report's own grounding searches (41, each used once) are machine-written and
are not used as targets.

## Technical notes

From the report's site access check (2026-12-20): robots.txt allows ChatGPT-User,
Googlebot, Claude-User and PerplexityBot; Organization and WebSite structured data are on
the home page with no missing fields; Product markup is on /pricing (the check expected
SoftwareApplication and accepted Product); the home page's text is in the raw HTML (869 of
869 rendered words). Domain rank 81, estimated traffic 118,175 (the report's own figures,
which differ from the DataForSEO traffic estimate above). No AI Site Readiness audit
exists, so page-level findings are not available. Nothing here needs a headline slide.

BambooHR already has an AI information page (`/ai-information`, "Official Information
About BambooHR"), cited once by Perplexity. It carries the 190-country figure.

## What the data suggests (for the plan)

- Reconcile BambooHR's own pages first: countries served, plan prices, integrations and
  customer count, across contact, FAQ, AI information and pricing pages.
- The Lindon address is on Wikipedia, which ranks third for "BambooHR" and was cited by
  three assistants in identity answers. Wikipedia changes go through a disclosed edit
  request on the article's talk page, with a cited source; the agency should not edit the
  article directly.
- Payroll and add-on cost is the concern assistants raise most. BambooHR's pricing page
  confirms the add-ons; a plain total-cost explanation on its own pages, and current
  pricing on the lists that raise the concern, are the levers.
- The budget-conscious question is the weakest (3 of 5). The lists cited there
  (gusto.com's "most affordable" guide, stackbytrade.com, hrofficials.com, topickz.com)
  are the outreach targets for that question.
- Competitors publish pages about BambooHR's pricing. BambooHR's own pricing explanation
  is the counterpart it controls.

## Open questions for the first phase

1. Countries served: 150 or 190 (and how to describe the Remote-powered global add-on)?
2. Plan prices: $10/$17/$25 or $10.25/$17.50/$25 for companies over 25 employees?
3. Integrations: 150+ or 160+? Customers: 30,000+ or 34,000+?
4. When did the headquarters move from Lindon to Draper, and does BambooHR want a dated
   statement of the move on its about or contact page?
5. Which competitors does BambooHR want tracked? The report's list (Gusto, Rippling, ADP,
   Paycor, Paylocity and others) is the brands the assistants named, not BambooHR's choice.

## Appendix: the questions asked

1. What is the best HR software for a company with 25 to 100 employees that wants to
   streamline HR administration? (segment-specific)
2. What are affordable HR software options for small and midsize businesses that need
   payroll and employee management? (budget-conscious)
3. What are the best HR software platforms for managing employee records, payroll, time
   tracking, and benefits in one place? (best in category)
4. What HR software helps automate employee onboarding, paperwork, and approval
   workflows? (use case)
5. How should I compare HR software platforms for payroll integration, time tracking,
   onboarding, and reporting? (solution comparison)

Identity question: What is BambooHR (bamboohr.com)?
