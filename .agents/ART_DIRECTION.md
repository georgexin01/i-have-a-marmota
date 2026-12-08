# Marmota visual direction

## Main game style

The user selected the detailed [anime marmot](../reference/art/marmota-mascot-anime-v2.png) as the quality reference. Match its hand-drawn anime finish, controlled umber outlines, warm top-left light, layered fur accents and calm moss-teal neckerchief. Preserve the real marmot (土拨鼠) anatomy from the supplied photos, especially the close round ears, broad muzzle, upright body, held forepaws and sturdy hind feet. The earlier clay concept is a historical exploration.

Use the mascot's detail at feature sizes. Simplify surfaces that sit behind the board. The main tile faces should communicate through silhouette and value at a glance, with surface detail concentrated around the edge. Use the same lighting direction across the mascot, individual symbols and tile bevels.

| Role | Starting palette | Where it belongs |
|---|---|---|
| Glazed ivory `#F2DFC0` | Warm cream | Mahjong face, board labels and highlights |
| Deep umber `#38251E` | Soft dark brown | Contours and light-surface text |
| Marmot amber `#C88556` | Cinnamon brown | Mascot midtones and select props |
| Moss teal `#2E7770` | Muted cool accent | Neckerchief, thick tile side wall and interactive accents |
| Berry wine `#933D52` | Deep warm accent | Berry icon and restrained accent use |
| Quiet felt `#40524A` | Dark muted green | Board background behind cream tiles |

### Tiles, icons and backdrop

- Use the [refined tall mahjong tile](../assets/art/tiles/tile-body-mahjong-tall-v3.png) as the geometry and ceramic finish reference. Keep the face portrait, the edges straight, the teal wall deep, and the design readable from above. Add selection and elevation shadows in Godot so they remain adjustable.
- Keep mahjong tile art at 0° rotation and 0° skew. The [static preview](../assets/art/tiles/mahjong-tile-preview.tscn) shows depth through its deep ceramic wall and fixed shadow. Drag moves the tile position while the face stays upright.
- Give acorn, berry, mushroom and pine cone different silhouettes and values. Leave the tile face blank in the source and layer symbols separately. Check each composition at actual mobile sizes in normal, blocked and selected states. Use a shape or border change along with color feedback.
- Keep the background a quiet alpine pantry surface with detail at its edges. Reserve the board center and controls for legibility. Keep UI text in Godot for localization.
- Generate new artwork with the anime mascot as palette and rendering reference. Use the approved tile as geometry reference for later tile designs. Keep source art, previews and prompts in the [reference library](../reference/README.md).
- Compose title wallpapers natively in 9:16. Pull back to show the surroundings and keep the marmot, companion and tiles in the central two thirds. Leave space for the title and controls. Use distinct poses or interactions in each scene. Follow the [wallpaper briefs](PANTRY_IMAGE_ASSETS.md#generation-prompt-set).

### Suggested next prompts

**Backdrop.** Original portrait alpine pantry tabletop for a polished 2D anime puzzle. Matte forest felt across the central board area, softened walnut border and subtle hand-painted wear concentrated near corners. Warm light from upper left consistent with the approved marmot. Calm negative space in the center and at the bottom. No tiles, props crossing the play area, characters, lettering or UI.

**Mascot reaction.** Match the approved anime marmot's species silhouette, face, fur groups, outline, teal neckerchief and camera. Show a quiet smile and one small forepaw lift after a successful match. Keep the other paw and feet anchored. Full body with transparent padding. No text, confetti, sheep imagery or props.

## Short loops

Use the archived full-resolution anime PNG as the master for new art and the in-project derivative for game display. Use the **256 × 256** animation for the primary mascot reaction and **128 × 128** when it displays smaller. These are pixel dimensions for detailed anime art. Each transparent sheet has twelve frames, four columns by three rows, and a 1.2-second foot-anchored breathing loop at 10 fps. Load [128 SpriteFrames](../assets/art/marmota/marmota-idle-anime-128.tres) or [256 SpriteFrames](../assets/art/marmota/marmota-idle-anime-256.tres) into an `AnimatedSprite2D` and play `idle`. Use the PNG for runtime alpha and color fidelity and the GIF for a portable preview. [Godot image import](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/importing_images.html), [2D sprite animation](https://docs.godotengine.org/en/4.7/tutorials/2d/2d_sprite_animation.html)
