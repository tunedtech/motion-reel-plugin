# Motion Reel plugin

[Motion Reel](https://motionreel.app) helps your AI research an idea, make a reel on your computer, preview it
for Instagram Reels, TikTok, YouTube Shorts and Facebook Pages, and learn from the results.

Try asking your agent:

> Find a breakout video about budgeting and use its opening as inspiration for an original reel about my rent
> tracker. Preview the post for Instagram and show me the DM for people who comment RENT.

With Inspiration enabled for your agent, `find_videos` searches public TikTok and Instagram posts and `get_video`
checks a promising result. These lookups use the same search credits as the dashboard. If the tools are missing,
paste examples or use **Copy for your AI** in Inspiration.

This plugin gives your agent two things:

- **The Motion Reel MCP server** at `https://motionreel.app/mcp` (Streamable HTTP).
- **The `motion-reel` skill:** how to use the server well, from the first `whoami` to the stats. It's
  [motionreel.app/SKILL.md](https://motionreel.app/SKILL.md) without the setup steps for each app, since the plugin
  brings the server.

Your agent shows a preview before posting. Approve a comment-to-DM automation separately before it starts sending replies.

## Install

**Claude Code**

```
/plugin marketplace add tunedtech/motion-reel-plugin
/plugin install motionreel-app@motion-reel
```

Then type `/mcp`, pick `motionreel` and sign in: your browser opens, and you click Allow.

**Apps that load Agent Plugins**

This repository is an [Agent Plugin](https://agent-plugins.org): `plugin.json`, `mcp.json` and `skills/`. That covers
Grok Bot, Cursor, Codex, GitHub Copilot, VS Code, Hermes Agent, OpenClaw and the other
[compatible clients](https://agent-plugins.org/compatible-clients). Add it the way your app adds plugins, then sign in
to Motion Reel when it asks.

In Hermes: `hermes plugins install tunedtech/motion-reel-plugin`, then `hermes plugins enable motion-reel`. Hermes asks
you before each Motion Reel tool call, and never runs one where nobody can answer.

**Anything else**

Any MCP client that speaks Streamable HTTP works. The setup for each app, including the ones that use an API key
instead of signing in, is at [motionreel.app/agents](https://motionreel.app/agents).

## What you need

- A Motion Reel account. Every plan starts with a free trial: [motionreel.app/pricing](https://motionreel.app/pricing).
- Connect the accounts or Pages you want to use in the Motion Reel dashboard with each platform’s own login.
  Your agent can't connect them for you.

## What your agent can do

- Schedule a reel for Instagram, TikTok, YouTube Shorts and Facebook Pages with each platform’s own options.
- Check each post's status on every account, with the reason and the fix if a platform refused it.
- Read views, likes, shares and watch time for every post, and any reel's numbers.
- Set up comment-to-DM on Instagram and Facebook Pages. Read and respond to comments.
- Give you the free guide to making reels on your own computer with HyperFrames, Remotion or Blender
  ([the guide](https://motionreel.app/make-videos-with-claude)). Setting it up installs tools, so it's your step to start.

What the server's tools can change: they publish and schedule posts, send DMs and comment replies, hide comments, and
delete posts, uploads, comment-to-DM automations, groups of accounts and comments. Each one that posts, sends or
replies shows you a preview and waits for your yes; your agent asks you before a delete, which acts at once.

## What it runs and sends

The plugin has no hooks, scripts or local servers. It's one skill (instructions for your agent) and one remote MCP
server, `https://motionreel.app/mcp`, which your app reaches after you sign in.

- **To Motion Reel:** research queries, public post links, creator handles, videos (a link, or a file your agent uploads to the
  upload address Motion Reel gives it), captions, schedules, replies and DM text.
- **From Motion Reel:** your connected accounts, your posts and their status, stats, comments and public Inspiration results.
- **Onward:** Motion Reel uses each platform’s official API for posts and supported replies. Inspiration sends search
  terms, handles or public post links to a data provider. The skill also links to guides on motionreel.app.

What Motion Reel keeps and for how long is in the [privacy policy](https://motionreel.app/privacy).

## More

- Every rule, limit and failure: [motionreel.app/guide.md](https://motionreel.app/guide.md)
- [Privacy](https://motionreel.app/privacy) · [Terms](https://motionreel.app/terms)
- Help: support@motionreel.app

The plugin's files are MIT-licensed. The Motion Reel service has its own [terms](https://motionreel.app/terms).
