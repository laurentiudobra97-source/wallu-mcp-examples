# Wallu.ai MCP — AI Agent Video Editor, Blender 3D & Marketing Automation

[![Wallu.ai](https://img.shields.io/badge/Website-wallu.ai-FF5A1F?style=flat-square)](https://wallu.ai)
[![MCP Docs](https://img.shields.io/badge/Docs-Claude%20%2B%20MCP-111111?style=flat-square)](https://wallu.ai/docs/claude)
[![Free Browser Editor](https://img.shields.io/badge/Pro%20Editor-No%20Login%20Required-10B981?style=flat-square)](https://wallu.ai/solutions/ai-editor)

Official community examples, prompt recipes, and MCP setup configs for **[Wallu.ai](https://wallu.ai)** — letting **Claude**, **Antigravity**, **Cursor**, or any Model Context Protocol (MCP) agent directly control a browser-based multi-track video editor, local Blender 3D renders, multi-platform social publishing, SEO audits, and email campaigns from plain English.

---

## What You Can Automate via Wallu.ai MCP

- **Pro Video Editor Control (`100+` tools):** Create timelines, generate or import clips, rig & lip-sync 2D characters, add animated captions, keyframes, transitions, voiceovers, music ducking, SFX, and render 1080p MP4s in your browser.
- **Claude / Agent + Local Blender 3D Pipeline:** Connect your local Blender instance (`blender_connect`, `blender_run`, `blender_look`, `blender_render`) so your AI agent builds lit 3D scenes and drops rendered footage directly onto the Wallu timeline.
- **Multi-Platform Publishing:** Publish or schedule rendered videos straight to **YouTube**, **TikTok**, **Instagram**, **Facebook**, **LinkedIn**, and **Pinterest** (`publish_video`, `list_social_accounts`).
- **SEO & AI Search Audits:** Query Google Search Console opportunities, content gaps, technical crawl issues, and AI visibility citations (`seo_overview`, `seo_search_data`, `seo_opportunities`, `seo_ai_visibility`).
- **Email Campaigns (Wallu Reach):** Draft, preview, test-send, and schedule email campaigns (`email_setup`, `compose_email`, `send_test_email`).

---

## Quick Start (Connect in 60 Seconds)

1. Open the free browser editor at **[wallu.ai/solutions/ai-editor](https://wallu.ai/solutions/ai-editor)** (basic browser editing requires **no login and no watermark**; sign in with a free account to authorize MCP).
2. Add the Wallu MCP endpoint to your MCP client:

```json
{
  "mcpServers": {
    "wallu": {
      "url": "https://wallu.ai/api/v1/mcp"
    }
  }
}
```

3. Authenticate via OAuth when prompted, open a Wallu Pro Editor tab in your browser, and ask your agent to inspect the timeline (`list_editors` → `get_timeline`).

Full setup guide: **[wallu.ai/docs/claude](https://wallu.ai/docs/claude)**

---

## Included Recipes

| Recipe | What It Builds | File |
| :--- | :--- | :--- |
| **1. Vertical Short From 1 Prompt** | 40-second 9:16 Short with voiceover, kinetic captions, SFX, ducked music & 4-platform publish | [`examples/01-hormozi-short-from-prompt.md`](examples/01-hormozi-short-from-prompt.md) |
| **2. AI + Local Blender 3D Scene** | Lit 3D scene built via Python in Blender, inspected by the agent, rendered & layered into Wallu | [`examples/02-claude-blender-3d-scene.md`](examples/02-claude-blender-3d-scene.md) |
| **3. Long Video → Auto-Clip & Schedule** | Turning YouTube/podcast episodes into vertical Shorts with captions and cross-platform scheduling | [`examples/03-auto-clip-and-schedule.md`](examples/03-auto-clip-and-schedule.md) |

---

## Links

- **Homepage:** https://wallu.ai
- **Free Online Video Editor (No Login):** https://wallu.ai/solutions/ai-editor
- **AI Video Clipping Tool:** https://wallu.ai/solutions/video-clipper
- **AI Animated Videos & 3D:** https://wallu.ai/animated-videos
- **Claude + Blender + MCP Documentation:** https://wallu.ai/docs/claude
- **Discord Community:** https://discord.gg/vTz7Crk4Xm

*(Wallu.ai is an independent AI platform for video studio, omni-channel customer support, and email marketing; not affiliated with wallubot.com.)*

## License

MIT — see [`LICENSE`](LICENSE).
