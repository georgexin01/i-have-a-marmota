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
| Mascot loop previews at 128 and 256 pixels | Assets verified | [Animation workflow and sprite sheets](ART_DIRECTION.md). The home screen uses the high-resolution still |
| White playfield, transparent grass and clover accents, readable symbol faces, limited text | Implemented | [Asset guide](PANTRY_IMAGE_ASSETS.md), [gameplay design](PAIR_SLIDE_GAMEPLAY.md) |
| Touch/mouse drag, group push, across-gap match, reverse and turn freely, no-match drops, soft glow | Implemented | [Drag cases](GROUP_DRAG_CASES.md), [board view](../game/puzzle_board.gd). Release commits the final snapped placement |
| Six grid tiers, periodic drops, increasingly varied symbols, expandable stage generation | Implemented | [Progression and stage generation](PAIR_SLIDE_GAMEPLAY.md) and [generator](../game/procedural_stages.gd) |
| Solvable route, some forced halfway pairs, live Hint, limited Undo/Shuffle, loss and restart | Implemented | [Gameplay tools and loss](PAIR_SLIDE_GAMEPLAY.md), [player flow](PLAYER_FLOW_AND_RETRIES.md), [solver](../game/puzzle_solver.gd) |
| Shuffle tile flight and rotation with a fast launch and slower landing | Implemented | [Board view](../game/puzzle_board.gd) uses a 3.4-second staggered shuffle |
| Maple transition for stage entry, exit, replay and next stage | Implemented | [Leaf curtain](../game/leaf_transition.gd) uses six autumn and two light-green variants. The screen swap waits for opaque coverage |
| Subtle sunlight and shallow tile shadows | Implemented | [Main scene](../game/Main.tscn) and [board view](../game/puzzle_board.gd) |
| 20 visible square stages, locked gray tiles, confirmed full reset, pause and offline resume | Implemented | [Stage picker](../game/StagePicker.tscn), [player flow](PLAYER_FLOW_AND_RETRIES.md) |
| GitHub as repository destination | Configured locally | The project points to [IHaveAMarmota](https://github.com/georgexin01/i-have-a-marmota). This delivery is in the worktree |
| Android app and handset touch verification | Pending | Desktop Godot checks are recorded. The project has no export preset and the standard Android SDK path was unavailable on this host |
| Multiple game languages | Pending | The current UI is English. English plus Simplified Chinese is the documented first localization milestone |
| Online ladders, Google Sheets and Apps Script | Reserved | [Leaderboard integration design](LEADERBOARD_SHEETS.md). Offline play and unlocks are local |
| Google rewarded retries | Reserved | [Player flow and rewarded retry design](PLAYER_FLOW_AND_RETRIES.md). Local tool limits and restart work offline |

At handoff, update this tracker when an item's status or next check changes. The progress note records which version and checks support the status.
