# Motion Reel plugin

Let your AI agent post your reels. [Motion Reel](https://motionreel.app) schedules short vertical videos to Instagram
Reels, TikTok and YouTube Shorts, sends a DM to everyone who comments a keyword on Instagram, answers comments, and
shows how each reel did.

This plugin gives your agent two things:

- **The Motion Reel MCP server** at `https://motionreel.app/mcp` (Streamable HTTP).
- **The `motion-reel` skill:** how to use the server well, from the first `whoami` to the stats. It's the same text
  as [motionreel.app/SKILL.md](https://motionreel.app/SKILL.md).

Every post, reply and DM is previewed first, and goes out only when you say yes.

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
- Your Instagram, TikTok and YouTube accounts, connected in the Motion Reel dashboard with each platform's own login.
  Your agent can't connect them for you.

## What your agent can do

- Schedule a reel to Instagram, TikTok and YouTube Shorts at once, now or later, with each platform's own options.
- Check each post's status on every account, with the reason and the fix if a platform refused it.
- Read views, likes, shares and watch time for every post, and any reel's numbers.
- Set up Instagram comment-to-DM, and read, answer, hide or delete comments.
- Help you make the reels on your own computer with HyperFrames, Remotion or Blender
  ([the guide](https://motionreel.app/skill/make.md)).

## What it runs and sends

The plugin has no hooks, scripts or local servers. It's one skill (instructions for your agent) and one remote MCP
server, `https://motionreel.app/mcp`, which your app reaches after you sign in.

- **To Motion Reel:** what you ask your agent to post or change: videos (a link, or a file your agent uploads to the
  upload address Motion Reel gives it), captions, schedules, replies and DM text.
- **From Motion Reel:** your connected accounts, your posts and their status, stats and comments.
- **Onward:** Motion Reel publishes posts and sends replies and DMs through Instagram's, TikTok's and YouTube's official
  APIs, and nowhere else. The skill also links to pages on motionreel.app that your agent may read.

What Motion Reel keeps and for how long is in the [privacy policy](https://motionreel.app/privacy).

## More

- Every rule, limit and failure: [motionreel.app/guide.md](https://motionreel.app/guide.md)
- [Privacy](https://motionreel.app/privacy) · [Terms](https://motionreel.app/terms)
- Help: support@motionreel.app

The plugin's files are MIT-licensed. The Motion Reel service has its own [terms](https://motionreel.app/terms).
