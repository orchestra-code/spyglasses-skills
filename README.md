# spyglasses-skills

The Spyglasses plugin lets Claude read and explain the data in your
[Spyglasses](https://www.spyglasses.io) account. It includes the Spyglasses connector,
which is also listed in the Claude directory, and four skills.

## Install

Add Spyglasses from the plugin directory in Claude. In Claude Code:

```
/plugin marketplace add orchestra-code/spyglasses-skills
/plugin install spyglasses@spyglasses-skills
```

When you first use it, Claude asks you to sign in to your Spyglasses account in a
browser window. There's nothing to copy or paste.

## The skills

- `spyglasses-reports` tells Claude which Spyglasses tools to call and what their
  numbers mean.
- `agency-setup` writes an agency profile from a short interview: name, logo, colors,
  fonts, services, pricing, engagement terms and assumptions, document formats, and the
  client report schedule. The other agency skills read it, and the agency can change it
  at any time.
- `ai-visibility-pitch` turns a prospect's AI Visibility report into internal findings
  notes, a proposal, and a deck in the agency's branding.
- `client-report` drafts a recurring report for a client from its tracking data,
  compared with the period before, for the agency to review before sending.

## The connector's tools

- **Shared reports**, opened from their share link: AI Visibility reports (summary,
  recommendations, AI searches, cited sources) and AI Site Readiness audits (summary,
  page list, one page's detail).
- **Your account**: your organizations, reports, and properties.
- **A property's data**: projects, metrics and brand-consistency history, key-message
  tracking, weekly answer text, and citation data.
- **Scores**: publisher scores (AIPVS) and placement scores (PQS).
- **Pitch lists**: read lists, and add publishers to a list.

Tools that change anything in your account say so in their descriptions. The
[MCP documentation](https://www.spyglasses.io/en/docs/mcp) lists every tool.

## Data

The plugin is the connector and Markdown instructions; it contains no programs. The
connector sends your requests to the Spyglasses server at
`https://www.spyglasses.io/api/mcp` and returns the data your account can see. See the
[privacy policy](https://www.spyglasses.io/en/legal/privacy-policy).

The agency skills also work with files and public web pages:

- They read and write `agency-profile.md` and save the drafts they produce in the folder
  or project you're working in. Claude may save a large result there and write a short
  script to read it.
- `ai-visibility-pitch` reads the prospect's public web pages. If you have connected
  DataForSEO yourself, it also requests search data from your DataForSEO account.

## License

MIT
