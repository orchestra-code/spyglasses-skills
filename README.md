# spyglasses-skills

The Spyglasses plugin connects Claude to your [Spyglasses](https://www.spyglasses.io)
account through the Spyglasses MCP connector.

## What it does

Once you sign in, Claude can read the data in your Spyglasses account: AI Visibility
reports, AI Site Readiness audits, projects, historical metrics, and citation data.
The few tools that change anything in your account say so in their descriptions.

## Install

Add Spyglasses from the plugin directory in Claude. In Claude Code:

```
/plugin marketplace add orchestra-code/spyglasses-skills
/plugin install spyglasses@spyglasses-skills
```

## Sign in

The connector talks to `https://www.spyglasses.io/api/mcp`. When you add it, a browser
window opens so you can sign in to your Spyglasses account once. There's nothing to
copy or paste.

## Data

The plugin sends your requests to the Spyglasses MCP server at the address above and
returns the data your account can see. It runs nothing on your computer and reads no
local files. See the [privacy policy](https://www.spyglasses.io/en/legal/privacy-policy).

## License

MIT
