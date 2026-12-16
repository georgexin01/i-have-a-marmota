# Godot 4.7 tools and runbook

## Editor and Windows keyboard

Use **2D** for the board, **Scene** for hierarchy, **Inspector** for properties and signals, **FileSystem** for resources, **Import** for texture options, **Script** for GDScript and **Debugger** for errors and the remote scene tree while running. Start the graybox with a User Interface scene for adaptive layout. Add the board as a child container with an explicit drawing/input space. A `Camera2D` is optional for a fixed fit-to-screen board and useful if the game later scrolls or zooms.

| Action | Windows default |
|---|---|
| Run project / current scene / stop | F5 / F6 / F8 |
| Pause running scene | F7 |
| Save scene | Ctrl+S |
| Open 2D / 3D editor | Ctrl+F1 / Ctrl+F2 |
| Command palette | Ctrl+Shift+P |

Check **Editor > Editor Settings > Shortcuts** if a binding differs. See the [default editor shortcuts table](https://docs.godotengine.org/en/4.6/tutorials/editor/default_key_mapping.html) and [Godot 4.7 editor customization](https://docs.godotengine.org/en/4.7/tutorials/editor/customizing_editor.html). Godot actions mapped under **Project Settings > Input Map** are separate from these editor shortcuts.

The game uses a 480 × 854 portrait canvas with `canvas_items` and `keep_width`. Tall phones gain vertical space. A wider Godot preview still shows a portrait content area. The standalone desktop window is non-resizable and Android is set to portrait. [Project settings](../project.godot), [Godot stretch settings](https://docs.godotengine.org/en/4.7/classes/class_projectsettings.html#class-projectsettings-property-display-window-stretch-aspect)

## Control and verification

The Windows console executable is preferred for commands and output capturing. Confirm any open editor's project identity and unsaved state. Use the current UI for viewport and interactions, the CLI for deterministic operations, and a disposable copy for checks that may write imports while the live editor is open. Verify the working directory or use an explicit path.

```powershell
$godot = 'D:\Program Files\Godot_v4.7.2-stable_win64.exe\Godot_v4.7.2-stable_win64_console.exe'
$project = 'G:\GadotProject\i-have-a-marmota'
& $godot --version
& $godot --help
# Once the project has scripts/scenes, substitute actual paths:
# & $godot --headless --path $project --import
# & $godot --headless --path $project --check-only --script res://path/to/script.gd
# & $godot --headless --path $project --quit-after 60 res://path/to/scene.tscn
# & $godot --path $project res://path/to/scene.tscn
# After configuring the matching templates, Java SDK and Android SDK:
# & $godot --headless --path $project --export-debug 'Android' 'C:\absolute\output\marmota-debug.apk'
```

Check both `$LASTEXITCODE` and output for parse/runtime errors and the expected result marker. `--import` updates project import state. `--check-only` parses the selected script. A headless run can exercise game state, scene loading and assertions, while a real viewport and device establish rendering, interaction, sound and performance. A window title helps identify an open editor, and scripted CLI invocations should always include the project path. Use available native desktop control for editor UI when inspection requires it. An MCP server is optional and must pass a project identity and capability check before relying on it.

## Triage red editor output

1. Start with a fresh run of the affected project and keep the first actionable error, its `res://` path and the steps that produced it. Godot's Output can show messages from an earlier import or run. Check the new log even when the process exits successfully.
2. For a PNG preload error, confirm the source path, its `.import` sidecar and the generated resource under `.godot/imported/`. After adding or moving art, let the Editor finish scanning and importing before running or checking scripts. Use `--import` on a disposable copy when the live editor is open. Fix failed preloads before evaluating type-inference errors from the same code. Preserve the source, import settings and UIDs. [Godot import process](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/import_process.html)
3. Fix reproducible errors in the affected path before closing an update. Repeat the relevant `--check-only` or import and exercise the player action that triggered the error. For board art or Hint changes, start the game, open Stage 1, check the tile faces and use Hint. Review the new Output or console log for errors and warnings. [Godot command-line checks](https://docs.godotengine.org/en/4.7/tutorials/editor/command_line_tutorial.html)
4. If an unrelated or upstream issue cannot be fixed in the current update, record the exact error, reproduction, player impact, and the next update that should revisit it in the [request tracker](REQUEST_TRACKER.md). Startup and gameplay blockers take priority. Record the fresh verification in [project progress](PROJECT_PROGRESS.md).

## Study and ship

### Private Android publish

For `publish` or `app publish`, deliver a signed APK to the user's private Google Drive. Route an explicit Google Play request through the [Play release workflow](GOOGLE_PLAY_AND_ADMOB.md#google-play-first-release).

Use the `Android ARM64` preset for a smaller APK on ARM64 phones. The `Android` preset retains both architectures for emulator testing. Keep the presets' version codes and signing identity in sync.

1. Read the current app version, Android version code, and latest verified APK. Increase the app version by 0.01 and the Android version code by one. Reuse the same version when retrying an interrupted publish.
2. Export the current project from a clean snapshot as `builds/android/IHaveAMarmota-<version>.apk` with the existing package ID and release signer. Verify the version, signer, archive, and changed game content against the previous release. Run Android checks when a test device is available and report the coverage.
3. Verify the connected Drive account is the intended one. Upload to private My Drive and read back the filename, size, and owner-only permissions. Return the verified download link and record the check in [project progress](PROJECT_PROGRESS.md).

The [Android preset](../export_presets.cfg) uses the Godot 4.7.2 templates and package ID `com.sinproject.ihaveamarmota`. The Closed testing snapshot includes `arm64-v8a` and `x86_64`, minimum API 24 and target API 36. The portrait base preset disables backup. Recovery builds enable only the recovery file as described below. Check the latest signed build in [project progress](PROJECT_PROGRESS.md). Use the touch, safe-area and lifecycle checks in the [development workflow](WORKFLOW.md). [Godot 4.7.2 downloads](https://godotengine.org/download/archive/4.7.2-stable/), [Android export setup](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_android.html)

This Windows host has Temurin JDK 17.0.21.1, Android SDK Build-Tools 36.0.0, and the 4.7.2 Android templates. The export profile lives under `%LOCALAPPDATA%/MarmotaToolchain/godot-profile`. Set `APPDATA` to that profile for the isolated Godot console invocation. Write APKs to `builds/android/`, which Git ignores. Verify the debug APK with the SDK's `apksigner verify` before installation. Use `adb` with an explicit device target when both a handset and an emulator are connected.

For private distribution, use `--export-release` with the same dedicated Marmota signing identity on each update. The keystore and Windows-user-protected password live outside the project under `%LOCALAPPDATA%/MarmotaToolchain/release-signing`. Pass the credentials through Godot's `GODOT_ANDROID_KEYSTORE_RELEASE_*` environment variables for the export process only. Verify v2/v3 signatures, package metadata, offline startup and save resume on the exact APK. Android requires a matching signing certificate for in-place updates. The prior debug installs use a different certificate. [Android signing](https://developer.android.com/studio/publish/app-signing)

Run `python tools/verify_image_budget.py` from the project before exporting. Export from a clean copy containing only `game`, `assets`, `project.godot`, `icon.svg` and `export_presets.cfg`. Keep all QA profiles, fixture saves and output outside that copy. Before sharing, open the APK archive and confirm it includes only the application resources and Android package content. Check for signing files, test profiles, save files and test scripts explicitly.

While live ads are on hold, run `python tools/verify_admob_apk.py disabled <apk> <sdk-build-tools/aapt2.exe>` on each private APK. Demo ads use the [standalone test package](GOOGLE_PLAY_AND_ADMOB.md#standalone-android-demo).

For the [reinstall recovery build](LEADERBOARD_SHEETS.md#reinstall-recovery), run `python tools/prepare_android_recovery.py <snapshot> <matching-godot-templates.tpz>` before export. It installs the matching Gradle template into the disposable snapshot, keeps minimum API 24, compresses native libraries, and enables encrypted cloud backup and device transfer with an allowlist for the recovery file. Keep normal presets backup-disabled. Check the packaged Android manifest and both backup rule XML resources before delivering an enabled build. Verify APK signature v2/v3 and use the existing release signer with Android Build-Tools `apksigner` if the Gradle export needs signature finalization. [Android backup rules](https://developer.android.com/identity/data/autobackup)

Android Swappy frame pacing is disabled for both debug and release after the release APK reproduced a Vulkan presentation error on the emulator. The Mobile Vulkan renderer stays in use. The rebuilt APK displayed correctly and resumed play offline. Verify frame timing on a handset. [Godot issue](https://github.com/godotengine/godot/issues/121035), [upstream fix](https://github.com/godotengine/godot/pull/121701)

### Play DEX optimization

Run `python tools/prepare_android_dex_optimization.py <snapshot>` after preparing the Godot 4.7.2 Gradle template with `prepare_android_recovery.py` for a Play AAB. This enables R8 and Android resource shrinking for release builds. The keep rules preserve the names Godot can reference through JNI. Recheck the rules with any engine or Android plugin update.

Compare uncompressed `base/dex/*.dex` bytes, total AAB bytes and the embedded R8 mapping with the previous bundle. Verify the upload certificate, package, backup resources, 16 KB compatibility and the intended ads configuration. Upgrade from the previous version on a disposable device profile and verify startup, save resume and Android integrations used by that build. Read the Play optimization metrics after its bundle processing completes. Local byte reduction and mapping counts are not Play scores.

1. Read [Nodes and scenes](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/nodes_and_scenes.html), [First 2D game](https://docs.godotengine.org/en/4.7/getting_started/first_2d_game/index.html), [GDScript reference](https://docs.godotengine.org/en/4.7/tutorials/scripting/gdscript/gdscript_basics.html), and [Using signals](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/signals.html). Reuse the scene and signal patterns in a scratch project.
2. Review [Control anchors](https://docs.godotengine.org/en/4.7/tutorials/ui/size_and_anchors.html), [Multiple resolutions](https://docs.godotengine.org/en/4.7/tutorials/rendering/multiple_resolutions.html), [touch events](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html), [DisplayServer safe area](https://docs.godotengine.org/en/4.7/classes/class_displayserver.html#class-displayserver-method-get-display-safe-area), and [TileMapLayer usage](https://docs.godotengine.org/en/4.7/tutorials/2d/using_tilemaps.html).
3. Review [importing translations](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/importing_translations.html), [internationalization](https://docs.godotengine.org/en/4.7/tutorials/i18n/internationalizing_games.html), [saving](https://docs.godotengine.org/en/4.7/tutorials/io/saving_games.html) and the [command-line manual](https://docs.godotengine.org/en/4.7/tutorials/editor/command_line_tutorial.html).
4. Use matching engine export templates. For [Android](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_android.html), verify the documented JDK/SDK, app ID and real-device debug APK before a release AAB. For [iOS](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_ios.html), arrange a macOS/Xcode build and a device/signing check if selected. Verify current storefront target API and release policies before shipping.
