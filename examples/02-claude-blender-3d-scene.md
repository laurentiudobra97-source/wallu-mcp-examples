# Recipe 2: Build a Lit 3D Scene in Blender and Drop It Into Wallu Pro Editor

Wallu's MCP server bridges your AI agent directly to your **local Blender installation** and your **Wallu Pro Editor timeline**, letting the agent script 3D geometry, inspect viewport previews, render shots, and composite them with 2D characters, voiceovers, and captions.

## Prerequisites

- Local Blender installed + Wallu Blender bridge enabled ([wallu.ai/docs/claude](https://wallu.ai/docs/claude))
- Wallu MCP connected (`https://wallu.ai/api/v1/mcp`)

## Prompt to Give Your Agent

```text
Connect to my local Blender instance using blender_connect and check blender_status.

1. Build a moody ancient stone throne room in Blender (warm torch key lights, volumetric dust, subtle camera dolly-in across 120 frames at 24fps).
2. Inspect the scene from the active camera using blender_look and adjust lighting/framing until the composition is dramatic and clear.
3. Render the shot with blender_render and import the resulting clip onto Track 1 of my open Wallu Pro Editor timeline.
4. Add atmospheric ember particles (add_alive_effect), narration (add_voiceover), and ducked orchestral music (add_music + duck_music).
5. Verify the composite with get_frame before saving a checkpoint.
```

## MCP Tools Used Automatically

`blender_connect` → `blender_status` → `blender_run` → `blender_look` → `blender_render` → `add_media_clip` → `add_alive_effect` → `add_voiceover` → `add_music` → `duck_music` → `get_frame` → `save_checkpoint`

Full guide: [wallu.ai/docs/claude](https://wallu.ai/docs/claude) · [wallu.ai/animated-videos](https://wallu.ai/animated-videos)
