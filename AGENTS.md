# IHaveAMarmota project instructions

At the start of a Codex chat in this project, read [.agents/INDEX.md](.agents/INDEX.md) and [.agents/PROJECT_PROGRESS.md](.agents/PROJECT_PROGRESS.md). Use the index to load the smallest relevant design, workflow, or skill. Verify the project through [project.godot](project.godot) before applying engine advice or operating an editor.

- Build an original, portrait, top-down casual tile-clearing game. Its mascot is a real-marmot-inspired 2D anime 土拨鼠 and its presentation uses original tall mahjong-style tiles. Follow the [game brief](.agents/GAME_BRIEF.md) and [user-selected visual direction](.agents/ART_DIRECTION.md).
- The main game clears matching pairs by four-direction press-and-drag and has no gameplay timer. The selected tile can push a contiguous group and initiates the only clear. Use the [pair slide rules](.agents/PAIR_SLIDE_GAMEPLAY.md) and [Godot implementation workflow](.agents/GODOT_PAIR_SLIDE_WORKFLOW.md). Keep offline play independent from online rank and ads.
- Use Godot 4.7 and typed GDScript by default. Keep puzzle rules and level data independent of textures, animation and input. Preserve existing renderer and import settings until evidence supports a change.
- Preserve `res://` references, `.uid` files and import settings when editing or moving assets. Treat `.godot/` as generated. Check for an existing editor and unsaved work before opening, importing or editing a live project.
- Use [.agents/WORKFLOW.md](.agents/WORKFLOW.md) for work spanning gameplay, assets, mobile QA or release. Use the [project skill](.agents/skills/marmota-godot-2d/SKILL.md) for a focused Godot task.
- Update [project progress](.agents/PROJECT_PROGRESS.md) and the [request tracker](.agents/REQUEST_TRACKER.md) when verified work changes a milestone or a user's request. Record the exact check and remaining gaps. External installs, editor bridges and publishing are separate actions from project documentation.
