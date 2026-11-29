---
name: marmota-godot-2d
description: Work on IHaveAMarmota's Godot 4.7 portrait puzzle, including deterministic tile rules, touch, layered 2D tile presentation, cute marmota art, Godot checks, localization and mobile export.
---

# Marmota Godot 2D

1. Confirm `project.godot` identifies `IHaveAMarmota`. Read the [current milestone](../../PROJECT_PROGRESS.md) and choose the smallest route from the [index](../../INDEX.md).
2. For the main puzzle, use the [pair slide rules](../../PAIR_SLIDE_GAMEPLAY.md) and [technical design](../../TECHNICAL_DESIGN.md). Keep the drag evaluator and replay independent of presentation. Check valid and invalid drags, board clear, no legal moves, pause and retry when those behaviors change. The tray rules apply only to its comparison prototype.
3. For mascot or tile production, use the [art pipeline](../../ART_PIPELINE.md). Preserve source and generation provenance. Judge shape and symbol legibility at game size before adding an asset.
4. For execution, use the [Godot runbook](../../GODOT_RUNBOOK.md) and record the narrowest check that proves the change. For a full milestone, follow the [development workflow](../../WORKFLOW.md).
