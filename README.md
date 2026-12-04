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

Version 1.5.2.
