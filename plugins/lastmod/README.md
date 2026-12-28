# Lastmod plugin

Lastmod (lastmod.ai) is the proof layer for websites: it finds what a site should change to be found in search engines and AI assistants, looks for the change on the live page, and measures what changed afterwards.

This plugin connects Claude to the Lastmod MCP server and adds 6 skills that tell Claude which
Lastmod tools to use for common questions. You need a Lastmod account; you sign in once with OAuth when Claude first
calls a Lastmod tool. The connection is read-only unless you grant write access when you sign in.

## Install

```
/plugin install lastmod --marketplace lastmodai/plugins
```

## Skills

- `lastmod-ai-visibility`: Explain how often AI engines mention and cite a website. Use when asked about AI visibility, which engines name the site, which topics are missing, or visits from AI assistants.
- `lastmod-did-it-work`: Report what was measured after a finished task. Use when asked whether a change worked, what happened after a fix, or which results are reliable.
- `lastmod-finish-task-and-measure`: Make a change in Lastmod only when the person asks for it, such as finishing a task so the measurement starts, creating a task, dismissing an opportunity, or changing the AI visibility questions and competitors. Use when asked to mark a task done or to change what Lastmod tracks.
- `lastmod-open-opportunities`: Put the open opportunities of a website in order. Use when asked what to work on next, what the biggest improvements are, or why Lastmod flagged a page.
- `lastmod-search-performance`: Describe the Search Console performance of a website over time. Use when asked about clicks, impressions, click-through rate or position, which queries or pages went up or down, or what moved after a change.
- `lastmod-weekly-review`: Summarise where a website stands in Lastmod over a period. Use when asked what changed, what is open, or how a site is doing this week or month.

## MCP server

`https://api.lastmod.ai/mcp` (streamable HTTP, OAuth). The same server is listed in the MCP Registry as
`ai.lastmod/lastmod`.

## Honesty rules

A result in Lastmod is a measurement next to other changes, with a reliability band. It is not proof that one change
caused it. An AI engine that could not be measured is not a zero.

## Links

- Connect an AI assistant: https://www.lastmod.ai/en/connect-ai-assistant
- Developer documentation: https://developers.lastmod.ai
- Privacy: https://www.lastmod.ai/en/privacy
- Terms: https://www.lastmod.ai/en/terms
- Support: https://www.lastmod.ai/en/contact
