# Pantry image assets

The offline first playable uses separate 2D raster textures generated with ChatGPT ImageGen. Godot draws original high-detail anime art instead of flattening the whole interface into a screenshot. The title, feedback, tile count, dialogs and button labels remain editable Godot controls. That keeps text crisp and ready for later localization.

## Runtime resources

| Resource | Use in Godot | Import or geometry |
|---|---|---|
| [Maple sunrise](../game/art/title-maple-sunrise.jpg), [alpine lake](../game/art/title-alpine-lake.jpg), [orchard picnic](../game/art/title-orchard-picnic.jpg), [lantern hollow](../game/art/title-lantern-hollow.jpg), [first snow](../game/art/title-first-snow.jpg) | Five random wide wallpapers for startup and Home. Their decorative strips display the 40-face palette across the five scenes | 1421 × 800 RGB JPEG, 194,754–199,918 bytes each. Portrait gameplay uses a center crop |
| [Earlier pantry backdrop](../game/art/pantry-background.png) | Previous portrait Home background | 941 × 1672 RGB source |
| [Earlier board frame](../game/art/pantry-board-frame.png) | Previous carved frame design | 1024 × 1536 RGBA. Kept as an art resource after switching gameplay to a borderless white field |
| [Enamel button](../game/art/pantry-button.png) | Primary, secondary, hover and pressed actions throughout the offline app | 2173 × 724 RGBA. Atlas region `Rect2(4,173,2162,400)`. Uses a theme tint per state and a separate focus outline |
| [Dialog panel](../game/art/pantry-dialog.png) | Frame and interior for stage selection, pause, restart confirmation, stage clear and deadlock | 1122 × 1402 RGBA. Atlas region `Rect2(12,27,1096,1352)`. The panel stretches with the dialog contents |
| [Ceramic shards](../game/art/ceramic-shards.png) | Original fragments for the matched-tile collision | Four alpha sprites in a 384 × 384 atlas. Ivory glazed faces, amber edges and dark teal accents. Godot animates the individual fragments from both impact positions |
| [Firefly burst](../game/art/pantry-match-spark.png) | Earlier match-clear art | Transparent, centered sprite retained for future effects |
| [Woodland sprig](../game/art/pantry-woodland-doodle.png) | Previous Home accents | 1254 × 1254 RGBA source |
| [Grass clump](../game/art/pantry-grass.png), [clover doodle](../game/art/pantry-clover.png) | Two grass accents and a delicate clover with a yellow flower on white | Transparent PNGs. Each TextureRect uses alpha 0.2 and ignores input |
| [Enamel cup](../game/art/symbol-enamel-cup.png) | Symbol E from tier 1 | 1254 × 1254 RGBA |
| [Alpine flower](../game/art/symbol-alpine-flower.png) | Symbol F | 1536 × 1024 RGBA |
| [Honey jar](../game/art/symbol-honey-jar.png) | Symbol G | 1254 × 1254 RGBA |
| [Fern leaf](../game/art/symbol-fern-leaf.png) | Symbol H | 1254 × 1254 RGBA |
| [Peach](../game/art/symbol-peach.png), [carrot](../game/art/symbol-carrot.png) | Symbols I and J | Transparent shapes sized for the densest board |
| [Endless symbol atlas](../game/art/symbol-endless-atlas.png) | Symbols K–V in later stages | 1448 × 1086 RGBA. Godot creates 12 atlas regions in a 4 × 3 grid |
| [Early fruits](../game/art/pantry-fruit-early.png), [late fruits](../game/art/pantry-fruit-late.png) | Eighteen new faces. Cherries, orange, bananas and fig appear in Stage 1 | Two 384 × 384 RGBA atlases with 3 × 3 grids, 146,502 and 133,474 bytes |
| [In-board arrow](../game/art/pantry-hint-arrow.png) | Small gold directional hint animated by Godot | 160 × 101 RGBA, 8,495 bytes |
| [Stage tile](../game/art/stage-tile.png), [padlock](../game/art/stage-lock.png) | Square stage buttons and centered locked stage state | Shared tile source with a gold current tint and gray locked tint. Lock renders from a separate alpha image |
| [Hint](../game/art/tool-gold-hint.png), [Undo](../game/art/tool-gold-undo.png), [Shuffle](../game/art/tool-gold-shuffle.png) | Centered gold board-tool icons | Original generated gold-enamel glyphs on equal transparent canvases. Godot draws matching rounded gold plates, a neutral disabled state and smaller charge counts |
| [Runtime leaf atlas](../game/art/transition-maple-batch.png) | Batches all ten leaf sprites in one texture | 1024 × 768 RGBA in a 4 × 3 grid. Sources include the [autumn](../game/art/transition-maple-autumn.png) and [spring](../game/art/transition-maple-spring.png) atlases |
| [Sugar maple](../game/art/transition-maple-sugar.png), [trident maple](../game/art/transition-maple-trident.png) | Two additional light-green leaves in the stage-switch curtain | Separate 384 × 384 transparent PNGs generated in ChatGPT. Sugar maple is 139,144 bytes and trident maple is 111,149 bytes |
| [256 px mascot sprite sheet](../assets/art/marmota/marmota-idle-anime-256.tres) | Stage Clear mascot loop | Twelve frames at 10 fps |
| [Marmota launcher icon](../game/art/marmota-launcher.png) | Android launcher and system launch image | The original mascot is centered on a 192 × 192 transparent canvas. A 104 px art height keeps the silhouette inside Android's circular mask. [Android splash icon dimensions](https://developer.android.com/develop/ui/views/launch/splash-screen#splash_screen_dimensions) |

[Main.tscn](../game/Main.tscn) owns the layout, white playfield, grass placement, image-backed button theme and menus. [puzzle_board.gd](../game/puzzle_board.gd) owns the tile art, arrow and generated match effect. Existing artwork supplies [the anime marmota](../assets/art/marmota/marmota-mascot-anime-v2.png), the [upright tile base](../assets/art/tiles/tile-body-mahjong-tall-v2.png) and separate [acorn](../assets/art/tiles/symbol-acorn-anime-v1.png), [berry](../assets/art/tiles/symbol-berry-anime-v1.png), [mushroom](../assets/art/tiles/symbol-mushroom-anime-v1.png) and [pine cone](../assets/art/tiles/symbol-pine-cone-anime-v1.png) symbols. The app also loads the revised v3 tile base when present locally. Grid targets, focus highlights, text, modal dimming and layout containers use native Godot UI.

The new PNGs are stored under `game/art/` alongside the scene. Check the [art direction](ART_DIRECTION.md) before making variants. The screenshots and original gameplay research belong in [project progress](PROJECT_PROGRESS.md) and [gameplay research](GAMEPLAY_RESEARCH.md).

## Generation prompt set

The original artwork was generated with built-in ChatGPT ImageGen. Use these briefs for consistent variants.

- Title wallpapers — Paint wide 16:9 anime key art with the amber marmot, moss-teal neckerchief, ivory and teal mahjong pieces, and recognizable produce. Place key figures and tile activity in the central 34% for the portrait crop. Keep title text and buttons out of the source art. Use a maple glade at sunrise, alpine lake after rain, orchard picnic, lantern-lit burrow and alpine first snow.
- Fruit atlases — Paint centered silhouettes in a 3 × 3 grid on transparent alpha with warm upper-left light and no tile underneath. Early order is cherries, orange wedge, bananas, fig, kiwi, watermelon, pineapple, avocado, pomegranate. Late order is mango, raspberry, starfruit, blackberry, coconut, guava, plum, blueberry, persimmon.
- Hint arrow — Paint one short, right-facing gold-enamel arrow with a deep-green outline and an attached highlight on actual alpha. Make it legible near 22 × 14 px. Godot supplies orientation, drift and fade.

- Backdrop — Full-bleed 9:16 portrait alpine clearing at twilight with dark pines, sage moss and distant mountain mist. Keep the central 75 percent almost empty and dark spruce to support ivory tiles and cream type. Paint small acorn caps, ferns, pine sprigs and gold fireflies at the perimeter. Keep art upright and omit any text, character, board, tile or interface.
- Board — Straight front-facing walnut rectangle, 0° tilt, thin muted old-brass rim, engraved botanical curls on four corners and a quiet blackened forest-green recessed center. Fine anime-style highlights, thin regular border, no slots, tile symbols or lettering. Transparent exterior.
- Button — Single blank 5.4:1 front-facing amber enamel button, warm gold-and-walnut bevel, broad low-frequency center for dark labels and subtle botanical detail at the ends. Actual transparent exterior, no letters or glyphs.
- Dialog — Blank 4:5 front-facing green enamel panel, walnut bevel, understated brass and small corner ferns. Matte dark 86 percent interior for real controls and cream text. Transparent exterior and no labels or attached decoration.
- Effect — Centered square firefly spark ring, fine tapered rays and pale amber glints, a small center glow and transparent spaces. Even margin, no black plate or opaque disk.
- Ceramic impact — Generate one original transparent 2 × 2 atlas with four isolated glazed ceramic shards, one centered in each quadrant. Use ivory faces, honey-amber fracture edges and dark forest teal enamel accents. Keep wide transparent gutters. Use a long triangle, a pentagonal chunk, a corner wedge and a zigzag sliver. Omit shadows, glow, symbols and the board. Import with alpha and let Godot control placement and timing.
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
- Board tools — Generate a single transparent row of three gold-enamel glyphs. A light bulb, one left-curving Undo arrow, and two crossing Shuffle arrows with rightward tips. Use level optical weights, bold silhouettes, small highlights and dark bronze edges. Crop and center them on equal transparent square canvases for Godot's button icon alignment.
- Sugar maple — One isolated, face-on five-lobed maple leaf with a bowed stem. Paint a broad fresh yellow-green silhouette with pale butter-green highlights and delicate veins. Match the watercolor anime detail of the spring atlas. Center the sprite on transparent alpha with clear margins and a crisp outline at 45–85 px.
- Trident maple — One isolated light mint and pistachio maple leaf with a tall central lobe, rounder asymmetric side lobes, a bent stem and fine veins. Use the same painterly watercolor texture with a distinct silhouette and a transparent square frame.

## Check a replacement

Verify alpha, edges and readability at 100% on a phone-sized view. Preview Home, the densest board, Pause and a pair clear. Keep the sprite region and image transparent space independent of board hit zones. If a new texture shifts the apparent tile center, replay touch cases before release. Use the [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) for input and stage verification.
