# Project progress

## Historical foundations · 2026-11-29

- `project.godot` identifies `IHaveAMarmota`. The project has an icon and starter settings. Inspection found no main scene, gameplay scripts or export presets. Git is not initialized in this folder.
- Current settings name Godot feature version `4.7`, Mobile renderer, D3D12 on Windows, `canvas_items` stretching with `expand`, and Jolt for optional 3D physics. The folder named `D:\Program Files\Godot_v4.7.2-stable_win64.exe` contains editor and console binaries. Console `--version` reported `4.7.2.stable.official.ed1daf0bf` and the Windows editor process title matched the project.
- A disposable copy of the starter config and SVG passed Godot console `--import`, `--check-only --script` and a headless `Node2D` scene run (all exit 0). The scene loaded its imported 128 × 128 texture and printed `MARMOTA_2D_PROBE_OK`. This proves the local CLI, GDScript and 2D resource loading path. Visual and device checks are still open.
- A fresh `codex debug prompt-input` from the project root included the root instructions and links to the knowledge index and project progress. The project directs Codex to read those links on startup.

## Current milestone · 2026-11-30

The offline campaign keeps its existing 120 stages and creates later boards on demand. Seeded shape variants and pair-preserving symbol splits increase variety to 22 symbols and keep the 14 × 20 maximum. The winning route is available at every state along the witness. Stage 10,000 is a milestone and the player can continue afterward.

- Godot 4.7.2 verified 10,001 distinct layouts and 929,645 pair clears. Each opening passed the four-direction clear-line check. All 760 challenge checkpoints checked had exactly one distinct legal pair at the halfway state of their recorded solutions.
- A 22-check UI probe verified continuous drag past a potential match, soft highlight, route-guided Hint, persistence of tool charges, shuffle/undo behavior and loss/restart. Fresh attempts use 3 Hint, 1 Undo and 1 Shuffle.
- The Windows Mobile/D3D12 renderer showed the 22-symbol [Stage 10,000](../reference/art/gameplay/endless-stage10000-360.png), [drag glow](../reference/art/gameplay/endless-drag-glow-432.png), [exhausted tools](../reference/art/gameplay/endless-exhausted-432.png) and [faster shuffle launch](../reference/art/gameplay/endless-shuffle-flight-432.png) at 432 × 769 and 360 × 800. Shuffle settled in about 3.4 seconds.
- The [request tracker](REQUEST_TRACKER.md) records earlier features, evidence and outstanding items. Android export and handset tests and multilingual UI remain pending. The online ladder and rewarded retry remain documented integrations.

## Foundation release · 2026-11-30

The offline build has 120 original stages from 8 × 10 through 14 × 20. It climbs six tiers, with repeat drops of one or two tiers and one-tier recovery per stage. The white board has warm-white cells and 20% opacity grass and clover. Group sliding, across-gap matches, Hint, Undo, animated Shuffle, local progress and the 5 × 4 image stage picker run from [Main.tscn](../game/Main.tscn) in Godot 4.7.2. See the [gameplay rules](PAIR_SLIDE_GAMEPLAY.md) and [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md).

- A clean import and startup in the active project reported zero errors. The isolated resolver replay cleared all 120 boards, 8,108 pairs and 3,265 group pushes. Every opening had zero visible same-symbol pairs. Four-direction probes covered gaps, blockers and overshoot. The gesture path passed simulated touch on Stages 1 and 120.
- The isolated UI check passed 20-tile picker navigation, disabled future stages, reset cancellation and confirmed reset. Shuffling displaced every tile across 120 tested seeds and kept the same IDs. Saved shuffle replay and Undo after a shuffle or a match passed.
- Windows Mobile/D3D12 verified 432 × 769 and 360 × 800 renders. Shuffle settled in about 3.39 seconds. At 360 × 800, the Stage 120 tile body is about 22 × 28 screen pixels. Review [Stage 1](../reference/art/gameplay/campaign-stage01-432.png), [Stage 120](../reference/art/gameplay/campaign-stage120-360.png), [stage picker](../reference/art/gameplay/campaign-stage-picker-432.png), [reset dialog](../reference/art/gameplay/campaign-reset-confirm-432.png) and [shuffle in progress](../reference/art/gameplay/campaign-shuffle-432.png).
- The updated campaign uses revision 3. Earlier attempts restart on the revised layout while retaining unlocks. The [generated resources and prompts](PANTRY_IMAGE_ASSETS.md) include new tile faces, the clover, stage squares, lock and board tools.
- The [gameplay research](GAMEPLAY_RESEARCH.md) records externally observed rules, source links and missing reference evidence. The [earlier eight-tile slide and tray fixtures](../reference/README.md) are independent experiments.
- Android touch, safe areas, native lifecycle and export still need device verification. [Google rewarded retries](PLAYER_FLOW_AND_RETRIES.md) and the [Sheets and Apps Script ladder](LEADERBOARD_SHEETS.md) remain integration designs.

## Art and motion verified · 2026-11-30

- The user selected [anime marmota v2](../reference/art/marmota-mascot-anime-v2.png) as the main art reference. The [art direction](ART_DIRECTION.md) now owns the palette, tile geometry and animation rules. The game assets contain the taller ivory and teal tile body and four separate 512 × 512 symbol textures.
- Godot 4.7.2 loaded both transparent mascot sprite sheets through their `SpriteFrames` resources in a disposable copy. Each has twelve 128 × 128 or 256 × 256 frames, 10 fps and looping enabled. GIF previews have the same frame counts and transparent corners. The earlier smaller versions were removed at the user's request.
- The user chose static mahjong tile art at exactly 0°. Godot verified the [tile preview](../assets/art/tiles/mahjong-tile-preview.tscn) at zero rotation and skew, with no animation player. The revised v3 source has richer ceramic shading at the same original resolution. The Mobile renderer produced and validated a [1024 × 1024 lossless PNG](../reference/art/mahjong-tile-upright-v3-preview.png). The playable scene falls back to tracked v2 when v3 is absent.

## Version control · 2026-11-30

The local project has a Git commit on `main` and an `origin` pointing to [IHaveAMarmota on GitHub](https://github.com/georgexin01/i-have-a-marmota). The public remote had no branches at the check. The current ignore rules skip new files under `assets/` and `reference/`. Before pushing the revised tile scene, include its v3 texture in the commit and verify that a clean checkout has every referenced runtime texture. Existing tracked files remain tracked under these rules.

## Open decisions

Brand title, drag threshold, difficulty growth, optional reward tuning, supported languages and shipping targets need product review. Start with Android device validation and English plus Simplified Chinese as proposed baselines. Device coverage, Google integration, export setup and build acceptance belong to later milestones.
