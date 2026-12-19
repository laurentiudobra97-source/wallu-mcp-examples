# Recipe 1: Build a Vertical 9:16 Short From One Prompt

This recipe demonstrates how an MCP agent (Claude / Antigravity / Cursor) assembles a complete vertical Short inside **Wallu Pro Editor** without manual timeline clicks.

## Prerequisites

- Wallu MCP connected (`https://wallu.ai/api/v1/mcp`)
- Wallu Pro Editor open in a browser tab ([wallu.ai/pro-editor](https://wallu.ai/pro-editor))

## Prompt to Give Your Agent

```text
Open a new vertical 9:16 project in Wallu Pro Editor (1080x1920) called "AI Agent Demo Short".

1. Generate a punchy 35-second voiceover using my cloned voice (or Fish Audio "Energetic") on:
   "Most creators still spend 3 hours editing one Short. Watch what happens when you connect an AI agent directly to a browser video editor..."
2. Call get_word_timings on the voiceover so every scene cut and caption lands on exact spoken words.
3. Build 5 high-contrast visual beats (dark #0D0D0F canvas, #FF5A1F orange accents, clean motion keyframes and callout cards).
4. Add kinetic word-synced captions with safe horizontal margins so nothing clips off-screen.
5. Add subtle transition sound effects, background music ducked under the voiceover (duck_music), and inspect 3 rendered frames with get_frame to verify layout and legibility.
6. Stop before publishing so I can review the preview.
```

## MCP Tools Used Automatically

`list_editors` → `new_project` → `set_project_size` → `add_voiceover` → `get_word_timings` → `add_gradient_background` → `add_text` / `add_shape` / `add_keyframes` → `add_sound_effect` → `add_music` → `duck_music` → `get_frame` → `save_checkpoint`

Learn more: [wallu.ai/docs/claude](https://wallu.ai/docs/claude)
