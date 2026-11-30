# Group drag cases

This matrix defines the current Marmota rules. Read [pair slide gameplay](PAIR_SLIDE_GAMEPLAY.md) for the gesture, stages and visuals. The authoritative move evaluator is [puzzle_rules.gd](../game/puzzle_rules.gd).

## Press, preview and release

| Input case | Expected outcome |
|---|---|
| Press an occupied grid cell | Capture that pointer, highlight its tile and leave occupancy unchanged |
| Press empty space, the margin, or a HUD control | No board gesture starts. Moving onto a tile later does not select it |
| Tap and release, or travel below the threshold | Show the drag instruction. Retain all tiles and progress |
| Start diagonally | Choose the dominant axis once. The tile stays in its original row or column throughout the drag |
| Move across the other axis before release | Keep previewing on the locked axis |
| Reverse on the same press | Return the original group toward its start. Crossing the press point previews the opposite group from the original state |
| Second finger or a synthetic mouse event from the same touch | Do not start another board drag or replace the first pointer. Actual left-mouse drag follows the same rules |
| Release beyond the board, OS cancels the captured touch, or layout resizes | Cancel the preview and leave occupancy unchanged |
| Pause, restart, app background or focus loss during a drag | Cancel the preview. Resume uses the last committed cells |
| Board is clearing a pair or showing a modal | Ignore new board gestures. Pause and restart controls remain available where applicable |

## Movement and matching

Coordinates are zero-based with x to the right and y down. A dot is an empty cell. Each letter stands for one symbol type.

| Rule case | Expected outcome |
|---|---|
| The adjacent tile in the swipe direction is the same symbol | A zero-cell release clears the nearest partner at its original cell. The swipe direction breaks adjacent ties. If there is room to move, the adjacent tile can travel with the group |
| One or more occupied tiles touch in front of the selection | Form a group from the selected tile through the end of the contiguous run. Every member translates by the same distance |
| A tile sits behind the selected tile, in another lane, or beyond a gap | That tile remains stationary. A tile beyond the gap limits travel when reached |
| A boundary or fixed tile leaves no empty cell ahead | The selected tile stays at its starting cell and checks for a visible partner in four directions |
| A swipe hits a blocking group or edge | Stop at the last reachable cell. Reversal is available on the locked axis |
| A short directional swipe outside the dead zone | Round the travel to the nearest available cell. A directed contact can also clear a pair in place |
| The picked tile aligns with a matching stationary tile | Read the first tile in each cardinal direction. Empty cells are transparent. Clear the picked tile and one partner |
| Several visible partners fit the same tile | Clear the nearest. Break ties by swipe direction, then north, east, south, west |
| A companion aligns with its own partner | The companion and its partner remain on the board. If the picked tile clears, its companions stay shifted. If only a companion aligns, the entire group returns |
| The selected tile passes a valid match before release | The preview can highlight it. Release resolves the final snapped cell |
| A possible partner appears while the finger is held down | Fade in a light partner highlight. Continue moving the group with the pointer up to the corridor boundary |
| A release has no matching line | Restore all positions. Save no move and leave Undo and tool charges as they were |
| A new original stage opens | No matching pair can already see each other along a clear row or column |

### Group example

```text
AB...
..AB.
```

Drag A from (0,0) right two cells. A moves to (2,0) and clears with A at (2,1). The moved B stays at (3,0) and can be picked on the next move. A one-cell release returns both dragged tiles to their starting cells because the picked tile has no match.

### Direct and blocked examples

- `AA` clears when the left tile is dragged right, with zero translation.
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
