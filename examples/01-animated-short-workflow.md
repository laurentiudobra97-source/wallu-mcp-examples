# Example 1 — 1-Prompt Animated Vertical Short (Wallu.ai MCP)

Use this exact prompt after connecting **Wallu.ai MCP** (`https://wallu.ai/api/v1/mcp`) and opening an empty vertical (`1080x1920`) project in **Wallu Pro Editor**:

## Copy-Paste Prompt
```text
Create a 55-second 1080x1920 animated business-history Short in my open Wallu Pro Editor tab:
1. Write a punchy 4-act script (Hook, Turning Point, Proof, Takeaway + CTA) with zero fluff.
2. Generate voiceovers for all 4 acts using my cloned voice and place them tightly on the timeline (0.2s pauses).
3. Build 4 candlelit 2.5D parallax scenes with `make_scene` + `scene_camera` slow push-ins.
4. Rig the narrator character with `lip_sync` synced to the voiceover tracks.
5. Animate every individual candle/lantern flame separately with `add_keyframes` (natural flicker + soft glow halos locked to the 3D scene camera — never warp the background).
6. Add `Ambient Chill Electronic` music at volume 0.16, run `duck_music(strength="moderate")`, and add subtle tactile SFX (zero harsh whooshes).
7. Add crisp 2-line bottom captions timed to the voiceover with highlighted punch words.
8. Inspect one frame per scene with `get_frame` to verify zero overlap, then call `save_checkpoint` and `backup_now`.
```

## Tools Called Under the Hood
1. `list_editors` → binds to your active Chrome Pro Editor tab
2. `list_voices` → `add_voiceover`
3. `make_scene` → `scene_camera` → `lip_sync`
4. `add_keyframes` (batches thousands of individual flame/motion keyframes in one undo step)
5. `add_music` → `duck_music` → `add_sound_effect`
6. `add_text` (kinetic captions & top titles)
7. `get_frame` (visual QA) → `save_checkpoint` → `backup_now`
