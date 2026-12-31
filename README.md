<p align="center"><img src=".github/cover.png" alt="PostOnce Gemini CLI extension: crosspost and autopost to 9 platforms from Gemini CLI" width="100%"></p>

# PostOnce for Gemini CLI

The official [PostOnce](https://postonce.to?utm_source=github&utm_campaign=gemini-extension) extension for Gemini CLI. Crosspost and autopost from Gemini: ask it to write a post and it publishes or schedules it on LinkedIn, Instagram, TikTok, YouTube, X, Threads, Bluesky, Facebook and Pinterest, with a native version for each account, all through each platform's official API. There's no scraping, no browser automation and no developer apps to set up.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=gemini-extension)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=gemini-extension) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=gemini-extension) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=gemini-extension) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=gemini-extension) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=gemini-extension) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=gemini-extension) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=gemini-extension) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=gemini-extension) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=gemini-extension) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=gemini-extension) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=gemini-extension)

```
You:    Turn these release notes into posts for LinkedIn, X and Threads and
        schedule them for tomorrow at 9am.
Gemini: Wrote a version for each account: a LinkedIn post that ends on a
        question, a 240-character X post and a Threads post. Scheduled for
        Tue 9:00 AM on 3 accounts.
```

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## Install

```bash
gemini extensions install https://github.com/postoncehq/postonce-gemini-extension
```

Start Gemini CLI and run `/mcp auth postonce`. Your browser opens PostOnce's sign-in; approve access and the PostOnce tools appear in `/mcp`. You don't need an API key.

You need a PostOnce account with your social accounts connected. You can [try it free for 7 days](https://postonce.to?utm_source=github&utm_campaign=gemini-extension) without entering a card.

## What you can do

| Ask Gemini to | How it works |
| --- | --- |
| Post the same idea everywhere, written for each platform | One `create_post` with a `content_override` per account |
| Schedule posts for later | `create_post` with `publish_at`; drafts with `create_draft` |
| Publish images, carousels and video | `create_upload_url`, upload, then pass the media URLs |
| Crosspost every future post automatically | `create_workflow`: for example, each new Instagram Reel also goes to TikTok and YouTube Shorts |
| Check what went out, per platform | `get_post` returns each destination's status and URL |
| Change or cancel a scheduled post | `update_post`, `cancel_post` |
| See views, likes, comments, shares and saves on TikTok, Instagram, YouTube and Facebook | `get_analytics`, `get_post_analytics` |
| Publish an Instagram or Facebook Story | `create_post` with `platform_options: {"publish_as_story": true}` |
| Publish a thread on X or Bluesky | `create_post`, with the remaining posts in `comments` |

Platforms: LinkedIn (profiles and company pages), X, Threads, Bluesky, Facebook Pages, Instagram (Business or Creator), TikTok, YouTube and Pinterest. Not supported: polls, reading or answering other people's comments, automatic DMs, and editing posts that are already live.

`GEMINI.md` gives Gemini the same posting rules as the [PostOnce skill](https://github.com/postoncehq/postonce-skills): pick accounts by ID, respect each platform's limits and media rules, and ask only when an account, time or setting is genuinely unclear.

## Data and privacy

Gemini connects to `https://postonce.to/mcp` with OAuth and only reaches the accounts you connected in PostOnce. Revoke access any time in PostOnce under Preferences > AI agents > Connected apps. See the [privacy policy](https://postonce.to/privacy-policy?utm_source=github&utm_campaign=gemini-extension).

## More

- [PostOnce Skills](https://github.com/postoncehq/postonce-skills) for Claude, ChatGPT, Cursor and Codex
- [MCP setup for every client](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=gemini-extension)
- Support: support@postonce.to

MIT licensed.
