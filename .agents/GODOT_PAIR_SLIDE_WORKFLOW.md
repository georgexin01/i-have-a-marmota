# Godot pair slide development workflow

Run the project with F5 to exercise the [startup wallpaper, loading bar and version label](../game/Startup.tscn). Run [Main.tscn](../game/Main.tscn) with F6 to check gameplay directly. Choose **Play Offline** for the first available stage. The project uses typed GDScript and a portrait 2D Control scene. Tile depth comes from the art. Grid positions use integer cells and textures stay at 0°.

## Implementation routes

| File | Responsibility |
|---|---|
| [puzzle_rules.gd](../game/puzzle_rules.gd) | Build occupancy from rows, calculate one contiguous lane, resolve a move without mutating the input board, and enumerate immediate legal moves |
| [puzzle_board.gd](../game/puzzle_board.gd) | Draw the board, convert touch and mouse input to grid coordinates, resolve taps as zero-step moves, preview the dragged group, commit the approved board and animate its single clear |
| [stages.gd](../game/stages.gd) | Stage IDs, early grid growth and later milestones, 14 × 18 cap, and layout revision |
| [packed campaign](../game/packed_campaign.gd) | Seeded layouts for both parities, winning openings, symbol distribution and a complete replay |
| [earlier campaign data](../game/campaign_data.gd) | Original tier sequence used to preserve compatible pre-growth saves |
| [solver](../game/puzzle_solver.gd) | Verified route indexing and bounded continuation search for Hint |
| [StagePicker.tscn](../game/StagePicker.tscn), [stage_picker.gd](../game/stage_picker.gd) | Editable stage picker shell, 5 × 4 image tiles, lock states and stage navigation |
| [puzzle_shuffle.gd](../game/puzzle_shuffle.gd) | Seeded relocation that favors separation between repeated symbols and records a legal clear order. Older shuffle actions retain the adjacent-pair algorithm |
| [main.gd](../game/main.gd) | Home, offline selection, pause and result controls, stage unlock and versioned local progress |
| [project.godot](../project.godot) | Main scene, base portrait viewport, stretch and platform renderer settings |

The board sends a validated move to the app after setting occupancy. The app records the accepted command and writes the save. The board animates a copy of the matched art and reports clear or deadlock after the fade. Render timing, texture dimensions and pointer frame rate are independent of the grid calculation.

Open Main.tscn in **2D** to edit layout. The scene initially shows an editor-only preview of Stage 1. Toggle the Home, Game or Overlay node's eye icon to see other layouts. At runtime the app opens Home, and the board builds positions from the selected stage. See [Pantry image assets](PANTRY_IMAGE_ASSETS.md) for texture sources and slices.

## Add or revise a stage

1. Change the [packed campaign generator](../game/packed_campaign.gd) to revise the central pair layout or palette. New attempts start with two gaps. An odd-area grid also reserves a corner.
2. Keep both members of each planned pair together when introducing a new symbol. Adjacent pairs at the opening must be disjoint. Replay commands use `[column, row, direction_x, direction_y, exact_cells]` with zero-based cells.
3. The [campaign verifier](../tools/verify_campaign.gd) checks every size from 10 × 12 through 14 × 18 with all ten historical opening profiles and the current zero-adjacency profile. It tests 13 × 17 directly and replays Stages 1–10,001 by default. Assess difficulty by human playtest.
4. Preserve stage IDs and existing replay formats. Bump the revision for incompatible changes to opening data or seeded shuffles. A release uses `["selected_match", column, row, direction_index, exact_cells]`. Incompatible active attempts restart on the revised board with unlocks and tool charges retained. Confirmed reset replaces the saved state via a same-directory temporary file. [Godot DirAccess](https://docs.godotengine.org/en/4.7/classes/class_diraccess.html#class-diraccess-method-rename-absolute)

```powershell
$godot = 'D:\Program Files\Godot_v4.7.2-stable_win64.exe\Godot_v4.7.2-stable_win64_console.exe'
& $godot --headless --path . --script res://tools/verify_campaign.gd
# Short smoke check, including the first single-opening stages
& $godot --headless --path . --script res://tools/verify_campaign.gd -- 250
```

## Verify the player path

1. Import and launch with the [runbook](GODOT_RUNBOOK.md). For isolated QA use a scratch copy with a unique project name or separate user data directory. This avoids writing the player's local progress.
2. Test [group drag cases](GROUP_DRAG_CASES.md), including four directions, across-gap matching, blockers and overshoot. Inject viewport-coordinate events with `Viewport.push_input(event, true)`. Verify the picker, the reset cancel and confirm paths in a scratch save, undo after a match and after shuffle, and the saved shuffle replay.
3. Exercise **Play Offline**, **Pause**, **Resume**, **Restart Stage**, **Next Stage**, **Replay**, and return to **Home**. Check that a saved valid attempt survives relaunch. Confirm invalid or incompatible replays restart safely.
4. Use the installed Godot console for headless checks. Use an actual rendered run for tile fit and readable feedback. Android device testing is required to evaluate finger targeting, safe areas and lifecycle; measure at least two portrait sizes.
5. Review the [offline player flow](PLAYER_FLOW_AND_RETRIES.md) and [ladder design](LEADERBOARD_SHEETS.md) before adding optional rewarded retries, online ranking or a network dependency.

## Online samples consulted

- Godot documents the distinction between event-based gestures and polling. The input guide covers event propagation, relevant viewport and Control processing, and touch event types. The first-party demo collection offers input examples to inspect independently of our puzzle. [Godot input examples](https://docs.godotengine.org/en/4.7/tutorials/inputs/input_examples.html), [input event propagation](https://docs.godotengine.org/en/4.7/tutorials/inputs/inputevent.html), [official demo repository](https://github.com/godotengine/godot-demo-projects)
- The `pxzxj/brick-brick` author describes contiguous tile movement in the WeChat reference. The `switchball/zhuan-solver` author documents a community board analysis. These are firsthand community observations of particular boards. The exact stage catalog and gesture or tie-break details remain unverified. [brick-brick notes](https://github.com/pxzxj/brick-brick), [zhuan-solver notes](https://github.com/switchball/zhuan-solver/blob/main/Readme.md), [project reference research](GAMEPLAY_RESEARCH.md)
- The GitHub Sokoban project is an independent Godot example of one-axis swipe controls and grid movement. Its push-to-goal rules differ from pair removal. Use it as an input comparison. [Godot Sokoban sample](https://github.com/shubhamtit/sokoban)
