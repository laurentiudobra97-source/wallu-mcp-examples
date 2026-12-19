# Recipe 3: Turn Long Videos Into Multi-Platform Shorts & Publish via MCP

Use Wallu Studio's **AI Video Clipper** ([wallu.ai/solutions/video-clipper](https://wallu.ai/solutions/video-clipper)) together with Wallu Pro Editor MCP to refine clips and distribute across YouTube Shorts, TikTok, Instagram Reels, and Facebook in one pass.

## Workflow

1. Paste any YouTube, Twitch, Kick, or uploaded video into **[wallu.ai/solutions/video-clipper](https://wallu.ai/solutions/video-clipper)** to detect self-contained high-retention moments with 1080×1920 vertical reframing, face tracking, and synced captions.
2. Open the best clip in **Wallu Pro Editor** and ask your MCP agent:

```text
Inspect my open Wallu timeline (get_timeline):
1. Trim dead air from the opening 0.5s so the hook hits immediately.
2. Add a bold orange highlight callout at the key payoff moment and run check_layout to confirm zero caption overlap.
3. List my connected social accounts (list_social_accounts) and prepare a multi-platform publish preview for my brand group with platform-tailored title and description. Wait for my approval before confirming publish.
```

## MCP Tools Used Automatically

`get_timeline` → `trim_clip` → `add_text` → `check_layout` → `get_frame` → `list_social_accounts` → `publish_video` → `confirm_publish`
