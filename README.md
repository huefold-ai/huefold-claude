# HueFold for Claude Code

A plugin that lets Claude Code work in your [HueFold](https://huefold.com) workspace. It
adds the HueFold MCP server and a skill for content work: checking a page for thin or
duplicate content, and writing or illustrating it with HueFold's AI models.

## Install

1. In HueFold, open Settings → Developers → API keys and make a secret key. Give it only the
   scopes Claude needs, for example `content-checks:run`, `ai:read` and `ai:generate`, and a
   monthly credit cap.
2. Set the key as `HUEFOLD_API_KEY` in your environment, then start Claude Code.
3. In Claude Code:

```
/plugin marketplace add huefold-ai/huefold-claude
/plugin install huefold@huefold
```

You need Node.js: the plugin starts
[`@huefold/mcp-server`](https://www.npmjs.com/package/@huefold/mcp-server) with `npx`. On
Windows, if `npx` does not start, run Claude Code from a shell where `npx` is on the PATH.

## Use it

Ask in your own words, for example:

- "Check this page with HueFold before I publish it."
- "Write an introduction for this post with HueFold."
- "Make a header picture for this article with HueFold."

Content checks are free. Writing and pictures spend your workspace's credits, and the skill
tells Claude to show the cost and ask first.

## Claude Desktop

Download the [HueFold extension](https://github.com/huefold-ai/huefold-claude/releases/tag/desktop-v1.1.0)
(`huefold-1.1.0.mcpb`), open it with Claude Desktop, and paste an API key when it asks.

## Claude on the web and phone

Those use HueFold's connector, with a HueFold sign-in and no API key. It works in Claude
Desktop too. See [Connect HueFold](https://www.huefold.com/developers/connect).

## What it can reach

Claude can do only what your key's scopes allow. The server sends the tool calls Claude
makes to `huefold.com` with your key. Set `HUEFOLD_BASE_URL` only to use another HueFold
address.

[Developer docs](https://huefold.com/developers) · [Privacy policy](https://huefold.com/privacy) · MIT licence
