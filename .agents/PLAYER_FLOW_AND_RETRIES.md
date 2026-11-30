# Player flow, pause and rewarded retries

The offline build has the portrait home, stage picker, board, pause, free restart, stage-clear and deadlock dialogs. The picker displays 20 square stages in five columns and four rows. It opens near the highest unlock, leaves earlier stages available and disables gray future stages with a centered padlock. Header arrows browse other stages. The only button beneath the grid is **Reset All Stages**. Confirming the separate dialog clears local unlocks and the saved attempt. Cancel returns to the same grid. Settings, Google rewarded retries and online ranking are future work.

Click or tap the dimmed backdrop to dismiss the open popup. The stage picker returns Home. Reset and stage-switch confirmations return to the same picker page. Pause and restart confirmation resume the attempt. Stage Clear and deadlock results return Home. A tap inside the popup stays with the popup, and a backdrop tap is consumed before it can reach the screen below.

## Portrait screens

| Screen or state | Contents and primary action |
|---|---|
| Start | Anime marmota, simple title, **Continue** or **Play Offline**. Put **Online Ladder** below it as a separate choice. Settings can be a small corner button. No account or network wait for offline play |
| Stage select | Show older, current and future stages in the 5 × 4 grid. A gold tile marks the latest unlock. Header arrows browse and Back returns home |
| Play | Stage number, remaining tiles or cleared pairs, pause, and the board. Use the taller upright ivory tile art. Show a ghost swipe for the first gesture. No timer in the HUD or stage logic |
| Pause | **Resume**, **Restart**, **Settings**, and **Home**. Confirm when Restart or Home discards a current attempt. On mobile back or background, cancel an active drag and save the last committed board |
| No Pairs Left | Offer **Shuffle** or **Undo** when a charge and valid action are available. With neither recovery tool usable, show **Stage Lost** and **Restart Stage** |
| Stage Clear | **Next Stage**, **Replay**, and **Home**. Save progress before showing the menu. For online ranked play, add **View Ladder** and show submission state. Offline clears have no ladder buttons or network submission |
| Online Ladder | Show verified progress, latest refresh and the player's position. Offer **Retry Refresh** or **Play Offline** if the service is unavailable. Online progress is separate from offline saves |

Keep the start screen original. Give the marmota one focal position, keep playable actions above safe-area insets, and use Godot labels for English and Simplified Chinese. Test landscape lock behavior where configured, tall and narrow portrait sizes, TalkBack labels where supported, and returning from a device interruption. Ad entry never opens by itself.

## Godot pause boundary

The current modal disables board input, cancels capture and pauses the clear tween. Focus loss or app background opens Pause during active play. Save format 1 retains the stage ID, unlock and accepted move trace for reconstruction. If fullscreen ad or broader game state later requires tree pause, configure the pause menu and delivery callbacks to process then. Record attempt ID and award state when assisted retries are implemented. [Godot pause and process modes](https://docs.godotengine.org/en/4.7/tutorials/scripting/pausing_games.html), [Tree documentation](https://docs.godotengine.org/en/4.7/classes/class_scenetree.html)

## Reserve an AdMob rewarded retry

Proposed launch default is a free restart and up to **one assisted undo per unranked attempt**, offered only after a deadlock when AdMob is ready. An earned reward restores the state immediately before the last committed pair. That state had a legal move; the player can try a different choice. Keep the restored board, move history and used assist flag consistent when they are saved.

1. Prepare rewarded inventory through a project `RewardedRetryService` with an unavailable offline adapter and a mock adapter. The menu should need only readiness and the earned, failed, and dismissed outcomes.
2. Display what the reward is and let the player opt in. Use Google test ad units or test devices during development. Google's rewarded format can serve video or other eligible creatives.
3. Bind each show attempt to the active run and stage. Grant only on the SDK earned callback. A load failure or early close leaves the normal restart accessible. Deduplicate a repeated callback. Apply a late valid callback only to its original attempt, with a consistent policy if that attempt has since ended. Show an explanation if the ad fails.
4. Keep assisted runs out of the main ranked ladder. If competitive rewards are ever introduced, require a trusted server with Google's signature verification and duplicate transaction handling before granting them. Client ad events alone are suitable only for the local retry design.
5. Configure and verify privacy and consent before making live requests. Exercise grant, denial, close, no-fill, duplicate, airplane mode, background and resume on a device. Use test IDs until the live configuration is reviewed.

Primary references are [Google rewarded ads](https://developers.google.com/admob/android/rewarded), [rewarded ad rules](https://support.google.com/admob/answer/7313578), [UMP consent](https://developers.google.com/admob/android/privacy), and [server-side verification](https://developers.google.com/admob/android/ssv). The community [Poing Studios Godot AdMob v5.1.0 release](https://github.com/poingstudios/godot-admob-plugin/releases/tag/v5.1.0) lists a 4.7.2 Android template. Pin a compatible release and smoke test Gradle export and its callbacks on a scratch project before adoption. This project has no AdMob installation or credentials yet.
