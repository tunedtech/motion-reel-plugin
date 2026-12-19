# Motion Reel plugin

[Motion Reel](https://motionreel.app) lets your agent preview and schedule short videos to Instagram Reels, TikTok,
YouTube Shorts and Facebook Pages, answer comments, run comment-to-DM and read how each reel did.

Try asking your agent:

> Schedule rent-tracker.mp4 to my Instagram for Friday at 6 pm with a caption about tracking rent. Show me the
> preview, and the DM for people who comment RENT.

This plugin gives your agent two things:

- **The Motion Reel MCP server** at `https://motionreel.app/mcp` (Streamable HTTP).
- **The `motion-reel` skill:** how to use the server well, from the first `whoami` to the stats.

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

Any MCP client that speaks Streamable HTTP works. The setup for each app is at
[motionreel.app/agents](https://motionreel.app/agents).

## What you need

- A Motion Reel account. Every plan starts with a free trial: [motionreel.app/pricing](https://motionreel.app/pricing).
- Connect the accounts or Pages you want to use in the Motion Reel dashboard with each platform’s own login.
  Your agent can't connect them for you.

## What your agent can do

- Schedule a reel for Instagram, TikTok, YouTube Shorts and Facebook Pages with each platform’s own options.
- Check each post's status on every account, with the reason and the fix if a platform refused it.
- Read views, likes, shares and watch time for every post, and for any reel on your Instagram accounts.
- Set up comment-to-DM on Instagram and Facebook Pages. Read and respond to comments.

What the server's tools can change: they publish and schedule posts, send DMs and comment replies, hide comments, and
delete posts, uploads, comment-to-DM automations, groups of accounts and comments. Each one that posts, sends or
replies shows you a preview and waits for your yes; your agent asks you before a delete, which acts at once.

## What it runs and sends

The plugin has no hooks, scripts or local servers. It's one skill (instructions for your agent) and one remote MCP
server, `https://motionreel.app/mcp`, which your app reaches after you sign in.

- **To Motion Reel:** videos (a link, or a file you name that your agent uploads to motionreel.app), captions,
  schedules, replies and DM text.
- **From Motion Reel:** your connected accounts, your posts and their status, stats and comments.
- **Onward:** Motion Reel uses each platform’s official API for posts and supported replies.

What Motion Reel keeps and for how long is in the [privacy policy](https://motionreel.app/privacy).

## More

- [Privacy](https://motionreel.app/privacy) · [Terms](https://motionreel.app/terms)
- Help: support@motionreel.app

The plugin's files are MIT-licensed. The Motion Reel service has its own [terms](https://motionreel.app/terms).
