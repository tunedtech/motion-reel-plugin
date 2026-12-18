---
name: motion-reel
description: Plan and make short videos locally, then preview and schedule them to Instagram Reels, TikTok, YouTube Shorts and Facebook Pages with Motion Reel. Use for breakout research with Inspiration where available, hooks and scripts, HyperFrames, Remotion or Blender, Instagram carousels, comment replies, comment-to-DM on Instagram and Facebook Pages, and reel analytics.
---

# Motion Reel

Motion Reel (https://motionreel.app) schedules short vertical videos to Instagram Reels, TikTok, YouTube Shorts and Facebook Pages, turns Instagram and Facebook Page comments into DMs and shows how each reel did. Your agent uses it through a hosted MCP server at https://motionreel.app/mcp, or the operations listed in the REST API. It doesn't make videos on its servers.

The user needs a Motion Reel account: plans from $29 a month, each starting with 7 days free (https://motionreel.app/pricing). They connect their accounts and Pages themselves in the dashboard, with each platform's own login. You can't connect accounts for them.

## Making videos

To plan or make a reel, follow https://motionreel.app/skill/make.md. Render locally with HyperFrames, Remotion or Blender, even without a connection. Before pitching, check for Inspiration and use find_videos and get_video where available. Preview posts, get separate approval for comment-to-DM and learn from analytics.

## Connect

Add the MCP server at https://motionreel.app/mcp (Streamable HTTP). Apps that sign in open the user's browser, and the user signs in and clicks Allow. The others take an API key the user makes in the dashboard under Agents & API.

### Claude Code

Run this in a terminal. Then type /mcp in Claude Code, pick motionreel and sign in: your browser opens, and you click Allow.

```
claude mcp add --transport http motionreel https://motionreel.app/mcp
```

### Claude app

In claude.ai or Claude Desktop, open Customize → Connectors, click + Add → Add custom connector and paste this URL. Then sign in and click Allow.

```
https://motionreel.app/mcp
```

### Codex

Run these in a terminal. The second opens your browser to sign in. The Codex app and IDE extension pick it up too.

```
codex mcp add motionreel --url https://motionreel.app/mcp
codex mcp login motionreel
```

### ChatGPT

At chatgpt.com/plugins, click + and choose Add custom MCP server. Name it Motion Reel, paste this URL and click Create as a plugin. Then sign in and click Allow.

```
https://motionreel.app/mcp
```

### Grok

Go to grok.com/connectors and click New Connector, then Custom. Paste this URL, then sign in and click Allow.

```
https://motionreel.app/mcp
```

### OpenClaw

Make an API key in the dashboard under Agents & API, then run this in a terminal with your key in place of YOUR_KEY.

```
openclaw mcp set motionreel '{"url":"https://motionreel.app/mcp","transport":"streamable-http","headers":{"Authorization":"Bearer YOUR_KEY"}}'
```

### Hermes Agent

Make an API key in the dashboard under Agents & API, then add this to ~/.hermes/config.yaml.

```
mcp_servers:
  motionreel:
    url: "https://motionreel.app/mcp"
    trust: untrusted
    headers:
      Authorization: "Bearer YOUR_KEY"
```

### Cursor and other clients

Make an API key in the dashboard under Agents & API, then add it to ~/.cursor/mcp.json. Other clients send it in an Authorization: Bearer header.

```
{
  "mcpServers": {
    "motionreel": {
      "url": "https://motionreel.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_KEY"
      }
    }
  }
}
```

Once it's connected, call `whoami` to check which accounts you can use.

## How to work with it

- Motion Reel schedules videos to Instagram, TikTok, YouTube Shorts and Facebook Pages, and photos to Instagram and TikTok.
- Start with whoami: it lists the accounts and their groups by id, the limits, and guide_url, a Markdown page with every rule and what each failure means. Never guess an account; if it's ambiguous, ask the user.
- Nothing goes out without the user's yes. Every tool that posts, schedules, messages or touches a comment only previews unless confirm is true: show the user the preview (accounts, local_time, caption, or the exact DM or reply and who gets it), get a clear yes, then do what the result's next says. cancel_post, delete_automation and delete_media act at once and can't be undone: ask the user first.
- To post: start_upload (url for a link to the file; size and type to send a file from a shell; neither for a page link the user opens on their phone), finish_upload unless it came back ready, then create_post with a new idempotency_key. Each post needs its own upload: files are deleted once posted.
- Send when with the user's own offset and pass their timezone (ask if you don't know it). If they want to check a reel first, or haven't said when, save a draft (draft: true) and give them finish_at.
- Some answers are the user's every time, never yours. YouTube: whether it's made for kids, and public, unlisted or private. TikTok: call tiktok_creator_info, then they choose a direct post or a TikTok draft (recommend the draft) and, for a direct post, who can see it and which interactions to allow; show its tiktok_declaration word for word.
- After posting, get_post gives each account's status and link, and a failed account's fix: tell the user what it says. get_analytics shows how the reels are doing.
- Comment-to-DM (Instagram and Facebook Pages) messages real people: whoami says whether an account is ready. When a result has problem, dm_hold, paused_because, stopped_because or ceiling_reached, tell the user what it says.

## Tools

### Inspiration

Search TikTok and Instagram for breakout videos in your niche. Check a creator's usual views and read the hook when a transcript is available. These two MCP tools use search credits in enabled workspaces.

- `find_videos`: Find videos that are working
- `get_video`: Read one video's numbers and words

### Post reels

Upload a video or hand over a link to one, schedule it to any of your accounts with each platform's own options, change or cancel it, and retry what failed.

- `start_upload`: Start an upload
- `finish_upload`: Finish an upload
- `create_post`: Schedule or draft a post
- `update_post`: Change a post
- `cancel_post`: Cancel a post
- `retry_post`: Retry a failed post
- `dismiss_post`: Dismiss a failed post
- `delete_media`: Delete an upload

### Check on posts

Every post with each account's status, the reason and the fix if one failed, and the link once it's live.

- `list_posts`: List posts
- `get_post`: Get a post

### Read the numbers

How your reels did over any period: totals, each day, each account's numbers and the top reels, with watch time and skip rate. Any reel's numbers, and a post's over time.

- `get_analytics`: Get stats for a period
- `get_reel`: Get any reel's stats
- `get_post_timeline`: Get a post's stats over time
- `refresh_stats`: Refresh a post's stats
- `refresh_all_stats`: Refresh recent posts' stats

### Comment-to-DM

Set up, change, pause and delete automations for Instagram and Facebook Pages, and see what each one sent.

- `list_automations`: List comment-to-DM automations
- `get_automation`: Get an automation
- `create_automation`: Create a comment-to-DM automation
- `update_automation`: Change an automation
- `delete_automation`: Delete an automation

### Answer comments

Read a reel's comments, reply in public, DM the person who wrote one, or hide or delete it.

- `list_comments`: List a post's comments
- `reply_to_comment`: Reply to a comment
- `dm_commenter`: DM a commenter
- `hide_comment`: Hide a comment
- `delete_comment`: Delete a comment

### Know the accounts

Which accounts are connected, the video limits and a TikTok account's posting settings before each post. Group accounts by client or brand, and move them between groups.

- `whoami`: Show connected accounts
- `create_group`: Make a group of accounts
- `update_group`: Rename a group or move accounts
- `delete_group`: Delete a group
- `tiktok_creator_info`: Get TikTok posting options

### Make the reels

Get Motion Reel's free Claude Code skill, which writes, voices and renders short vertical videos, ready to post here.

- `get_free_skill`: Get the free guide to making reels

### Stay up to date

What's changed in Motion Reel lately, newest first, so your agent can tell you about new features and fixes.

- `whats_new`: See what's new in Motion Reel

## REST API

Check which operations are available at https://motionreel.app/api/v1, with the key in an `Authorization: Bearer` header. `GET /api/v1` lists every endpoint. Keep the key in an environment variable such as `MOTIONREEL_API_KEY`, never in code or in the chat.

## More

- Every rule, limit and failure: https://motionreel.app/guide.md
- The whole site in Markdown: https://motionreel.app/llms.txt
- Setup for each app: https://motionreel.app/agents
- Help: support@motionreel.app
