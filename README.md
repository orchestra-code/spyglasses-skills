# spyglasses-skills

The Spyglasses plugin adds a skill that helps Claude read and explain the data in your
[Spyglasses](https://www.spyglasses.io) account.

## What it does

The `spyglasses-reports` skill tells Claude which Spyglasses tools to call and what
their numbers mean: AI Visibility reports, AI Site Readiness audits, projects,
historical metrics, message tracking, citation data, placement scores, and pitch lists.

## Connect Spyglasses

The skill works with the Spyglasses connector, which is listed in the Claude directory.
Add the connector from the directory and sign in to your Spyglasses account in the
browser window that opens. In Claude Code, add it with:

```
claude mcp add --transport http spyglasses https://www.spyglasses.io/api/mcp
```

The few tools that change anything in your account say so in their descriptions.

## Install

Add Spyglasses from the plugin directory in Claude. In Claude Code:

```
/plugin marketplace add orchestra-code/spyglasses-skills
/plugin install spyglasses@spyglasses-skills
```

## Data

The plugin itself contains only instructions. It runs nothing on your computer and
sends nothing anywhere. The Spyglasses connector sends your requests to
`https://www.spyglasses.io/api/mcp`. See the
[privacy policy](https://www.spyglasses.io/en/legal/privacy-policy).

## License

MIT
