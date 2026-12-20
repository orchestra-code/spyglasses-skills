# spyglasses-skills

The Spyglasses plugin lets Claude read and explain the data in your
[Spyglasses](https://www.spyglasses.io) account. It includes the Spyglasses connector,
which is also listed in the Claude directory, and the `spyglasses-reports` skill.

## Install

Add Spyglasses from the plugin directory in Claude. In Claude Code:

```
/plugin marketplace add orchestra-code/spyglasses-skills
/plugin install spyglasses@spyglasses-skills
```

When you first use it, Claude asks you to sign in to your Spyglasses account in a
browser window. There's nothing to copy or paste.

## The skill

`spyglasses-reports` tells Claude which Spyglasses tools to call and what their
numbers mean.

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

The plugin runs nothing on your computer and reads no local files. The connector sends
your requests to the Spyglasses server at `https://www.spyglasses.io/api/mcp` and
returns the data your account can see. See the
[privacy policy](https://www.spyglasses.io/en/legal/privacy-policy).

## License

MIT
