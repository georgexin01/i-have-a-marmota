# Player flow, pause and rewarded retries

The offline build has the portrait home, a Home settings screen, stage picker, board, pause, free restart, stage-clear and deadlock dialogs. Settings includes background music and sound-effect sliders, a language switch, and a scrollable bilingual Terms & Conditions draft. Volume and language preferences are stored locally. The picker displays 20 square stages in five columns and four rows. It opens near the highest unlock, leaves earlier stages available and disables gray future stages with a centered padlock. Header arrows browse other stages. The only button beneath the grid is **Reset All Stages**. Confirming the separate dialog clears local unlocks and the saved attempt. Cancel returns to the same grid. Google rewarded retries and online ranking are future work.

Click or tap the dimmed backdrop to dismiss ordinary popups. The stage picker returns Home. Reset and stage-switch confirmations return to the same picker page. Pause and restart confirmation resume the attempt. Stage Clear returns Home. **No Pairs Left** and **Stage Lost** ignore backdrop taps so they cannot send the player Home accidentally; use an explicit action button. A tap inside the popup stays with the popup, and a backdrop tap is consumed before it can reach the screen below.

## Portrait screens

| Screen or state | Contents and primary action |
|---|---|
| Start | Anime marmota and a primary action for **Learn to Play**, **Continue Training**, or campaign play. A top-right settings icon opens the settings page. Keep the language control inside Settings. Put **Online Ladder** below the primary action only if that integration is built. No account or network wait for offline play |
| Settings | The illustrated Settings background reveals or retracts with a soft diagonal sweep. Controls fade and input waits for the transition to finish. The Terms page returns to Settings. Music and sound effects each have ten audible steps plus mute at 0. Both default to 5/10. Existing preferences map to the same playback gain |
| Stage select | Show older, current and future stages in the 5 × 4 grid. A gold tile marks the latest unlock. Header arrows browse and Back returns home |
| Play | Stage number, remaining tiles or cleared pairs, pause, and the board. Use the taller upright ivory tile art. Show a ghost swipe for the first gesture. No timer in the HUD or stage logic |
| Pause | **Resume**, **Restart**, **Settings**, and **Home**. Confirm Restart, then generate a new campaign opening with the existing tool balance. On mobile back or background, cancel an active drag and save the last committed board |
| No Pairs Left | Offer **Shuffle** or **Undo** when a charge and valid action are available. With neither recovery tool usable, show **Stage Lost** and **Restart Stage** |
| Stage Clear | After the last pair breaks, fade in the illustrated result card with **Next Stage**, **Replay**, and **Home**. Save the unlock and one charge for each of Hint, Undo and Shuffle with the final match. Show all three awards on the card. The rank banner updates after confirmed progress sync and leaves the buttons usable while the request runs |
| Online Ladder | Show verified progress, latest refresh and the player's position. Offer **Retry Refresh** or **Play Offline** if the service is unavailable. Online progress is separate from offline saves |

Keep the start screen original. Give the marmota one focal position, keep playable actions above safe-area insets, and use Godot labels for English and Simplified Chinese. Test landscape lock behavior where configured, tall and narrow portrait sizes, TalkBack labels where supported, and returning from a device interruption. Ad entry never opens by itself.

## Settings sign-out and Android Back

**Log out** sits directly below **Terms & Conditions** and is shown when a local online account session can sign out. Confirmation suspends authenticated requests on this installation and persists the signed-out state. Local board progress, the saved identity, and recovery information are preserved. Use **Sign in** on Home to resume the same account.

Android Back closes the session confirmation or follows the active screen's back behavior. Only Back presses on unobstructed Home count toward exiting. Two presses within two seconds close the game.

## Godot pause boundary

The Pause menu and restart confirmation freeze the background track at its current position. Resume continues playback from that position. Returning to the app keeps the track paused if the game is still paused.

The current modal disables board input, cancels capture and pauses the clear tween. Focus loss or app background opens Pause during active play. Save format 1 retains the stage ID, opening seed, unlock and accepted move trace for reconstruction. If fullscreen ad or broader game state later requires tree pause, configure the pause menu and delivery callbacks to process then. Record attempt ID and award state when assisted retries are implemented. [Godot pause and process modes](https://docs.godotengine.org/en/4.7/tutorials/scripting/pausing_games.html), [Tree documentation](https://docs.godotengine.org/en/4.7/classes/class_scenetree.html)

## Training ground

New guests start training once and resume unfinished lessons. Registered and recovered players skip training even with zero clears. **Reset All Stages** keeps training complete in both save copies and opens Stage 1 after sync or Continue offline. [Lesson data](../game/tutorial.gd) contains three authored boards and their legal moves.

| Board | Practice |
|---|---|
| 2 × 2 | Tap an adjacent pair of marmots, then match a pair of acorns |
| 3 × 3 | Tap edge-sharing marmots, then drag a tile one cell to meet its partner |
| 4 × 4 | Slide the acorn and a neighboring tile together, match the picked acorn, then slide the berries and tap the marmot pair |

The intro explains the gestures in a popup. The instruction card and animated arrow guide each move until the player completes it. The authenticated save records `tutorial_lesson` after each cleared board, so an interrupted board restarts from its beginning. Course completion shows an animated congratulation and starts Stage 1 through the maple transition after three seconds. The **Start Stage 1** button can advance immediately. Training stays outside the stage picker and campaign move history. [Main flow](../game/main.gd), [board guide](../game/puzzle_board.gd)

## Reserve an AdMob rewarded retry

Hint, Undo and Shuffle each offer one rewarded refill per stage attempt once that tool reaches zero. A successful ad adds one use of the selected tool. At zero with a reward still available, the gray button remains tappable. Once the reward is used up, the gray button is disabled and has no alert. Restart, replay and next stage reset eligibility. Resuming the same attempt preserves the used flags and any unspent bonus. Bonus charges expire when the attempt ends.

1. Offer the ad only after a dedicated confirmation with the named tool and exact amount. Follow the [test traffic gate](GOOGLE_PLAY_AND_ADMOB.md#priority-zero--testing-without-live-traffic). Google's rewarded format can serve video or other eligible creatives.
2. While fullscreen content is open, pause the board and music and block underlying game controls. Keep SDK dismissal and OS navigation available. Cancel or early close preserves eligibility. A missing provider, no-fill, load failure or show failure grants one local courtesy use and shows “No ads available…” with the tool and +1. This consumes the same per-tool opportunity as an earned reward. Continue retains it and Replay resets it.
3. Bind each ad to a tool and unique show ticket. The earned callback sets both the used flag and the extra charge in one local save. A stale or duplicate callback cannot grant a charge. Consume the extra charge before an ordinary charge.
4. Keep assisted runs out of the main ranked ladder. If competitive rewards are ever introduced, require a trusted server with Google's signature verification and duplicate transaction handling before granting them. Client ad events alone are suitable only for the local retry design.
5. Configure and verify privacy and consent before making live requests. Exercise grant, denial, close, no-fill, duplicate, airplane mode, background and resume on a device. Use test IDs until the live configuration is reviewed.

The [Android campaign test](GOOGLE_PLAY_AND_ADMOB.md#standalone-android-demo) uses a separate package, sample ad inventory and no production leaderboard endpoint. The [AdMob integration runbook](GOOGLE_PLAY_AND_ADMOB.md#admob-integration-and-placement) owns production consent and rollout.
