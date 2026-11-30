# Marmota request tracker

Record each user-facing change here or link to its owning project note. Use [project progress](PROJECT_PROGRESS.md) for the latest check and environment. Reopen an item when new evidence or a corrected specification changes it.

| Request | Current state | Evidence or remaining work |
|---|---|---|
| Godot and GDScript for an original top-down mobile puzzle | Implemented | [Godot runbook](GODOT_RUNBOOK.md), [main scene](../game/Main.tscn), [production workflow](WORKFLOW.md) |
| Research WeChat reference mechanics, recording examples, layouts and stage progression | Documented | [Gameplay research](GAMEPLAY_RESEARCH.md). Reference board counts are scoped to observed clips and images. The game uses original layouts and artwork |
| Free Godot skills and GitHub resources | Documented and routed | [Research catalog](RESEARCH_CATALOG.md), [project skill](skills/marmota-godot-2d/SKILL.md). Native Godot handles current validation |
| Reuse important Unreal, Blender and asset lessons | Documented | [SinProject transfer](SINPROJECT_TRANSFER.md), including source inventory and scoped review, and [art pipeline](ART_PIPELINE.md) |
| Restart-time Codex routing and project knowledge | Configured | [Project AGENTS.md](../AGENTS.md), [knowledge index](INDEX.md), and the host Godot skill/workflow route |
| Cute anime marmot, tall mahjong tile, 0° artwork, and high-resolution raster | Implemented | [Art direction](ART_DIRECTION.md), [generated assets](PANTRY_IMAGE_ASSETS.md). Tiles stay upright in regular play and rotate transiently when shuffled |
| Mascot loop previews at 128 and 256 pixels | Implemented | [Animation workflow and sprite sheets](ART_DIRECTION.md). Stage Clear plays the 12-frame 256 px loop |
| White playfield, transparent grass and clover accents, readable symbol faces, limited text | Implemented | [Asset guide](PANTRY_IMAGE_ASSETS.md), [gameplay design](PAIR_SLIDE_GAMEPLAY.md) |
| Axis-locked touch and mouse drag, group push, same-axis reversal, and unmatched rollback | Implemented | [Drag cases](GROUP_DRAG_CASES.md), [board view](../game/puzzle_board.gd). Only exact matching drops commit |
| Smooth return on a miss and ceramic collision on a match | Verified on desktop | [Drag cases](GROUP_DRAG_CASES.md). The picked tile alone clears its nearest visible partner. Desktop tests checked all four directions, companion-only rollback and save replay |
| Clean gold tool buttons with centered icons | Verified | [Gold toolbar](../reference/art/gameplay/marmota-gold-toolbar-432.png). Godot checked both portrait sizes, Hint consumption and Undo state changes |
| Six enlarged grid tiers, periodic drops, 40 symbols and expandable stage generation | Verified | [Progression and stage generation](PAIR_SLIDE_GAMEPLAY.md). Stage 1 has 68 tiles and nine symbols. Stage 79 reaches 40 symbols. Godot replayed Stages 1–10,001 |
| Solvable route, some forced halfway pairs, live Hint, limited Undo/Shuffle, loss and restart | Implemented | [Gameplay tools and loss](PAIR_SLIDE_GAMEPLAY.md), [player flow](PLAYER_FLOW_AND_RETRIES.md), [solver](../game/puzzle_solver.gd) |
| Random shuffle and eased 3.4-second flight | Verified on desktop | [Shuffle layout](../game/puzzle_shuffle.gd) produced 32 different layouts, each moving all tiles and retaining a winning route |
| Maple transition for startup, stage entry, exit, replay and next stage | Verified on desktop | [Leaf curtain](../game/leaf_transition.gd) uses 1,800 independently timed leaves. Two desktop viewport tests found no gaps at full cover |
| Four new Stage 1 fruit faces and a looping arrow | Verified on desktop | [Fruit atlases and hint arrow](PANTRY_IMAGE_ASSETS.md). Eighteen new faces extend the full palette. The small arrow repeats until a move commits |
| Five landscape wallpapers with the marmot and tile symbols | Verified on desktop | [Wallpaper art and prompts](PANTRY_IMAGE_ASSETS.md). Consecutive launches selected different wallpapers. Each wallpaper shows eight gameplay faces |
| Subtle sunlight, shallow shadows, illuminated border, gradients and particles | Verified on desktop | [Visual effects research and review workflow](VISUAL_EFFECTS.md), including mobile performance checks |
| 20 visible square stages, locked gray tiles, confirmed full reset, pause and offline resume | Implemented | [Stage picker](../game/StagePicker.tscn), [player flow](PLAYER_FLOW_AND_RETRIES.md) |
| Dismiss popups by tapping the backdrop | Verified | Mouse checks covered picker, confirmations, pause and results. Android 15 touch checks confirmed dismissal, reset cancellation, and no taps reaching the background |
| Markdown backup on GitHub with local game assets and art | Local policy verified | The Git index contains Markdown and `.gitignore`. Game files and art remain in the worktree. The commit and push to [IHaveAMarmota](https://github.com/georgexin01/i-have-a-marmota) are pending |
| Android app and touch verification | Debug APK verified in emulator | [Android preset](../export_presets.cfg) and [toolchain setup](GODOT_RUNBOOK.md). Android 15 installed and launched offline, accepted 23 swipes through Stage 1 and started Stage 2. Physical handset timing and release acceptance remain open |
| Multiple game languages | Implemented | Home switches between English and Simplified Chinese. Verified menus, gameplay labels, tool descriptions, a real Stage Clear and local language persistence |
| Online ladders, Google Sheets and Apps Script | Reserved | [Leaderboard integration design](LEADERBOARD_SHEETS.md). Offline play and unlocks are local |
| Google rewarded retries | Reserved | [Player flow and rewarded retry design](PLAYER_FLOW_AND_RETRIES.md). Local tool limits and restart work offline |

## Decisions updated by later requests

- Idle tile artwork is upright at 0°. Shuffle is the temporary exception. The 128 px and 256 px mascot loops supersede the earlier tiny pixel art sizes.
- The board stays white and borderless with 20% opacity botanical accents. Startup and Home use five rotating woodland wallpapers.
- The latest rule locks the axis and allows reversal on that axis. The picked tile alone can initiate a clear. A companion-only alignment restores the entire group.
- The current shuffle takes about 3.4 seconds and uses three turns with a slow arrival. Restart restores the stage and progress reset retains the confirmation.
- The current 2.8-second curtain uses 1,800 small leaves. Each starts and fades on its own timing. The scene switches at full leaf coverage.
- The stage picker displays 20 numbered slots at once. The original campaign continues past the 10,000-stage milestone. Online ladders and Google rewarded retries remain integration designs.

At handoff, update this tracker when an item's status or next check changes. The progress note records which version and checks support the status.
