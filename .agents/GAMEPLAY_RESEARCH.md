# Gameplay and engine research

Reviewed 2026-11-29–30. Use this to study interaction, progression and player feedback. Keep Marmota's assets, levels, layout and presentation original.

## Reference games

| Reference | Evidence and mechanics | Original engine |
|---|---|---|
| **砖了个砖**, main research target | Publisher confirms clearing bricks, building towers and a hometown theme. A screenshot set matching the WeChat listing shows a dense flat board, percentage progress, hint/shuffle icons and no visible tray in that board view. The set also shows Daily Challenge, a locked Endless Challenge and a reward screen. Public descriptions disagree on board sliding versus a tray and on timing. The title appears on listings for other products. [Publisher](https://easygame2021.com/index.php?a=index&c=Lists&m=home&tid=6), [matching screenshot listing](https://www.4k99.com/detail/5094), [slide report](https://www.soyobus.com/tool/wxminigame/game/zhuanlegezhuan), [tray report](https://wanxiaoyouxi.cn/game/zhuan-le-ge-zhuan/) | Unverified. The publisher's relationship to 羊了个羊 does not establish a shared runtime |
| **羊了个羊** | The publisher describes a level-clearing puzzle and highlights the second level's difficulty on its homepage. Screenshot references show piled tiles, covered surfaces, a bottom tray and utilities. A contemporaneous illustrated report describes collecting matching sets of three in a seven-slot tray. Confirm booster behavior by mode before treating it as a rule. [Publisher](https://easygame2021.com/index.php?a=index&c=Lists&m=home&tid=4), [contemporary gameplay report](https://epaper.qingdaonews.com/qdzb/resfile/2022-09-27/A09/qdzb-20220927-A09.pdf) | Cocos, according to the [Cocos CEO's published talk](https://www.nxrte.com/zixun/15045.html). Exact editor version and project language are unverified |
| **抓大鹅** | Developer describes finding three identical objects, physically shaking the phone to disturb the pile and winning when the container is empty. The App Store listing describes 3D scenes, timed clearing and collection rewards for the iOS release. Version and platform matter for timers, boosts and modes. [Developer page](https://www.kunpo.cc/games/zhuadae.html), [developer's App Store listing](https://apps.apple.com/cn/app/%E6%8A%93%E5%A4%A7%E9%B9%85/id6475341440) | Unverified. A physics-looking pile does not identify the engine |

### Evidence and next observation for 砖了个砖

In the [publisher's video](https://easygame2021.com/uploads/allimg/20251210/2-25121010391J16.mp4), sampled frames near 00:24 show a flat, densely tiled board, near 00:25 show cleared spaces and the brick reward, and near 00:26–00:28 show construction and regional towers. Together with the matching screenshot set, this supports prototyping on-board interaction first. The promotional cuts do not establish the exact gesture, match size, timer behavior or rules across modes.

| Evidence | What it establishes |
|---|---|
| [Public recording linked by the WeChat listing](https://static.4k99.com/h5_game/video-records/13894665/20260813/984b1877-96ec-11f1-b50b-feb6221913f1.mp4), roughly 00:02–00:03 | The opening board in this clip has **18 occupied tiles**. There are five visible rows with 3, 4, 3, 4, and 4 tiles, four column positions, and nine matching symbol pairs. The clip is composited with a decorative background and shows no stage number |
| Same recording, roughly 00:03–00:09 | Matching symbols disappear in pairs, with small light fragments bursting at both tile positions. The footage is edited and shows no visible finger or complete start-to-clear sequence |
| [Dense board screenshot](https://static.17yoo.cn/h5_game/wx_game/wx1650bdeedb17dfea/9cd65892d673637ee9790a4d4aa0eb06.png) | **140 occupied cells**, counted as 10 columns × 14 rows with zero displayed progress. The screenshot has no visible stage number. It shows progress and two tool icons, with no visible tray or countdown |
| [Start screen](https://static.17yoo.cn/h5_game/wx_game/wx1650bdeedb17dfea/5c3a7d3ad1ce9d03d4a991a08f369b6e.png) and [reward screen](https://static.17yoo.cn/h5_game/wx_game/wx1650bdeedb17dfea/2b5ec0004adcc5d2e930a9684cf6bad7.png) | The start screen shows settings, daily challenge, locked endless challenge, leaderboard and favorites. The reward screen shows collected items, a confirm button and a share icon. The set does not show how a level clear enters that reward screen |
| [Douyin gameplay report](https://youxichaguan.com/archives/135848) | Describes horizontal or vertical movement, clearing two matching tiles, a daily challenge and advancing floors in a tower mode. Treat it as coverage of the reported Douyin release |
| [WeChat player's technical notes](https://github.com/pxzxj/brick-brick) | The author describes an unobstructed straight-line match, movement that can push a contiguous group, and a hard fourth level which can end with no moves. This is a player observation from one build. The repository is a reference rather than a dependency |

**INSUFFICIENT DATA** for the original Stage 1 tile total, a verified stage-by-stage count, and the original generator or exact grouping algorithm. Neither counted sample is labeled Stage 1. A complete recording from the exact publisher's WeChat stage selection into the initial board and through Stage Clear would settle the stage attribution and menu behavior. The [Marmota stage plan](PAIR_SLIDE_GAMEPLAY.md) defines independent counts and rules.

Open the publisher's WeChat link or use a recording where the publisher and mode are identifiable. Record date, platform, mode and timestamps for the following.

1. From launch, record how many actions lead to the first meaningful move. Identify tutorial prompts, whether play resumes, and how the difficulty changes over the first two levels.
2. Try a tap without movement, a drag in each cardinal direction, an adjacent match, an open straight line across a gap, and a blocked move. Check whether a contiguous group shifts and whether that behavior varies by mode.
3. Count occupied tiles and symbol kinds at the first controllable frame of each numbered stage. Record whether the same level changes after Retry or on another day before treating the count as fixed.
4. Record win, loss, timeout or no-legal-move behavior; retry and compare the board. Capture each visible boost, where it applies, and whether it restores a move, changes the board, or merely points to a candidate.
5. Record tower progress, modes, rewards and social prompts separately from the puzzle. Label unseen cases unverified. Do not infer generator logic, win rates, runtime or server behavior from a UI capture.

### Player-captured drag and impact references

Reviewed all 15 screenshots, `1000030197.jpg` through `1000030211.jpg`, from the three user-provided batches. The early frames labeled `第 1 层` show a packed board with several corridors. `0198` shows a shifted column with the yarn tile highlighted. `0199` and `0204` show adjacent rake and pea pairs with one tile highlighted. `0200`–`0202` show different positions for the highlighted bag and its row neighbors. `0203` shows a selected fence beside a tomato, so that still gives no evidence of a match through the tomato. `0205`–`0206` show a selected chicken and shifted tiles in its column. `0207`–`0210` show the fragments in several areas of the board. `0211` shows two neighboring tile faces visibly cracked before they disappear.

The stills establish positions, highlight treatment and fragment appearance. The user's play notes specify the gesture order, the fixed drag axis, reversal, the snap-back after a miss and the selected tile's automatic approach on release. Marmota uses its own timings and materials. The exact timing and input path of any individual screenshot are unverified.

## Engine and language for Marmota

| Shipping target | Fit |
|---|---|
| **Standalone Android first** | **Godot 4.7.2 Standard and typed GDScript.** Build a true 2D board with shallow bevel and shadow art. Use `Control` for the HUD and tray, a tile scene for visual reuse, and a pure state model for overlap, matches and save replays. GDScript fits the existing editor and this rules workload. [Godot scripting languages](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/scripting_languages.html), [Android export](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_android.html) |
| **WeChat Mini Game becomes a shipping requirement** | Prototype export early, using a separate project copy and the version-matched [community Godot exporter](https://github.com/AnranS/godot_for_minigame/releases/tag/v0.3.3). Check packaging, renderer, cold start, touch and audio on real WeChat devices. Cocos Creator and TypeScript are the alternative when the team needs the native Mini Game publishing route. Preserve portable level and replay fixtures so both routes can use the same data. [Cocos Creator publishing guide](https://docs.cocos.com/creator/3.8/manual/en/editor/publish/publish-wechatgame.html) |
| **Godot C# or C++** | Consider only when the project has a concrete .NET need or profiling identifies a costly subsystem. Godot documents mobile C# export as experimental and Godot 4 C# has no web export. [Godot C# platform support](https://docs.godotengine.org/en/4.7/tutorials/scripting/c_sharp/c_sharp_basics.html) |

For Marmota's touchscreen drag, use `InputEventScreenTouch` for finger down/up and `InputEventScreenDrag` for movement. Keep one pointer ID, measure movement in board coordinates, and bind the gesture to the active tile. A tap highlights only. The [pair slide rules](PAIR_SLIDE_GAMEPLAY.md) define release, adjacency, and cancellation. [Godot touch events](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html), [Godot drag events](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreendrag.html)

For the playable implementation and more firsthand gameplay and Godot input samples, use the [Godot pair slide workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) and [original campaign](../game/stages.gd).
