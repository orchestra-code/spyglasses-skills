---
name: agency-setup
description: Set up the agency profile that the ai-visibility-pitch and client-report skills read, with a short interview. Covers the agency's name, logo, colors and fonts, the services it sells (PR, SEO or both), how pricing appears, engagement terms, document formats and templates, and the client report schedule. Use when someone first uses those skills, asks to set up or change their agency profile, branding, pricing, terms or report schedule, or when a pitch or report finds no profile.
---

# Agency profile setup

The pitch and client-report skills read one file, the **agency profile**, for everything
that belongs to the agency rather than to Spyglasses data: identity, services, how the
agency talks about its work, and how documents look. Customizing those skills means
editing this file, so plugin updates never overwrite an agency's choices.

## Where the profile lives

- **Claude Code:** `agency-profile.md` in the folder Claude is working in. Look there first,
  then one level up.
- **Claude projects (claude.ai, desktop):** a project file named `agency-profile.md`.
- Anywhere else: show the finished profile in full and ask the user to save it where their
  next conversation can read it.

If a profile already exists, read it, show a short summary, and ask only about what the
user wants to change.

## Before asking anything

Call `get_organization_profile` (with `organizationId` when the user belongs to more than
one organization; `list_my_organizations` lists them). It returns the name, website, logos
and, when on file, brand colors and fonts that client-facing work carries
(`clientFacingIdentity`). A client account shows its agency's identity there. Prefill those
values and ask the user to confirm them rather than retyping.

Brand colors and fonts are often missing (`fonts: null`, `colors: null`). Ask for them; never
guess a brand's fonts or colors.

## The interview

One round of up to four questions, a second only if needed. Skip anything prefilled and
confirmed. Ask in plain language:

1. **Identity:** confirm name, website, logo and colors; ask for fonts (heading and body)
   if missing.
2. **Services:** PR, SEO, or both. This decides which sections the pitch and client report
   include.
3. **Pricing in proposals:** include the agency's numbers, leave a blank pricing table to
   fill in, or leave pricing out entirely. If "include", ask for the lines and amounts.
4. **Engagement terms:** minimum term, how the first phase is described, anything every
   proposal must say (or must never say), the assumptions and exclusions a proposal lists,
   and any work the agency does not do (for example Wikipedia edit requests or paid
   placements). These are the agency's own words; the skills use them as given. If the
   agency has no standard assumptions, offer this starting set to accept, edit or drop:
   - The client names a contact who can approve facts and page changes within five
     business days.
   - The client's team or web vendor publishes page changes; the agency supplies the copy.
   - Fees for third-party listings or paid placements are not included.
   - Results depend on how the assistants and the sites they read change over time, which
     neither party controls.
5. **Formats and templates:** proposal (Google Doc, Word, Markdown), deck (PowerPoint, Google
   Slides, Claude artifact), and any template file or link to match.
6. **Client reports:** how often (weekly, monthly, quarterly), the comparison window (the
   same length as the reporting period, by default), who reads them (executive, marketing
   team, both), and a sign-off name.

## The file

Write Markdown with a YAML header. Use the user's own words for terms and language. Leave a
field empty rather than inventing a value.

```markdown
---
agency:
  name: Example Agency
  website: example.com
  logo: https://example.com/logo.png
  icon: https://example.com/icon.png
  colors:
    accent: "#000000"
    dark: "#000000"
    light: "#000000"
  fonts:
    heading: ""
    body: ""
services: [pr, seo]
pricing:
  mode: blank        # include | blank | omit
  lines: []          # with mode include: [{item: "...", amount: "..."}]
engagement:
  minimumTerm: ""
  firstPhase: ""
  alwaysSay: []
  neverSay: []
  assumptions: []    # listed under "Assumptions and exclusions" in every proposal
  outOfScope: []     # work the plan never proposes, e.g. "Wikipedia edit requests"
formats:
  proposal: google-doc   # google-doc | word | markdown
  deck: pptx             # pptx | google-slides | artifact
  proposalTemplate: ""
  deckTemplate: ""
clientReports:
  cadence: monthly       # weekly | monthly | quarterly
  comparison: previous-equal-window
  audience: [executive, marketing]
  signOff: ""
---

# Notes

Anything else the agency wants every pitch or report to follow.
```

## After writing

Say where the file is, list the values that are still empty and which skill sections they
affect, and tell the user they can change anything by editing the file or by asking again.
Name the parts proposals take straight from the profile (minimum term, first phase,
required and banned wording, assumptions, and work out of scope) so the user knows where to
change them.
