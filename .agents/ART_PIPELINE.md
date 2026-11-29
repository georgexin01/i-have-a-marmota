# Marmota art and texture pipeline

## Art system

Design an expressive 2D anime marmota (土拨鼠) from the supplied wildlife photos. Keep the small rounded ears, broad muzzle, sturdy hind paws, upright posture and brown grizzled fur recognizable. Use clear linework and restrained cel shading. Pair it with chunky mahjong-style plaques. A proposed first theme is a marmot's mountain pantry with an original tile set of acorn, berry, seed pod, mushroom, pebble and pine cone. Keep mascot, tile body, symbols, background and UI separate so the same layout can use another theme.

Follow the [visual direction](ART_DIRECTION.md) and [saved generation record](../reference/README.md) for the user-selected anime look, deeper mahjong tile, and short loops. Begin tile-face work with the four symbols in the original teaching board.

Build the board with plain rounded rectangular placeholders first, separate face and edge depth, and use a shadow or short lift animation to communicate stacking. Swap face textures or sprite frames through theme resources. Keep art independent of tile ID, blocker geometry and tap area. Keep UI labels in text nodes for localization.

## Generation prompts

Use the available ChatGPT image-generation tool on image production tasks. Claude or Gemini can help refine prompts or generate assets where the selected surface provides that feature. Check current availability, credits and project usage rights on the chosen surface. Prefer an approved original base sheet as input for later variations.

**Mascot exploration.** Use the anime marmot prompt in the [generation record](../reference/README.md). Keep the wildlife photo collage as the anatomy reference and the chosen concept as the style reference.

**Matched mascot variations.** “Use this approved mascot as the design reference. Produce one isolated 3/4 view for the win state. Keep the same muzzle, ear shape, body proportions, fur colors, rendering and camera distance. Bright eyes and a single lifted paw, no props or text, transparent background.”

**Tile body.** Use the saved tall mahjong tile as the shape reference. Preserve its portrait face, visible deep teal side wall, warm cream glaze and top-left light. Leave the face blank for a separate symbol layer.

**Tile face.** “One [symbol] icon for a small mahjong-style mobile tile. Centered top-down, bold silhouette, simple two to three value groups, cel shading, crisp outline, ample transparent padding, no plate, no letters. Clearly distinct from [nearest confusing tile]. Consistent angle and lighting with the attached approved pantry icons.”

**Board background.** “Original vertical alpine pantry tabletop, warm muted wood or woven felt, low detail behind the board, soft vignetting at the outside only, quiet middle and lower tray area. No tiles, no mascots, no labels, no UI.”

## Batch, import and review

1. Approve one mascot, one body and three visually distinct symbols before expanding. Compare them at target size. Keep a source record with asset ID, tool/surface, date, prompt revision, approved reference, rights and derived files. Preserve originals separately from trimmed runtime exports.
2. Inspect alpha, edge halos, off-center subjects, duplicate icon silhouettes, crop and licensed-source attribution. Export separate RGBA PNGs with consistent pivots, image bounds and padding. Start around 256 px square for individual source icons and measure the intended runtime sizes and compression before standardizing. Check the image tool's output as generated sheets may vary in alignment.
3. Import into Godot with the relevant [image import settings](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/importing_images.html). Use filtered scaling for painted art unless review indicates otherwise. Use an atlas only after measuring need and allow padding against neighboring pixels. Darken covered tiles and add an extra cue such as chamfer highlight removal. Simulate gameplay in portrait and check an actual phone.
4. For free supporting assets, start with the [research catalog](RESEARCH_CATALOG.md). Record the asset-specific source, license text, version and attribution before reuse. Keep generated source images and editable work away from runtime imports when possible.

## Optional Blender route

Use Blender when the tile shape needs a consistent bevel that is easier to render than paint or when an agreed interaction needs real 3D. Use the installed Blender route and universal character protocol for actual 3D character or model work. Establish units, origin, view and light; use a separate editable copy. Render top and fixed three-quarter views to PNG for the 2D game. For a live 3D experiment export only selected geometry/materials to glTF 2.0 `.glb`, then verify scale, orientation, materials, alpha and lighting after import in Godot. Use a separate probe first. See [Godot 3D import formats](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html) and [SinProject transfer](SINPROJECT_TRANSFER.md).
