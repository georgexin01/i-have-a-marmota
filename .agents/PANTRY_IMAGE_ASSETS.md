# Pantry image assets

The offline first playable uses separate 2D raster textures generated with ChatGPT ImageGen. Godot draws original high-detail anime art instead of flattening the whole interface into a screenshot. The title, feedback, tile count, dialogs and button labels remain editable Godot controls. That keeps text crisp and ready for later localization.

## Runtime resources

| Resource | Use in Godot | Import or geometry |
|---|---|---|
| [Pantry backdrop](../game/art/pantry-background.png) | Full-bleed woodland scenery and fireflies on Home | 941 × 1672 RGB. Full-rect TextureRect with aspect cover |
| [Earlier board frame](../game/art/pantry-board-frame.png) | Previous carved frame design | 1024 × 1536 RGBA. Kept as an art resource after switching gameplay to a borderless white field |
| [Enamel button](../game/art/pantry-button.png) | Primary, secondary, hover and pressed actions throughout the offline app | 2173 × 724 RGBA. Atlas region `Rect2(4,173,2162,400)`. Uses a theme tint per state and a separate focus outline |
| [Dialog panel](../game/art/pantry-dialog.png) | Frame and interior for stage selection, pause, restart confirmation, stage clear and deadlock | 1122 × 1402 RGBA. Atlas region `Rect2(12,27,1096,1352)`. The panel stretches with the dialog contents |
| [Firefly burst](../game/art/pantry-match-spark.png) | Expanding, fading 2D effect at each matched tile | Transparent, centered sprite. Runtime animates it over 260 ms |
| [Woodland sprig](../game/art/pantry-woodland-doodle.png) | Two mirrored botanical accents around the Home actions | 1254 × 1254 RGBA. Each TextureRect ignores pointer input |
| [Grass clump](../game/art/pantry-grass.png), [clover doodle](../game/art/pantry-clover.png) | Two grass accents and a delicate clover with a yellow flower on white | Transparent PNGs. Each TextureRect uses alpha 0.2 and ignores input |
| [Enamel cup](../game/art/symbol-enamel-cup.png) | Symbol E from tier 1 | 1254 × 1254 RGBA |
| [Alpine flower](../game/art/symbol-alpine-flower.png) | Symbol F from tier 2 | 1536 × 1024 RGBA |
| [Honey jar](../game/art/symbol-honey-jar.png) | Symbol G from tier 3 | 1254 × 1254 RGBA |
| [Fern leaf](../game/art/symbol-fern-leaf.png) | Symbol H from tier 4 | 1254 × 1254 RGBA |
| [Peach](../game/art/symbol-peach.png), [carrot](../game/art/symbol-carrot.png) | Symbols I and J in tiers 5 and 6 | Transparent shapes sized for the densest board |
| [Endless symbol atlas](../game/art/symbol-endless-atlas.png) | Symbols K–V in later generated stages | 1448 × 1086 RGBA. Godot creates 12 atlas regions in a 4 × 3 grid |
| [Stage tile](../game/art/stage-tile.png), [padlock](../game/art/stage-lock.png) | Square stage buttons and centered locked stage state | Shared tile source with a gold current tint and gray locked tint. Lock renders from a separate alpha image |
| [Hint](../game/art/tool-hint.png), [Undo](../game/art/tool-undo.png), [Shuffle](../game/art/tool-shuffle.png) | Board tool icons on blue square plates | Three generated transparent PNGs. The plate uses the stage tile image with a blue tint |

[Main.tscn](../game/Main.tscn) owns the layout, white playfield, grass placement, image-backed button theme and menus. [puzzle_board.gd](../game/puzzle_board.gd) owns the tile art, arrow and generated match effect. Existing artwork supplies [the anime marmota](../assets/art/marmota/marmota-mascot-anime-v2.png), the [upright tile base](../assets/art/tiles/tile-body-mahjong-tall-v2.png) and separate [acorn](../assets/art/tiles/symbol-acorn-anime-v1.png), [berry](../assets/art/tiles/symbol-berry-anime-v1.png), [mushroom](../assets/art/tiles/symbol-mushroom-anime-v1.png) and [pine cone](../assets/art/tiles/symbol-pine-cone-anime-v1.png) symbols. The app also loads the revised v3 tile base when present locally. Grid targets, focus highlights, text, modal dimming and layout containers use native Godot UI.

The new PNGs are stored under `game/art/` alongside the scene. Check the [art direction](ART_DIRECTION.md) before making variants. The screenshots and original gameplay research belong in [project progress](PROJECT_PROGRESS.md) and [gameplay research](GAMEPLAY_RESEARCH.md).

## Generation prompt set

Each asset was generated separately using the built-in ChatGPT ImageGen tool. Use these briefs for consistent variants.

- Backdrop — Full-bleed 9:16 portrait alpine clearing at twilight with dark pines, sage moss and distant mountain mist. Keep the central 75 percent almost empty and dark spruce to support ivory tiles and cream type. Paint small acorn caps, ferns, pine sprigs and gold fireflies at the perimeter. Keep art upright and omit any text, character, board, tile or interface.
- Board — Straight front-facing walnut rectangle, 0° tilt, thin muted old-brass rim, engraved botanical curls on four corners and a quiet blackened forest-green recessed center. Fine anime-style highlights, thin regular border, no slots, tile symbols or lettering. Transparent exterior.
- Button — Single blank 5.4:1 front-facing amber enamel button, warm gold-and-walnut bevel, broad low-frequency center for dark labels and subtle botanical detail at the ends. Actual transparent exterior, no letters or glyphs.
- Dialog — Blank 4:5 front-facing green enamel panel, walnut bevel, understated brass and small corner ferns. Matte dark 86 percent interior for real controls and cream text. Transparent exterior and no labels or attached decoration.
- Effect — Centered square firefly spark ring, fine tapered rays and pale amber glints, a small center glow and transparent spaces. Even margin, no black plate or opaque disk.
- Doodle — Delicate curved evergreen branch with three needle sprays, two acorns and a small cream flower. Pine, jade and warm amber palette, upright hand-painted anime finish and transparent isolated silhouette.
- Grass — One transparent, compact woodland clump with six tapered blades and tiny round leafy sprigs. Painted sage and jade without soil, scenery or shadows.
- Enamel cup — Upright azure cup with a wide handle and ivory highlight. Slight top-down view of rim, painted enamel, bold blue silhouette at 35 px, centered on alpha.
- Alpine flower — One violet gentian with five broad petals, warm center and two short leaves. Painted anime detail and strong purple separation on alpha.
- Honey jar — Squat gold honey jar, ivory cloth cap and saffron ribbon. Upright, clear silhouette, transparent surroundings and no label.
- Fern — Single green frond with five bold leaf pairs and a curved stem. Sunlit lime-to-jade ink and transparent surroundings.
- Clover — Two delicate sage clovers and a small pale yellow flower with airy watercolor stems on true alpha.
- Peach and carrot — Bold original icons with an isolated coral peach silhouette and a diagonally tapered orange carrot. Simple shapes, one subject per PNG, readable at 20 px.
- Endless atlas — Twelve isolated anime icons in a 4 × 3 grid with generous alpha padding. Left to right and top to bottom, lemon, boot, fish, grapes, daisy, butterfly, lantern, bread, teapot, strawberry, eggplant and cheese. Bold outlines and clear silhouettes at about 24 px.
- Stage tile and lock — Blank square ivory enamel with a narrow copper edge, and a separate charcoal padlock with a clear keyhole. Front-on with transparent surrounds.
- Board tools — Separate yellow bulb, golden curved return arrow, and golden crossing arrows. Hand-painted enamel icons with bold silhouettes on transparent square canvases.

## Check a replacement

Verify alpha, edges and readability at 100% on a phone-sized view. Preview Home, the densest board, Pause and a pair clear. Keep the sprite region and image transparent space independent of board hit zones. If a new texture shifts the apparent tile center, replay touch cases before release. Use the [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) for input and stage verification.
