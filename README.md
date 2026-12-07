# Lastmod plugins

Lastmod (lastmod.ai) is the proof layer for websites: it finds what a site should change to be found in search engines and AI assistants, looks for the change on the live page, and measures what changed afterwards.

This repository is the plugin marketplace for Lastmod. It holds one plugin, `lastmod`: the Lastmod MCP server
plus 5 skills. Details: [plugins/lastmod](plugins/lastmod/README.md).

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

In every client the connection is read-only unless you grant write access when you sign in.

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

Version 1.6.2.
