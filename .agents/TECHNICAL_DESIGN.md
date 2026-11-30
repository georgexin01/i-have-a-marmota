# Technical design for the first playable

The main pair slide game is implemented. The table below captures the app and its content boundaries. The tray section describes a separate prototype.

| Responsibility | Godot implementation |
|---|---|
| App root | `Main.tscn` with a full-rect `Control`, editable 2D layout for home, play and dialogs, and texture-backed styles |
| Board and tile views | Custom `Control` with quiet grid spacing, generated tile body, face art and clear effects on a white field with 20% opacity grass. Draw from the same cell rectangle used to resolve input |
| Puzzle state | Typed GDScript for stable tile IDs, kinds, occupancy and phase. Add layer, blocker IDs and an ordered tray only for the tray prototype. Given a level and move trace it returns the same result regardless of animations |
| Content | Stable levels in `stages.gd`, each with authored rows and a winning solution trace. Instantiate mutable board state per attempt |
| Persistence | Local versioned save under `user://`; settings and resume data can evolve independently. Validate IDs, bounds, version and rules before restoring. Recover to an intact saved session or a fresh level |

## On-board slide contract

Represent cells with `Vector2i` and stable tile IDs. Capture one pointer. Determine the group from occupied cells immediately ahead and clamp to the empty corridor. Show continuous travel and recalculate the candidate when the rounded request changes. At release the evaluator checks the picked tile's nearest visible partner along the cardinal lines at the exact stop. Retry rebuilds the starting layout from the stage seed. The [pair slide rules](PAIR_SLIDE_GAMEPLAY.md) define game choices, [group drag cases](GROUP_DRAG_CASES.md) record outcomes and the [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) maps them to code and verification.

## Tray tap and resolution contract

1. Convert touch or mouse to board coordinates once. HUD and dialogs consume their own input. Pick the topmost drawn eligible target in the visible hit region, with a consistent tie break. A blocked surface may give feedback but cannot pass a tap to a lower tile through its visible area.
2. Determine eligibility from the immutable higher-layer footprint relations and remaining tile IDs. A positive-area overlap blocks selection in the first proposed rule; identical-layer overlap and incomplete start state should be caught by content validation. Keep render `z_index` synchronized with visual order. Godot drawing order alone does not define input order.
3. Accept the move once. Update board, blockers and tray, then clear triples, then evaluate win or full-tray loss. Lock or serialize incoming actions during the visual transition. UI rebuilds from committed state and can cancel animations on retry without changing the result.
4. Store a solution trace of legal tile IDs for authored levels. Validate tile kind counts, blocker references and acyclic layer relationships. For procedural levels, store generator version and seed, guarantee or search for a legal solution within a budget, and reject unverified boards from the playable pool. Solvability does not establish difficulty.

Use `InputEventScreenTouch` and desktop pointer through a single path or configure touch-to-mouse emulation consistently. If listening to both, deduplicate emulated events. Verify overlapping taps, hidden targets, two fingers, rapid taps, popup interception and rotation/resizing. Consider `TileMapLayer` for static patterned backgrounds or grid authoring. Individual interacting stacked pieces need separate IDs, state and animation.

## Portrait, language and polish

- The logical canvas is 480 × 854 with `canvas_items` and `expand`. On Android, [Main](../game/main.gd) converts the display safe rectangle to root coordinates using the viewport transform. The Home actions, stage picker, board/HUD and modal content respect those insets. The background and maple curtain still fill the canvas. Insets refresh at startup, on resize and on returning to the app. [Godot display safe area](https://docs.godotengine.org/en/4.7/classes/class_displayserver.html#class-displayserver-method-get-display-safe-area)
- Use stable translation keys and Godot translation resources from a UTF-8 CSV or PO. Start by testing `en` and `zh_CN`, including CJK fallback, a long string and missing-key behavior. Add further locales once the layout survives expansion and wrapping. Tile faces should read without embedded text.
- [Simplified Chinese strings](../game/locale/zh_CN.po) are applied by Godot. Translate format patterns before adding stage numbers or tool counts. Home switches locales and stores the setting in `user://marmota_preferences.cfg`, separate from campaign progress.
- [Marmota Sans SC](../game/locale/MarmotaSansSC.ttf) is the 580-weight, 214-glyph Noto Sans SC subset shipped with the game. When adding Chinese strings, rebuild the glyph subset from the UTF-8 PO plus ASCII and UI punctuation. Keep the font family name `Marmota Sans SC` and the [SIL OFL notice](../game/locale/NotoSansSC-OFL.txt) in source and exports. Check new glyphs at 360 × 800. [Noto Sans SC source](https://github.com/google/fonts/tree/main/ofl/notosanssc)
- Use a raised bevel and soft offset shadows for 2.5D, a short lift on pick, tray movement and a restrained match response. Offer separate music/SFX controls and a reduced-motion option when polish is implemented. Do not rely on hue alone to signal focus or blocked state.
- Track input response, startup time, frame time and memory on one representative Android device first. Set budgets after measuring it. Desktop render and headless checks have different coverage.

See the [runbook](GODOT_RUNBOOK.md), [workflow](WORKFLOW.md) and [official 2D manual](https://docs.godotengine.org/en/4.7/tutorials/2d/index.html).
