# Meta Muse API examples (useapi.net): AI video, images and agent chat on muse.ai

English · [中文](#中文说明) · [日本語](#日本語の説明) · [Português](#sobre-este-repositório) · [Tiếng Việt](#về-repo-này) · [Bahasa Indonesia](#tentang-repo-ini) · [ไทย](#เกี่ยวกับ-repo-นี้)

Runnable examples for the [Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api): make images and videos of up to 30 seconds with sound using Muse (muse.ai), Meta's AI agent, through a REST API that runs on your [Muse subscription](https://www.meta.com/help/subscriptions/1021145227643680/): Free, Power $16 or Maximum $80 a month (as of December 2026). Combine up to 9 photos into one picture, restore and colorize old photos, animate a still with spoken dialogue, and replace a person in a video. Every file Muse makes is an asset id the next job takes as an input, so edits chain with no downloads or re-uploads.

[![Three photos turned into one picture with the Muse API: a woman with pink hair and tattoos rides a vintage motorcycle on the beach by the Golden Gate Bridge](https://media.useapi.net/articles/2026-10-12-muse-api-zh/muse-cover.jpg)](https://useapi.net/docs/articles/muse-images-videos?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)

Demo on YouTube: [Meta Muse API Demo: Images, Talking Photos, Video with Sound, Chat & MCP (third-party, useapi.net)](https://www.youtube.com/watch?v=OMUGbfRIO5E)

**New in December 2026**

- December 27: images of up to about 4.6 megapixels. Write the exact size in the prompt, for example `Make this image exactly 2560x1792 pixels`: [image sizes](https://useapi.net/docs/api-muse-v1/post-muse-jobs-image?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api#prompt-aspect-ratio-and-size).
- December 24: videos of up to 30 seconds from one request. Say the length in the prompt: [how to ask for a longer video](https://useapi.net/docs/api-muse-v1/post-muse-jobs-video?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api#ask-for-a-longer-video), [three sample videos with their prompts](https://useapi.net/blog/261224m?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

[<img src="https://media.useapi.net/blog/2026-12-24-muse-30-second-videos/muse-video-2-cat-press-conference-30s-720p-poster.jpg" width="300" alt="A frame of a 30-second film made with one request to the Muse API: an orange cat in a navy suit at a press conference, a golden Christmas star on his head">](https://useapi.net/blog/261224m?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)

## Video length and weekly usage

One request makes a video of up to 30 seconds. Say the length in the prompt, for example `Make one 30-second video`. Without a length, Muse picks one.

How many videos you get depends on your Muse plan. The [daily stats](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) show what one video really uses, updated every day:

| Muse plan | Price a month | One video uses, on average | 10-second videos a week, about |
|---|---|---|---|
| Free | $0 | 5.1% of the week | 12 |
| Power | $16 | 0.9% of the week | 47 to 70 |
| Maximum | $80 | 0.15% of the week | 400 to 450 |

- The percentages are from the daily stats of December 24, 2026. The same page shows yesterday's success rate and the average time per video.
- A longer video uses more. On the Free plan a 10-second video usually uses 5 to 10 percent of the week and a 30-second video 15 percent or more.
- On the Free plan the limit goes by seconds of video: about 120 seconds a week, so four videos of 30 seconds or twelve of 10 seconds.
- The videos a week are our estimate, Muse publishes no number. Its separate [video limit](https://useapi.net/docs/api-muse-v1/post-muse-jobs-video?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api#video-limit) for the last 7 days usually comes before the week is used up.
- An image uses up to 1 percent of the week on the Free plan.
- A 30-second video takes about 4 minutes to make. A job has up to 30 minutes to finish, so a slow one is not cut off.

## Examples

| Example | What it does | Tutorial | Tutorial date |
|---|---|---|---|
| [`images-videos/`](./images-videos) | Three photos become one picture of a rider on a vintage motorcycle in the surf, the picture becomes a video in which she shouts a line, and a woman from a fourth photo replaces her in that video. Also two images from text, and a hundred-year-old portrait restored, colorized and brought to life. Node.js and Python | [How to Generate AI Videos and Images with the Meta Muse API](https://useapi.net/docs/articles/muse-images-videos?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) | October 12, 2026 |
| [`narrated-short/`](./narrated-short) | Narrated 30-second Short from a topic: a chat writes the script as JSON, three 9:16 video jobs run at once with the same off-screen narrator speaking each line, and a last chat joins the clips with ffmpeg into one MP4. About 2 to 3 minutes per Short. Optional fixed voice through Muse text to speech. Node.js and Python | [Make a 30-second narrated Short](https://useapi.net/docs/articles/muse-images-videos?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api#make-a-30-second-narrated-short-script-three-scenes-one-join) | October 18, 2026 |
| [`demo/`](./demo) | **Live chat app**: one self-contained HTML page that chats with the Muse agent through the API, with answers streamed live, files and cards, approvals, several live chats at once, workspace files and the agent's permissions. Open the [live demo](https://useapi.net/demos/muse/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) or open `demo/index.html` locally. Vanilla JS, no build | [Chat Streaming Guide](https://useapi.net/docs/api-muse-v1/chat-streaming-guide?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) | October 12, 2026 |
| [`skills/muse-video/`](./skills/muse-video) | **Agent skill** for Claude Code, Codex and other coding agents: ask for an image or a clip and the agent makes it with Muse (text to image, photo compositing, old-photo restoration, talking photos, person swap in a video) and downloads the `.webp` or `.mp4`, never paying twice for a request. Install: `npx skills add useapi/muse-api --skill muse-video`. Bash, curl, jq | [SKILL.md](./skills/muse-video/SKILL.md) | October 12, 2026 |
| [`n8n/`](./n8n) | **n8n app**: upload an old photo, Muse restores and colorizes it, you pick or redo, then the person in it says your line in a video with sound. 1 or 2 takes, the real share of the week used on the result page, optional Google Drive save, and a Google Sheet batch mode. Core n8n nodes, no community nodes. Plus **narrated faceless Shorts** from a topic: a script page, one narrated 9:16 scene per part, joined and saved to Google Drive | [n8n template #20989](https://n8n.io/workflows/20989), [#21207](https://n8n.io/workflows/21207) | October 19, 2026 |
| [MCP server](#mcp-server) | **Hosted MCP server**: connect Claude Code, Cursor, VS Code or Windsurf to `https://api.useapi.net/v1/muse/mcp` and the assistant gets 37 tools for Muse images, videos, chat, files and permissions. Nothing to install or host | [MCP Server](https://useapi.net/docs/api-muse-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) | October 13, 2026 |

## Quick start

You need [Node.js](https://nodejs.org) v21 or newer **or** [Python](https://www.python.org) 3.x (no dependencies to install), a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), and a Muse account (free or paid) added with the [Muse setup](https://useapi.net/docs/start-here/setup-muse?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

```bash
git clone https://github.com/useapi/muse-api.git
cd muse-api/images-videos
node ./images-videos.mjs <API_TOKEN> <EMAIL>
# or, equivalently, with Python:
python3 ./images-videos.py <API_TOKEN> <EMAIL>
# just one image and one video (restore an old photo, then make it talk):
node ./images-videos.mjs <API_TOKEN> <EMAIL> --steps portrait-video
```

Each example's README lists its options. Every endpoint is documented in the [Muse API reference](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

## MCP server

[![Muse MCP connector](https://glama.ai/mcp/connectors/net.useapi/muse/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/muse)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Muse, so an AI assistant such as Claude Code, Cursor or VS Code Copilot can use Muse on your Muse subscription. It has 37 tools: generate images and videos, chat with the Muse agent, answer its permission requests, open a live view of its web browser, manage the account's Library and files, and reset the account. Each tool calls the Muse API, so the same rules, limits and allowance apply. Nothing needs to be installed or hosted.

- Endpoint: `https://api.useapi.net/v1/muse/mcp`
- Transport: Streamable HTTP
- Authorization: your useapi.net API token in the `Authorization: Bearer …` header, and at least one Muse account added with the [Muse setup](https://useapi.net/docs/start-here/setup-muse?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)

Claude Code:

```bash
claude mcp add --transport http useapi-muse https://api.useapi.net/v1/muse/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "useapi-muse": {
      "url": "https://api.useapi.net/v1/muse/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "useapi-muse": {
      "type": "http",
      "url": "https://api.useapi.net/v1/muse/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

Windsurf setup, a curl test, the full list of 37 tools and how long-running videos and chats are handled: [Muse MCP Server](https://useapi.net/docs/api-muse-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

## Use with Claude Code

This repo is also a Claude Code plugin marketplace. The plugin adds the hosted Muse MCP server and the `muse-video` agent skill, and reads your token from the `USEAPI_TOKEN` environment variable, so set it before you start Claude Code:

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token
```

Then, inside Claude Code:

```
/plugin marketplace add useapi/muse-api
/plugin install muse@useapi-muse
```

On Claude Code 2.1.275 or later, `/plugin install muse --marketplace useapi/muse-api` does both in one step. Run `/mcp` to check that `useapi-muse` is connected.

## Use with Gemini CLI

This repo is also a Gemini CLI extension with the same MCP server and the `muse-video` agent skill:

```bash
gemini extensions install https://github.com/useapi/muse-api
```

The install asks for your useapi.net API token and keeps it in the system keychain. Change it later with `gemini extensions config useapi-muse`, and check the connection with `gemini mcp list`. The `muse-video` skill's scripts read `USEAPI_TOKEN` from your shell, so export it as well if you use the skill.

## Use in Dify

The [`dify-plugin/`](./dify-plugin) folder is a [Dify](https://dify.ai) tool plugin, "Meta Muse by useapi.net", with 13 tools for [workflows, chatflows](https://docs.dify.ai/en/cloud/use-dify/build/workflow-chatflow) and [agents](https://docs.dify.ai/en/cloud/use-dify/build/new-agent/overview): Meta Muse videos of up to 30 seconds with sound, images, chats with the Muse agent (with permission answers), uploads and the muse.ai Library. Connect several Muse accounts and useapi.net spreads the jobs across them.

1. Install it from the [Dify Marketplace](https://marketplace.dify.ai/plugin/useapi/muse_useapi), or download the `.difypkg` from [Releases](https://github.com/useapi/muse-api/releases) and upload it under Plugins > Install plugin > Local package file.
2. In Tools, authorize "Meta Muse by useapi.net" with your useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), and optionally a default Muse account email.
3. Add "Generate video" or "Generate image" to a workflow: finished files come back to Dify.

Watch a real run: [Meta Muse video in a Dify workflow](https://youtube.com/shorts/iR3w1Un4oxE) (one Generate video node, a finished clip with sound after 45 seconds).

The labels are in English, Simplified Chinese, Japanese and Brazilian Portuguese. Setup, every tool with its endpoint, and workflow and agent examples: [Dify plugin README](./dify-plugin).

## Articles and videos

- [Is There a Meta Muse Video API? Official API, Free Tools and a Hosted API (2026)](https://useapi.net/docs/articles/meta-muse-video-api?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · Also in [中文](https://useapi.net/docs/articles/meta-muse-video-api-zh?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [日本語](https://useapi.net/docs/articles/meta-muse-video-api-ja?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Español](https://useapi.net/docs/articles/meta-muse-video-api-es?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Português](https://useapi.net/docs/articles/meta-muse-video-api-pt?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/meta-muse-video-api-id?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Tiếng Việt](https://useapi.net/docs/articles/meta-muse-video-api-vi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [ไทย](https://useapi.net/docs/articles/meta-muse-video-api-th?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)
- [How to Generate AI Videos and Images with the Meta Muse API](https://useapi.net/docs/articles/muse-images-videos?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · Also in [中文](https://useapi.net/docs/articles/muse-api-zh?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [日本語](https://useapi.net/docs/articles/muse-api-ja?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Español](https://useapi.net/docs/articles/muse-images-videos-es?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Português](https://useapi.net/docs/articles/muse-images-videos-pt?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/muse-images-videos-id?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [Tiếng Việt](https://useapi.net/docs/articles/muse-images-videos-vi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) · [ไทย](https://useapi.net/docs/articles/muse-images-videos-th?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)
- YouTube: [a 30-second film from one request: the cat's press conference](https://youtube.com/shorts/hhQ1kvZjJCY), [Meta Muse API demo](https://www.youtube.com/watch?v=OMUGbfRIO5E), [Meta Muse video in a Dify workflow](https://youtube.com/shorts/iR3w1Un4oxE), [a narrated 30-second Short made only with Muse API calls](https://www.youtube.com/shorts/1e8f7dHTkzs), [3 photos in, 1 talking video out](https://www.youtube.com/shorts/v_7mREyFSWk), [The Great Pyramid was once bright white](https://youtube.com/shorts/D-Nk0x9aJMo) and [Why honey never spoils](https://youtube.com/shorts/bYLsJIqerSM) (both made by the n8n Faceless Shorts workflow), [this old portrait just spoke](https://youtube.com/shorts/GLHoINX_ozE), [replace the person in a video](https://youtube.com/shorts/XDCY1XIsd5Y), [the Muse agent in your own app](https://youtube.com/shorts/jY6_hFW-Ikc) and [Claude Code makes a video with the MCP server](https://youtube.com/shorts/PH2JLpBD1fE)

## Common questions

<!-- Official API figures in these answers, re-read 2026-12-23: https://dev.meta.ai/docs/models and https://dev.meta.ai/docs/pricing-rate-limits (Muse Image $0.01 per image; muse-video-2.0 $0.08 per second of generated and of input video, 4 to 30 seconds, 720p; no API for the Muse agent). Plans: https://www.meta.com/help/subscriptions/1021145227643680/ (Free, Power $16, Maximum $80 a month, December 2026). Regions: Meta newsroom (Japan 2026-10-23, Singapore 2026-10-27, Australia 2026-11-17). Allowance and video limit on the free plan: the same figures as https://useapi.net/docs/api-muse-v1, read 2026-12-24. -->

- **Is there a Meta Muse video API?** Yes, through useapi.net: the useapi.net Muse API makes videos of up to 30 seconds with sound and spoken dialogue, images, photo edits, person swaps and live chat with the Muse agent, on your Muse subscription, over REST or MCP. Meta's official [Model API](https://dev.meta.ai/docs/models) sells the Muse Image model at $0.01 per image and the Muse Video model at $0.08 per second, so a 10-second video costs $0.80 and a 30-second video $2.40 (as of December 2026). It has no API for the Muse agent at muse.ai. Through useapi.net you use that agent on your own Muse plan, the free one included. [Is There a Meta Muse Video API?](https://useapi.net/docs/articles/meta-muse-video-api?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) compares the options.
- **How much does it cost?** Through useapi.net, an image or a video has no price of its own: it uses the weekly allowance of your Muse subscription, and the free plan works. [Video length and weekly usage](#video-length-and-weekly-usage) shows how many videos each plan gives, and the [daily stats](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) show what one video uses today. On Meta's official Model API a 10-second Muse video costs $0.80 and a 30-second video $2.40 (as of December 2026).
- **Is there a Muse API key?** Through useapi.net, one useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) is all the key you need, for the REST API and the [MCP server](https://useapi.net/docs/api-muse-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) alike. Add your muse.ai email and password once with [Setup Muse](https://useapi.net/docs/start-here/setup-muse?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), with no cookies to copy. Create the account in the US, Canada, [Japan](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/), [Singapore](https://about.fb.com/news/2026/10/muse-is-now-available-in-singapore-the-worlds-first-personal-ai-agent-built-for-everyone/) or [Australia](https://about.fb.com/news/2026/11/muse-is-now-available-in-australia/), where Muse is available (as of November 2026), then call the API from anywhere.
- **How do I set the aspect ratio, length or resolution?** Through useapi.net, in the prompt: the Muse API has no parameters for them, because Muse picks its own model. Start with the length, for example `Make one 30-second video, in exactly 16:9 aspect ratio`. A video can be up to 30 seconds long. Without a length, Muse picks one. Videos are about 720p, and lines written in quotes are spoken. An image has about 2.5 megapixels. For a larger one write the exact size, for example `Make this image exactly 2560x1792 pixels`, up to about 4.6 megapixels ([image sizes](https://useapi.net/docs/api-muse-v1/post-muse-jobs-image?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api#prompt-aspect-ratio-and-size)). [Four tips for a long video](https://useapi.net/docs/api-muse-v1/post-muse-jobs-video?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api#ask-for-a-longer-video).
- **Can I use my own photos and videos?** Through useapi.net, yes: upload them with the Muse API (up to 50 MB each) and pass the `assetId` as `image_1`..`image_9`; video jobs also take `video_1`..`video_3` and `audio_1`..`audio_3`. All inputs of one job must be on the same Muse account, and uploads use none of the weekly allowance.

## 中文说明

这是 [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) 的 Muse API 示例代码。通过 REST API 调用 Meta 的 AI 助手 Muse（muse.ai），生成图片和带声音、带对白、最长 30 秒的视频：多张照片合成一张图、老照片修复上色、让照片开口说话、视频换人。每个生成的文件都有一个 assetId，可以直接作为下一个任务的输入，无需下载再上传。

- 使用你的 Muse 订阅：免费版、Power 每月 16 美元或 Maximum 每月 80 美元（截至 2026 年 12 月），免费版即可。Muse 按周计算额度：免费版 10 秒视频约占每周额度的 5% 到 10%，30 秒视频占 15% 或更多，每张图片约 0% 到 1%。各方案每个视频的实际用量每天更新：[每日统计](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。
- 没有画幅、时长、分辨率参数，全部写在提示词里，例如 `in exactly 16:9 aspect ratio`。视频最长 30 秒（在提示词里写明时长，例如 `Make one 30-second video`）、约 720p，引号里的台词会被说出来。图片约 250 万像素；想要更大的图片，在提示词里写明具体尺寸，例如 `Make this image exactly 2560x1792 pixels`，最大约 460 万像素。
- 价格：useapi.net 每月 15 美元（含所有 API），不按图片或视频计费。
- 截至 2026 年 11 月，Muse 在美国、加拿大、[日本](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/)、[新加坡](https://about.fb.com/news/2026/10/muse-is-now-available-in-singapore-the-worlds-first-personal-ai-agent-built-for-everyone/)和[澳大利亚](https://about.fb.com/news/2026/11/muse-is-now-available-in-australia/)开放，账号需要在这五个国家之一注册；绑定后可以在任何地方调用 API。
- MCP 服务器：在 Claude Code、Cursor、VS Code 或 Windsurf 中连接托管的 MCP 服务器 `https://api.useapi.net/v1/muse/mcp`（Streamable HTTP，`Authorization: Bearer` 填 useapi.net API token），即可获得 37 个工具：生成图片和视频、与 Muse 对话、处理权限请求、管理文件。说明：[Muse MCP Server](https://useapi.net/docs/api-muse-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。
- useapi.net 是独立的第三方 API，与 Meta 无关联。

中文教程（多图合成、老照片修复、视频换人，含 curl 示例）：[如何通过 Muse API 用 Meta Muse 生成 AI 图片和带配音的视频](https://useapi.net/docs/articles/muse-api-zh?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。完整文档：[Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。

官方 API、muse2api 和托管 API 的对比：[Meta Muse 有官方视频 API 吗？](https://useapi.net/docs/articles/meta-muse-video-api-zh?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。

Muse 现在能用吗？查看[状态页面](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。昨天所有客户的成功率和任务耗时：[每日统计](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。

## 日本語の説明

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) の Muse API のサンプルコードです。Meta のパーソナル AI エージェント Muse（muse.ai）を REST API から呼び出し、画像と、音声・セリフ付きの最長30秒の動画を生成します。複数の写真の合成、古い写真の復元とカラー化、写真の人物を話させる動画、動画の人物の差し替えができます。生成したファイルにはすべて assetId が付き、ダウンロードし直さずに次のジョブの入力に使えます。

- 契約中の Muse のプランで動きます：Free、Power（月額16ドル）、Maximum（月額80ドル）（2026年12月時点）。無料プランでも使えます。Muse の利用枠は週単位で、無料プランでは10秒の動画1本で週間利用枠の約5〜10%、30秒の動画で15%以上、画像1枚で約0〜1%を消費します（2026年12月時点）。プランごとの動画1本あたりの実際の消費量は、毎日更新の[日次統計](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)で確認できます。
- アスペクト比・長さ・解像度のパラメーターはなく、プロンプトに書きます（例：`in exactly 16:9 aspect ratio`）。動画は最長30秒（長さはプロンプトに書きます。例：`Make one 30-second video`）・約720p で、引用符で囲んだセリフは登場人物が話します。日本語のセリフも話せます。画像は約 250 万画素です。より大きな画像は、プロンプトに正確なサイズを書きます（例：`Make this image exactly 2560x1792 pixels`）。最大で約 460 万画素です。
- 料金：useapi.net は月額15ドル（すべての API を含む）で、画像や動画ごとの課金はありません。
- 2026年11月時点で Muse は米国、カナダ、[日本](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/)、シンガポール、オーストラリアで提供されています。日本で作成したアカウントもそのまま追加でき、追加後はどこからでも API を呼び出せます。
- MCP サーバー：Claude Code、Cursor、VS Code、Windsurf からホスト型 MCP サーバー `https://api.useapi.net/v1/muse/mcp`（Streamable HTTP、`Authorization: Bearer` に useapi.net の API トークン）に接続すると、画像・動画の生成、Muse との対話、権限リクエストの処理、ファイル管理など37個のツールが使えます。説明：[Muse MCP Server](https://useapi.net/docs/api-muse-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。
- useapi.net は独立したサードパーティの API で、Meta とは提携していません。

日本語チュートリアル（写真の合成、古い写真の復元、動画の人物差し替え、日本語のセリフ、curl の例付き）：[Muse API で Meta Muse の AI 画像とセリフ付き動画を生成する方法](https://useapi.net/docs/articles/muse-api-ja?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。ドキュメント：[Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。

公式 API、無料ツール、ホスト型 API の比較：[Meta Muse に動画 API はある？](https://useapi.net/docs/articles/meta-muse-video-api-ja?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。

Muse は今動いていますか？[ステータスページ](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)をご覧ください。昨日の全顧客の成功率とジョブ時間：[日次統計](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)。

## Sobre este repositório

Exemplos da Muse API da [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), que controla por REST o Muse (muse.ai), o agente de IA da Meta, para gerar imagens e vídeos de até 30 segundos com som e diálogo: várias fotos em uma imagem, restauração e colorização de fotos antigas, fotos que falam e troca de pessoa em um vídeo.

- Roda na sua assinatura do Muse: gratuita, Power $16 ou Maximum $80 por mês (dezembro de 2026), e o plano gratuito funciona.
- Sem chave de API da Meta: você chama a API com o token da useapi.net. Proporção, duração (até 30 segundos) e resolução vão no prompt, por exemplo `Make one 30-second video, in exactly 16:9 aspect ratio`.
- A conta é adicionada com o e-mail e a senha da conta Muse, e a API mantém a sessão conectada. Em novembro de 2026, o Muse está disponível nos EUA, no Canadá, no Japão, em Singapura e na Austrália, então crie a conta em um desses lugares. Depois de adicionada, a API funciona de qualquer lugar.
- Custo: a useapi.net custa $15 por mês, com todas as APIs, sem cobrança por imagem ou vídeo. No plano gratuito do Muse, um vídeo de 10 segundos gasta de 5 a 10% da cota semanal, um de 30 segundos gasta 15% ou mais e uma imagem de 0 a 1% (dezembro de 2026). O gasto real por vídeo em cada plano está nas [estatísticas diárias](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).
- Os exemplos transformam três fotos em uma imagem e depois em um vídeo falado, trocam a pessoa do vídeo, restauram um retrato de cem anos que depois fala, e montam um Short narrado de 30 segundos a partir de um tema.
- A useapi.net é uma API de terceiros independente, sem afiliação com a Meta.

Artigo em português: [Como gerar vídeos e imagens com IA pela API do Meta Muse](https://useapi.net/docs/articles/muse-images-videos-pt?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Documentação completa: [Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

Comparação entre a API oficial, ferramentas grátis e uma API hospedada: [Existe API de vídeo do Meta Muse?](https://useapi.net/docs/articles/meta-muse-video-api-pt?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

O Muse está funcionando agora? Veja a [página de status](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Taxas de sucesso e tempos dos jobs de ontem, somando todos os clientes: [estatísticas diárias](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

## Về repo này

Ví dụ cho Muse API của [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), điều khiển Muse (muse.ai), agent AI của Meta, qua REST để tạo ảnh và video dài tối đa 30 giây có âm thanh và lời thoại: ghép nhiều ảnh thành một, phục hồi và tô màu ảnh cũ, cho ảnh biết nói và thay người trong video.

- Chạy trên gói Muse của bạn: Maximum $80, Power $16 mỗi tháng hoặc gói miễn phí (tháng 12/2026), và gói miễn phí cũng dùng được.
- Không cần API key của Meta: bạn gọi API bằng token của useapi.net. Tỷ lệ khung hình, độ dài (tối đa 30 giây) và độ phân giải được viết trong prompt, ví dụ `Make one 30-second video, in exactly 16:9 aspect ratio`.
- Tài khoản được thêm bằng email và mật khẩu của tài khoản Muse, và API giữ phiên đăng nhập. Tính đến tháng 11/2026, Muse có ở Mỹ, Canada, Nhật Bản, Singapore và Úc, nên hãy tạo tài khoản ở một trong các nước đó. Khi đã thêm, bạn gọi API được từ bất cứ đâu.
- Chi phí: useapi.net giá $15 mỗi tháng, gồm mọi API, không tính phí theo ảnh hay video. Trên gói Muse miễn phí, một video 10 giây dùng 5 đến 10% hạn mức hằng tuần, một video 30 giây dùng từ 15% trở lên và một ảnh 0 đến 1%. Một tài khoản miễn phí làm được khoảng 7 đến 14 video 10 giây mỗi tuần (ước tính của chúng tôi, tháng 12/2026). Mức dùng thực tế cho mỗi video ở từng gói: [thống kê hằng ngày](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).
- Các ví dụ biến ba bức ảnh thành một bức ảnh rồi thành video có lời thoại, thay người trong video, phục hồi một bức chân dung trăm năm tuổi rồi cho nó cất lời, và làm một Short 30 giây có thuyết minh từ một chủ đề.
- useapi.net là API độc lập của bên thứ ba, không liên kết với Meta.

Bài viết tiếng Việt: [Cách tạo video và ảnh AI bằng Meta Muse API](https://useapi.net/docs/articles/muse-images-videos-vi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Tài liệu đầy đủ: [Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

So sánh API chính thức, công cụ miễn phí và API host sẵn: [Meta Muse có API video không?](https://useapi.net/docs/articles/meta-muse-video-api-vi?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

Muse hiện có đang hoạt động không? Xem [trang trạng thái](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Tỷ lệ thành công và thời gian job của hôm qua trên toàn bộ khách hàng: [thống kê hằng ngày](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

## Tentang repo ini

Ini adalah contoh kode Muse API dari [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), API pihak ketiga yang menjalankan Muse (muse.ai), agen AI pribadi milik Meta, lewat REST API: gambar dan video hingga 30 detik dengan suara dan dialog, penggabungan beberapa foto menjadi satu gambar, restorasi dan pewarnaan foto lama, foto yang berbicara, dan penggantian orang di video.

- Berjalan di langganan Muse Anda: Free, Power $16 atau Maximum $80 per bulan (per Desember 2026), dan paket gratis pun bisa. Muse memakai kuota mingguan: di paket gratis, video 10 detik memakai sekitar 5 sampai 10 persen kuota mingguan, video 30 detik 15 persen atau lebih, dan satu gambar 0 sampai 1 persen. Pemakaian nyata per video di setiap paket ada di [statistik harian](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Tulis durasinya di prompt, misalnya `Make one 30-second video`.
- Tanpa API key Meta: satu API token useapi.net cukup untuk REST API dan [MCP server](https://useapi.net/docs/api-muse-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Di Model API resmi Meta, video Muse 10 detik berharga $0.80 dan video 30 detik $2.40, dan tidak ada API untuk agen Muse (per Desember 2026).
- Akun ditambahkan sekali dengan email dan password muse.ai lewat [Setup Muse](https://useapi.net/docs/start-here/setup-muse?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api), dan kami menjaganya tetap login, tanpa menyalin cookie. Buat akunnya di AS, Kanada, Jepang, Singapura atau Australia, tempat Muse tersedia (per November 2026), lalu panggil API dari mana saja.
- Harga: langganan useapi.net $15 per bulan untuk semua API, tanpa biaya per gambar atau per video. Setiap file buatan Muse punya assetId yang bisa langsung dipakai job berikutnya, tanpa unduh dan upload ulang.
- Contoh di repo: `images-videos/` menggabungkan tiga foto menjadi satu gambar, mengubahnya menjadi video bersuara dan mengganti pengendaranya, `narrated-short/` membuat Short 30 detik bernarasi dari satu topik, ditambah aplikasi chat `demo/`, aplikasi n8n dan agent skill untuk Claude Code dan Codex.

Artikel bahasa Indonesia: [Cara Membuat Video dan Gambar AI dengan Meta Muse API](https://useapi.net/docs/articles/muse-images-videos-id?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Dokumentasi lengkap: [Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

Perbandingan API resmi, tools gratis dan API yang di-hosting: [Apakah Ada API Video Meta Muse?](https://useapi.net/docs/articles/meta-muse-video-api-id?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

Apakah Muse sedang berfungsi sekarang? Lihat [halaman status](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Tingkat keberhasilan dan waktu job kemarin dari semua pelanggan: [statistik harian](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

## เกี่ยวกับ repo นี้

นี่คือตัวอย่างโค้ด Node.js และ Python สำหรับ Muse API ของ [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) ซึ่งเป็น API ของบุคคลที่สาม ไม่มีส่วนเกี่ยวข้องกับ Meta ใช้เรียก Muse (muse.ai) เอเจนต์ AI ของ Meta ผ่าน REST API เพื่อสร้างภาพ และวิดีโอยาวสูงสุด 30 วินาทีพร้อมเสียงและบทพูด ทั้งรวมหลายรูปเป็นภาพเดียว บูรณะและลงสีภาพเก่า ทำให้รูปถ่ายพูดได้ และเปลี่ยนคนในวิดีโอ

- ใช้แพ็กเกจ Muse ของคุณเอง: ฟรี, Power $16 หรือ Maximum $80 ต่อเดือน (ข้อมูล ณ ธันวาคม 2026) แพ็กเกจฟรีก็ใช้ได้
- ไม่ต้องตั้งค่าอะไรเพิ่มนอกจาก API token ของ useapi.net ไม่มีพารามิเตอร์อัตราส่วนภาพ ความยาว หรือความละเอียด ให้เขียนไว้ในพรอมต์ เช่น `Make one 30-second video, in exactly 16:9 aspect ratio` (ยาวสูงสุด 30 วินาที)
- เพิ่มบัญชี Muse ผ่าน[หน้าตั้งค่า Muse](https://useapi.net/docs/start-here/setup-muse?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) บัญชีต้องสมัครในประเทศที่มี Muse (สหรัฐฯ แคนาดา ญี่ปุ่น สิงคโปร์ หรือออสเตรเลีย ณ พฤศจิกายน 2026) เมื่อเพิ่มแล้วเรียก API จากที่ไหนก็ได้
- ราคา: Muse นับโควตาเป็นรายสัปดาห์ บนแพ็กเกจฟรีวิดีโอ 10 วินาทีใช้ราว 5 ถึง 10% ของโควตาสัปดาห์ วิดีโอ 30 วินาทีใช้ 15% ขึ้นไป และภาพหนึ่งภาพราว 0 ถึง 1% (ข้อมูล ณ ธันวาคม 2026) ดูปริมาณที่ใช้จริงต่อวิดีโอของแต่ละแพ็กเกจได้ที่[สถิติรายวัน](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) ค่าบริการ useapi.net คือ $15 ต่อเดือน รวมทุก API ไม่คิดเงินต่อภาพหรือต่อวิดีโอ
- ตัวอย่างใน repo: `images-videos/` รวมสามรูปเป็นภาพเดียว เปลี่ยนภาพเป็นวิดีโอพร้อมเสียง และเปลี่ยนคนในวิดีโอ `narrated-short/` สร้าง Short ยาว 30 วินาทีพร้อมเสียงบรรยายจากหัวข้อเดียว และยังมีแอปแชตสด agent skill แอป n8n และ MCP server แบบโฮสต์ (37 เครื่องมือ)

บทความภาษาไทย: [วิธีสร้างวิดีโอและภาพ AI ด้วย Meta Muse API](https://useapi.net/docs/articles/muse-images-videos-th?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) เอกสารฉบับเต็ม: [Muse API](https://useapi.net/docs/api-muse-v1?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)

เปรียบเทียบ API ทางการ เครื่องมือฟรี และ API แบบโฮสต์: [Meta Muse มี API วิดีโอไหม?](https://useapi.net/docs/articles/meta-muse-video-api-th?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)

Muse ใช้งานได้ตอนนี้ไหม ดู[หน้าสถานะ](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) อัตราสำเร็จและเวลาของงานเมื่อวานจากลูกค้าทั้งหมด: [สถิติรายวัน](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api)

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) is a third-party REST API for AI services, not affiliated with or endorsed by Meta. The Muse API runs on your Muse subscription, so each image or video uses that account's weekly Muse allowance, with no price per image or video. One [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=muse-api) covers every useapi.net API and 3 Muse accounts. The same subscription also runs Google's video models on your Google AI plan: see the [Google Flow](https://github.com/useapi/google-flow-api) (Veo 3.1 and Omni Flash) and [Google Vids](https://github.com/useapi/google-vids-api) (Omni Flash with talking avatars) examples.

Is Muse working right now? See the [status page](https://useapi.net/status?api=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api). Yesterday's success rates and job times across all customers are in the [daily stats](https://useapi.net/docs/account-management/get-stats-daily?type=muse&utm_source=github.com&utm_medium=referral&utm_campaign=muse-api).

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
