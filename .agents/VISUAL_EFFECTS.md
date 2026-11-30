# Visual effects for Marmota

Keep the board white, the tiles upright at rest and the symbols readable at 16 × 22. The [art direction](ART_DIRECTION.md) owns the look. [Project progress](PROJECT_PROGRESS.md) records engine and device evidence.

| Effect | Godot option and current choice |
|---|---|
| Ambient light and static colour gradients | A `GradientTexture2D` supplies soft colour transitions with one texture. The board uses a pale radial texture as the base of its sunlight layer. [GradientTexture2D](https://docs.godotengine.org/en/4.7/classes/class_gradienttexture2d.html) |
| Slowly changing colours and moving gradients | A `canvas_item` shader drifts the warmth between pale amber and sage and limits alpha to `0.21`. It runs behind the board and preserves the white field. [CanvasItem shader reference](https://docs.godotengine.org/en/4.7/tutorials/shaders/shader_reference/canvas_item_shader.html), [scene shader](../game/art/pantry_sunlight.gdshader) |
| Light and shadow | Shared radial contact-shadow texture under the tile body. `PointLight2D` and `LightOccluder2D` are available for an environment where actual cast shadows matter. Test that approach at maximum board density before adoption. [Godot 2D lights and shadows](https://docs.godotengine.org/en/4.7/tutorials/2d/2d_lights_and_shadows.html) |
| Illuminated border and slow glow | The grabbed tile pulses warm gold and the match candidate pulses mint. Hint applies its own timed emphasis. Local drawing keeps the glow readable on a white board. Full-screen HDR glow would affect a wider area, so evaluate it on a duplicate scene if a future screen calls for it. [Environment and post-processing](https://docs.godotengine.org/en/4.7/tutorials/3d/environment_and_post_processing.html), [board renderer](../game/puzzle_board.gd) |
| Tile impact | A tween settles the group and drives the picked tile into its partner. The canvas draws original fracture lines, then animates eight atlas fragments from each tile. [Godot Tween](https://docs.godotengine.org/en/4.7/classes/class_tween.html), [CanvasItem](https://docs.godotengine.org/en/4.7/classes/class_canvasitem.html), [impact renderer](../game/tile_impact.gd) |
| Hint | A small gold arrow eases in the swipe direction and fades once per 1.15-second loop until a committed move. [Arrow image](../game/art/pantry-hint-arrow.png), [board renderer](../game/puzzle_board.gd) |
| Maple curtain | 1,700 overlapping maple sprites and 100 lime accents have their own entrance and exit times and alpha. The scene swaps after the opaque hold. Startup, stage changes and return to Home share the approximately 2.8-second effect. [Transition renderer](../game/leaf_transition.gd), [generated art](PANTRY_IMAGE_ASSETS.md) |
| Shuffle | Allow approximately 3.4 seconds for the staggered tile paths. Each tile turns three full circles, launches quickly and eases into its upright destination. [Board renderer](../game/puzzle_board.gd) |

## Review on each visual milestone

1. Capture Home, Stage 1, a 16 × 22 board, a held drag, a pair collision, the shuffle landing, and the leaf cover and reveal. Use at least 432 × 769 and 360 × 800, then compare on a phone.
2. Inspect symbol edges and state contrast first. Check that translucent decoration and motion leave hit areas and readable text intact. Verify the swap occurs under full cover and that input resumes at the end of the animation.
3. Improve the weakest effect in one pass. Compare captures under identical board state, seed and viewport. Remove effects that obscure targets. Repeat the review after each milestone that changes art, motion or layout.
4. On the target handset, measure frame timing on the 16 × 22 board while shuffling and transitioning. Examine the visual result at 60 Hz and try interruptions such as pause, focus loss and quick restart. Check full coverage by rendering above two contrasting colors and comparing the covered frames pixel by pixel. Record the renderer, timing, board seed and evidence in [Project progress](PROJECT_PROGRESS.md).

The 480 × 1066 Android 15 emulator verified the [shuffle in flight](../reference/art/gameplay/marmota-android-shuffle.png) and [fully covered Stage 1 to Stage 2 transition](../reference/art/gameplay/marmota-android-maple.png) in the Mobile Vulkan renderer. Use the desktop measurements for development comparisons. Use a physical handset for release timing.
