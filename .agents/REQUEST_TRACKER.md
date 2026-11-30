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
| Mascot loop previews at 128 and 256 pixels | Implemented | [Animation workflow and sprite sheets](ART_DIRECTION.md). Stage Clear plays the 12-frame 256 px loop. Home uses the high-resolution still |
| White playfield, transparent grass and clover accents, readable symbol faces, limited text | Implemented | [Asset guide](PANTRY_IMAGE_ASSETS.md), [gameplay design](PAIR_SLIDE_GAMEPLAY.md) |
| Axis-locked touch and mouse drag, group push, same-axis reversal, and unmatched rollback | Implemented | [Drag cases](GROUP_DRAG_CASES.md), [board view](../game/puzzle_board.gd). Only exact matching drops commit |
| Smooth return on a miss and ceramic collision on a match | Verified | [15 reference screenshots reviewed](GAMEPLAY_RESEARCH.md#player-captured-drag-and-impact-references). Godot checked one-pointer ownership, approach in four directions, cracks and shards. Android touch verified miss and match |
| Clean gold tool buttons with centered icons | Verified | [Gold toolbar](../reference/art/gameplay/marmota-gold-toolbar-432.png). Godot checked both portrait sizes, Hint consumption and Undo state changes |
| Six grid tiers, periodic drops, increasingly varied symbols, expandable stage generation | Implemented | [Progression and stage generation](PAIR_SLIDE_GAMEPLAY.md) and [generator](../game/procedural_stages.gd) |
| Solvable route, some forced halfway pairs, live Hint, limited Undo/Shuffle, loss and restart | Implemented | [Gameplay tools and loss](PAIR_SLIDE_GAMEPLAY.md), [player flow](PLAYER_FLOW_AND_RETRIES.md), [solver](../game/puzzle_solver.gd) |
| Shuffle tile flight and rotation with a fast launch and slower landing | Verified on desktop | [Board view](../game/puzzle_board.gd) uses a 1.65-second staggered shuffle with three full turns per tile |
| Maple transition for stage entry, exit, replay and next stage | Verified on desktop | [Leaf curtain](../game/leaf_transition.gd) uses 300 leaves, four greens and six autumn variants, with wind drift and flutter. The screen swap waits for opaque coverage |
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
- The white borderless gameplay field and 20% opacity botanical accents supersede the green backdrop and carved board frame. Home retains its woodland illustration.
- The latest rule locks the axis for each drag and allows reversal on that axis. The preview resets its previous group when it crosses the press point. An unmatched drop restores all tiles. This supersedes free turning and saved unmatched drops.
- The current 1.65-second, three-turn shuffle supersedes the older 3–4 second flight. Restart restores the stage and progress reset retains the two-button confirmation.
- The current transition supersedes the 60-leaf version. Six autumn and four light-green variants share 300 placements, at 40–60% of the previous linear size.
- The stage picker displays 20 numbered slots at once. The original campaign continues past the 10,000-stage milestone. Online ladders and Google rewarded retries remain integration designs.

At handoff, update this tracker when an item's status or next check changes. The progress note records which version and checks support the status.
