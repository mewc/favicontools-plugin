# favicontools plugin

The Favicon & App Icons plugin for Claude, ChatGPT and Codex. It connects your assistant to the free favicontools MCP server (`https://favicontools.com/api/mcp`) so it can check any website's favicon setup and generate and install a complete favicon and app-icon set.

## Install in Claude

- **claude.ai / Claude Desktop:** Customize → Plugins → Add → **Add marketplace** → **Add from a repository**, paste `https://github.com/mewc/favicontools-plugin`, then install **favicontools**.
- **Claude Code:** `claude plugin marketplace add mewc/favicontools-plugin`, then `claude plugin install favicontools@favicontools`.

The plugin lives in [`plugins/favicontools`](plugins/favicontools). Its README describes what it does and what data it sends.

## Just the connector

To use only the MCP server, add `https://favicontools.com/api/mcp` as a custom connector. No account or API key needed.
