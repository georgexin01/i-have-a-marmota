# Group drag cases

This matrix defines the current Marmota rules. Read [pair slide gameplay](PAIR_SLIDE_GAMEPLAY.md) for the gesture, stages and visuals. The authoritative move evaluator is [puzzle_rules.gd](../game/puzzle_rules.gd).

## Press, preview and release

| Input case | Expected outcome |
|---|---|
| Press an occupied grid cell | Capture that pointer, highlight its tile and leave occupancy unchanged |
| Press empty space, the margin, or a HUD control | No board gesture starts. Moving onto a tile later does not select it |
| Tap and release inside the board, with travel below the threshold | Clear the picked tile and an edge-sharing tile with the same symbol. The drag instruction appears if no match is available |
| A tap finds matching partners at the same distance | Use up, right, down, left priority and commit one pair |
| Start diagonally | Choose the dominant axis. Hold it until the pointer returns to the pickup point |
| Move across the other axis away from the pickup point | Keep previewing on the locked axis, including when a blocked group has zero travel |
| Return to the pickup point, then move perpendicular without lifting | Restore the old group in its original cells. Start a new group on the other axis. A matching release commits only that final group |
| Drag back and release inside the pickup cell | Clear the target highlight and restore the group without recording a move |
| Reverse on the same press | Return the original group toward its start. Crossing the press point previews the opposite group from the original state |
| Second finger or a synthetic mouse event from the same touch | Do not start another board drag or replace the first pointer. Actual left-mouse drag follows the same rules |
| Release a captured drag beyond the board or past the tile that stops the group | Scan from the clamped stop even when the pointer is beyond the board. A miss restores the preview |
| OS cancels the captured touch or the layout resizes | Cancel the preview and leave occupancy unchanged |
| Pause, restart, app background or focus loss during a drag | Cancel the preview. Resume uses the last committed cells |
| Board is clearing a pair or showing a modal | Ignore new board gestures. Pause and restart controls remain available where applicable |

## Movement and matching

Coordinates are zero-based with x to the right and y down. A dot is an empty cell. Each letter stands for one symbol type.

| Rule case | Expected outcome |
|---|---|
| Two identical tiles move together and touch along the selected scan direction | They can clear in their shifted cells. A different symbol in front blocks that scan |
| One or more occupied tiles touch in front of the selection | Form a group from the selected tile through the end of the contiguous run. Every member translates by the same distance |
| A tile sits behind the selected tile, in another lane, or beyond a gap | That tile remains stationary. A tile beyond the gap limits travel when reached |
| A boundary or fixed tile leaves no empty cell ahead | The selected tile stays at its starting cell and scans in all four directions |
| A swipe hits a blocking group or edge | Stop at the last reachable cell. Reversal is available on the locked axis |
| A short directional swipe outside the dead zone | Round the travel to the nearest available cell. A directed contact can also clear a pair in place |
| The picked tile aligns with an equal stationary tile across empty cells | Clear it if it is the first tile in that direction. Nearby diagonals may highlight and never clear |
| Several visible partners fit the same tile | Prefer the pointer's side relative to the stop cell center, then its reverse, then the remaining two in up, right, down, left order. Near the center, use the last direction of travel. Highlight and commit one partner |
| A companion aligns with its own partner | The companion and its partner remain on the board. The companion stays shifted when the picked tile clears from a shifted cell. It returns to its own starting cell when the picked tile clears from the origin or finds no match |
| Release lands between cells | Scan from the nearest reachable cell first. If it misses, the fractional position prioritizes the closer side among the neighboring stops |
| The nearest stop misses in a campaign drag | Check reachable stops one and two cells away on both sides of the locked axis, nearest first. Scan four ways from each candidate. Stop at the first matching partner and show only its highlight |
| The lift event crosses a snap boundary without another drag update | Commit the last previewed match. Releasing inside the pickup cell still cancels |
| Drag down to a banana at the bottom of the board with the other banana on either side | Highlight the sideways partner during the drag. On release, settle the group, move the picked banana sideways, and clear the pair with the ceramic impact |
| A possible partner appears while the finger is held down | Fade in the selected partner highlight. The pointer can steer across the stop cell without changing the movement axis. When only one match exists, highlight it automatically |
| No release candidate has a visible match | Restore all positions and leave the move history, Undo and tool charges as they were |
| A new stage opens | Initial gaps allow the first slide. Every planned clear slides into edge-sharing contact with its partner |

### Group example

```text
AB...
..AB.
```

Drag A from (0,0) right two cells. A moves to (2,0) and clears with A at (2,1). The moved B stays at (3,0) and can be picked on the next move. A one-cell campaign release can also clear this pair through the extra stop check.

### Direct and blocked examples

- `AA` clears in place. A full one-cell swipe on `AA.` clears after both tiles shift right. The saved action records the shifted pair and its stop.
- `AB.Z.` forms the group A–B and permits only one step to the right. The gap leaves Z outside the group.
- Rows `.A..` and `A.A.` let the A at (0,1) move right one cell. The forward A at (2,1) wins the tie against the north A at (1,0).
- Rows `AB` and `BA` have no legal move and supply a deadlock fixture.

## Results, feedback and save

| Case | Expected outcome |
|---|---|
| Accepted move with tiles remaining and a legal continuation | Save the pair removal and the companions' final cells once. Play the approach and ceramic impact before accepting the next drag |
| Accepted move finishes the board | Commit the last pair and save the next unlock before finishing the animation. Show Stage Clear afterward |
| Accepted move leaves tiles but no legal continuation | Offer available Undo or Shuffle. Show Stage Lost with Restart Stage if neither recovery action is usable |
| Hint | Highlight a move on a verified winning route. An inconclusive search keeps the charge |
| User pauses during the clear | Freeze the effect and block new board input. Resume finishes the effect and evaluates the round |
| User chooses Home | Keep the saved attempt. Continue replays its accepted moves |
| Missing save, wrong version or invalid move trace | Start from the valid content available. A rejected replay restarts that attempt with its initial layout |
| Offline stage completes | Persist local progression. No timer, ranked entry or rewarded ad is required |

See [player flow](PLAYER_FLOW_AND_RETRIES.md) for future rewarded retry and ranked designs. Recheck the matrix when changing the movement policy or gesture thresholds. Record platform, stage IDs, tested rows and outcomes in [project progress](PROJECT_PROGRESS.md).
