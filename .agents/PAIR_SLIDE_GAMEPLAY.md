# Pair slide gameplay and stage progression

## First release rules

Play one portrait board at a time. The first deliberate drag locks the gesture to either the row or the column. Reverse along that axis while holding the tile. A matching release clears the picked tile and its partner. Other group members stay in their shifted cells. An unmatched release restores the whole preview. The goal is an empty board. No countdown affects an attempt.

These are Marmota rules. See [reference gameplay evidence](GAMEPLAY_RESEARCH.md) for what the published games show.

### Resolve a drag

1. Convert viewport coordinates to board coordinates. Capture one pointer on an occupied cell. Show the tile highlight and keep the actual board state unchanged. Ignore additional fingers until the gesture ends.
2. Cross the dead zone, 24% of the smaller cell dimension clamped to 8–14 logical pixels. Lock to the dominant axis until release. The tile stays upright.
3. Measure travel from the start of the gesture. The moving group consists of the selected tile and its contiguous neighbors in that direction. The first gap separates it from tiles beyond. The group slides into the available empty cells and stops before the next fixed tile or the table edge. Crossing back over the press point restores the first group and starts the opposite group from the original board.
4. Snap to the nearest reachable cell on release. Scan the picked tile's four cardinal lines from its final position. A tile in between blocks the line. Pick the nearest visible stationary partner, breaking ties with the swipe direction and then north, east, south, west. Apply the same scan when travel snaps to zero.
5. Save a matching release as one action. Undo restores the cleared pair and the shifted tiles. An unmatched release, touch cancellation, or release outside the board restores the original positions without saving a move.
6. Show **Stage Clear** on an empty board. When no exact stop can clear a pair, offer available recovery tools. If neither Undo nor Shuffle is usable, show **Stage Lost** and offer **Restart Stage**. See [drag cases](GROUP_DRAG_CASES.md) and [player flow](PLAYER_FLOW_AND_RETRIES.md).

Use typed GDScript, `Vector2i` cell coordinates, and one pure move evaluator for touch, replays, hints and deadlock detection. Keep cell occupancy and view geometry independent. [Godot touch](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html), [screen drag](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreendrag.html)

### Pair clear animation

An unmatched drag eases back in 160 ms. A matched drag settles the group into exact cells, then animates the picked tile approaching its partner and breaks both at contact.

| Phase | Feedback |
|---|---|
| Release and settle | Align the group to its candidate cells in up to 55 ms. Surviving group members stay there |
| Approach | Move the picked tile toward its stationary partner along the clear line. The effect can run perpendicular to the held drag axis. Scale the approach from 90 to 220 ms by gap length |
| Impact | Show fracture lines on both tile faces, then scatter and fade eight ceramic fragments per tile over 270 ms |
| Final pair | Save the next unlock at commit. Show Stage Clear after the burst |

Changed board state is authoritative before the animation. Block further board commands during the clear, keep pause available, and rebuild from the saved replay if the app closes during the animation. A reduced-motion setting with only a quick fade is future polish. The build uses [Godot Tween](https://docs.godotengine.org/en/4.7/classes/class_tween.html).

## Starting campaign and seeded generation

The grid dimensions are columns × rows. Stage 1 introduces nine symbols including cherries, orange, bananas and fig. Add one symbol every two or three stages until Stage 79 reaches 40. Grid tiers can separately drop by one or two tiers and return one tier per stage. The first maximum grid appears at Stage 101.

| Tier | Grid | First stage | Opening tiles at that stage | Symbol kinds |
|---|---:|---:|---:|---:|
| 1 | 10 × 12 | 1 | 68 | 9 |
| 2 | 12 × 14 | 7 | 102 | 11 |
| 3 | 12 × 16 | 18 | 120 | 15 |
| 4 | 14 × 18 | 34 | 166 | 22 |
| 5 | 16 × 20 | 57 | 230 | 31 |
| 6 | 16 × 22 | 101 | 258 | 40 |

Stage 120 uses the maximum 16 × 22 grid with 260 tiles. Starting at Stage 121, levels are generated on demand from a stable stage-number seed. The generator uses verified templates, checked reflections and a split of existing symbol groups that preserves each witness pair. Later bands favor denser boards and use all 40 symbols. Each generated challenge at `stage_number % 13 == 1` has a checkpoint halfway through its recorded solution where exactly one distinct pair can clear with a straight swipe.

Every opening has even counts, a verified winning route and zero equal symbols already facing across a clear row or column. Touching cells count as a clear line. The witness has at least one legal next pair until the final clear. A different move may reach another successful route or a deadlock.

The draw area is borderless, with warm-white empty cells on a true white playfield and botanical art at 20% opacity. Cell height is `min((H - 4) / rows, (W - 4) / (0.82 × columns))`. The cell is 0.82 times as wide as it is tall. The gutter scales down on dense boards to maximize visible tile size. Validate finger targeting and symbol legibility on Android.

## Gameplay tools

- **Hint** highlights a matching drop and loops a small gold arrow until a move commits. It uses the recorded route when reached and bounded search over matching drops after a deviation. An inconclusive search keeps the charge.
- **Undo** reverts a single accepted move or shuffle. Charges spent on other tools stay spent.
- **Shuffle** uses a new seed on every use and randomly chooses positions, pair orientations and the order of both tiles. Adjacent pairs guarantee a route. In the 3.4-second animation, each tile turns three full circles, launches quickly and eases into an upright landing.
- A fresh attempt starts with 3 Hint, 1 Undo and 1 Shuffle. Using a tool reduces its badge. At zero the button is disabled and gray. Charges persist with successful swipes and seeded shuffles. Restart resets the layout and all three charges. The confirmed stage-picker reset also clears unlocks.

Use the [opening campaign generator](../tools/generate_campaign.py), [procedural generator](../game/procedural_stages.gd) and [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) to build and verify layouts. The [early slide fixture](../reference/design/slide-board-v1.json) remains historical.
