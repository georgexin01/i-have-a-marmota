# IHaveAMarmota project instructions

Start with [.agents/INDEX.md](.agents/INDEX.md) and follow the row for the task. When a skill or workflow links to progress, read the heading or entry for the task. Verify [project.godot](project.godot) before applying engine advice or operating an editor.

Search the implicated folder or symbol first. The local `.ignore` makes source and test files discoverable alongside Markdown and keeps generated files and media out of broad searches. Open a needed asset directly or scope `rg --no-ignore` to its folder. Keep `.gitignore` as the Git backup policy.

- Build an original, portrait, top-down casual tile-clearing game. Its mascot is a real-marmot-inspired 2D anime 土拨鼠 and its presentation uses original tall mahjong-style tiles. Follow the [game brief](.agents/GAME_BRIEF.md) and [user-selected visual direction](.agents/ART_DIRECTION.md).
- The main game clears matching pairs by tap or four-direction drag and has no gameplay timer. Taps check edge-sharing tiles. A drag release checks the first occupied cell along each straight direction from its stop, including across gaps. Other moved tiles stay in their shifted cells after a drag clear. Use the [pair slide rules](.agents/PAIR_SLIDE_GAMEPLAY.md) and [Godot implementation workflow](.agents/GODOT_PAIR_SLIDE_WORKFLOW.md). Keep offline play independent from online rank and ads.
- Use Godot 4.7 and typed GDScript by default. Keep puzzle rules and level data independent of textures, animation and input. Preserve existing renderer and import settings until evidence supports a change.
- Preserve `res://` references, `.uid` files and import settings when editing or moving assets. Treat `.godot/` as generated. Check for an existing editor and unsaved work before opening, importing or editing a live project.
- Use [.agents/WORKFLOW.md](.agents/WORKFLOW.md) for work spanning gameplay, assets, mobile QA or release. Use the [project skill](.agents/skills/marmota-godot-2d/SKILL.md) for a focused Godot task.
- For this project, `publish` and `app publish` trigger the [private Android release workflow](.agents/GODOT_RUNBOOK.md#private-android-publish). A Google Play release requires an explicit Google Play request.
- Update [project progress](.agents/PROJECT_PROGRESS.md) and the [request tracker](.agents/REQUEST_TRACKER.md) when verified work changes a milestone or a user's request. Record the exact check and remaining gaps. External installs, editor bridges and publishing are separate actions from project documentation.
