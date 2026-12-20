# Wallu.ai MCP Examples — AI Video Editing, Blender 3D, Social Publishing & Email Automation

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white&style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wallu.ai&connectorUrl=https%3A%2F%2Fwallu.ai%2Fapi%2Fv1%2Fmcp)

Official prompt blueprints, configuration snippets, and working workflows for connecting **Claude Desktop**, **Claude Code**, **Cursor**, **Windsurf**, and **Google Antigravity** to **[Wallu.ai](https://wallu.ai)** via **Model Context Protocol (MCP)**.

Unlike black-box AI video generators that output locked 5-second clips you cannot fix, **Wallu.ai MCP** writes directly to a **real, multi-track browser video timeline** (`1080x1920`, `1920x1080`, up to `4K @ 60fps`) — so AI builds 95% of your edit (scenes, lip-sync, 13,000+ keyframes, voiceover, auto-ducked ambient music, captions, SFX) and you can still adjust every single layer by hand.

> **Free browser video editor (no watermark):** [wallu.ai/solutions/ai-editor](https://wallu.ai/solutions/ai-editor)  
> **MCP Setup Guide (30 seconds):** [wallu.ai/docs/claude](https://wallu.ai/docs/claude)  
> **Plans (starts at $4.99/mo · 7-day free trial, cancel anytime):** [wallu.ai/pricing](https://wallu.ai/pricing)

---

## 30-Second Setup

### Claude Desktop / Claude.ai Connectors
1. Open **Claude → Settings → Connectors → Add Custom Connector**.
2. Paste the Wallu.ai remote MCP URL:
   ```
   https://wallu.ai/api/v1/mcp
   ```
3. Click **Connect** and sign in with your Wallu.ai account (OAuth 2.1 — zero API keys to copy).
4. Open [Wallu Pro Editor](https://wallu.ai/pro-editor) in Chrome and prompt Claude directly!

### Claude Code / Cursor / Windsurf (`mcpServers` JSON)
See [`configs/mcp-config.json`](./configs/mcp-config.json).

---

## Included Workflows & Examples

| # | Example | What It Does | File |
|---|---|---|---|
| 1 | **1-Prompt Animated Vertical Short** | 4 candlelit 3D parallax scenes, 16 individually animated flame rigs (`13,000+` keyframes), 185 auto lip-sync swaps, synced captions, auto-ducked ambient music | [`examples/01-animated-short-workflow.md`](./examples/01-animated-short-workflow.md) |
| 2 | **AI Video Clipper + Multi-Channel Auto-Publish** | Turn a long YouTube video into captioned vertical Shorts and publish to YouTube, TikTok, Instagram, and Facebook in one command | [`examples/02-auto-clip-and-publish.md`](./examples/02-auto-clip-and-publish.md) |
| 3 | **Blender 3D Bridge over MCP** | Let Claude generate, inspect (`blender_look`), light, and render 3D Blender scenes straight onto your Wallu video timeline | [`examples/03-blender-3d-to-timeline.md`](./examples/03-blender-3d-to-timeline.md) |
| 4 | **SEO Audit + 1-Click Fix Pipeline** | Audit Google Search Console impressions, AI visibility citations, and meta tags via `seo_overview`, `seo_issues`, and `seo_opportunities` | [`examples/04-seo-audit-mcp.md`](./examples/04-seo-audit-mcp.md) |
| 5 | **Wallu Reach Segmented Email Campaign** | Preview and send segmented email campaigns (`compose_email` → `send_test_email` → `send_email`) with open/click tracking | [`examples/05-reach-email-campaign.md`](./examples/05-reach-email-campaign.md) |

---

## Key MCP Tools Exposed by Wallu.ai

- **Pro Video Editor:** `make_scene`, `scene_camera`, `add_media_clip`, `add_keyframes` (up to 20,000 keyframes/call), `lip_sync`, `add_voiceover`, `add_music`, `duck_music`, `add_sound_effect`, `add_text`, `add_captions`, `get_frame`, `save_checkpoint`, `render_video`
- **Blender 3D Bridge:** `blender_connect`, `blender_run`, `blender_look`, `blender_render`
- **Social Publishing:** `list_social_accounts`, `publish_video`, `confirm_publish`, `create_social_post`, `publish_post`
- **SEO & AI Visibility:** `seo_overview`, `seo_issues`, `seo_search_data`, `seo_opportunities`, `seo_ai_visibility`, `seo_fix_page`
- **Email Marketing (Wallu Reach):** `email_setup`, `compose_email`, `send_test_email`, `send_email`, `email_status`, `get_campaign`

---

## License
MIT — built by [Wallu.ai](https://wallu.ai).
