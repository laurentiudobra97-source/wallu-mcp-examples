# Example 2 — Auto-Clip, Reframe & Publish Across 4 Platforms

```text
1. Import my latest landscape video into Wallu Pro Editor.
2. Run `auto_reframe` for 9:16 vertical (`1080x1920`).
3. Generate word-level captions with `add_captions` and add ducked ambient music (`add_music` + `duck_music`).
4. Verify a mid-video frame with `get_frame`.
5. Call `publish_video` targeting my connected YouTube, TikTok, Instagram, and Facebook accounts with -14 LUFS loudness normalization, and wait for my approval before calling `confirm_publish`.
```
