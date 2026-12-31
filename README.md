# Lastmod plugins

Lastmod (lastmod.ai) is the proof layer for websites: it finds what a site should change to be found in search engines and AI assistants, looks for the change on the live page, and measures what changed afterwards.

This repository is the plugin marketplace for Lastmod. It holds one plugin, `lastmod`: the Lastmod MCP server
plus 6 skills. Details: [plugins/lastmod](plugins/lastmod/README.md).

## Install in Claude Code

```
/plugin marketplace add lastmodai/plugins
/plugin install lastmod@lastmod
```

Claude asks you to sign in to Lastmod the first time it calls a Lastmod tool.

## Install in Gemini CLI

```
gemini extensions install https://github.com/lastmodai/plugins
```

The extension (`gemini-extension.json` and `skills/` in the root of this repository) adds the same MCP server and
skills. Gemini CLI opens your browser to sign in to Lastmod the first time it connects.

## Kiro and Cursor

The folder [plugins/lastmod](plugins/lastmod) is also a plugin in the open Agent Plugins format
(`plugin.json`, `mcp.json`, `skills/`), which Kiro installs as a power. For Cursor, `.cursor-plugin/marketplace.json`
points to the same folder. Both clients ask you to sign in to Lastmod when they first connect.

## VS Code and GitHub Copilot

The Lastmod MCP server is a remote server; nothing runs on your machine. Add it to `.vscode/mcp.json` (or your user
MCP configuration):

```json
{
  "servers": {
    "lastmod": { "type": "http", "url": "https://api.lastmod.ai/mcp" }
  }
}
```

VS Code opens your browser to sign in to Lastmod (OAuth) when the server first starts. There is no API key or custom
header. The server is listed in the MCP Registry as `ai.lastmod/lastmod`.

In every client the connection is read-only unless you grant write access when you sign in.

## What you can ask

Start with `list_websites`: the other tools need the website id it returns. With the tools you can:

- list opportunities (what a site should change), with reasoning, evidence and confidence, and turn one into a task;
- follow tasks and mark one done, which starts the measurement of what changed afterwards;
- read results, KPIs and search performance over time, each result with a reliability band;
- see how often AI assistants mention a website, the questions measured and the competitors named;
- read Lastmod's crawl evidence for a page and the site audit findings, and request a recrawl.

Tools that change data appear only when you grant write access. The full list with every parameter is in the
[developer documentation](https://developers.lastmod.ai).

## Links

- Website: https://www.lastmod.ai
- Connect an AI assistant: https://www.lastmod.ai/en/connect-ai-assistant
- Developer documentation: https://developers.lastmod.ai
- Privacy: https://www.lastmod.ai/en/privacy
- Terms: https://www.lastmod.ai/en/terms
- Support: support@lastmod.ai (https://www.lastmod.ai/en/contact)

## About this repository

The files here are generated from the Lastmod source and published as a whole; changes made directly in this
repository are overwritten at the next release. Questions and problems are welcome as an issue. `SHA256SUMS` lists a
digest for every file.

Version 1.6.10.
