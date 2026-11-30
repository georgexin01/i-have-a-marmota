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

## Study and ship

The [Android preset](../export_presets.cfg) uses the 64-bit debug templates and provisional package ID `com.georgexin01.ihaveamarmota`. Install the Godot 4.7.2 templates and configure the Java and Android SDK paths locally. A debug export should be followed by installation on a real phone and the touch, safe-area and lifecycle checks in the [development workflow](WORKFLOW.md). [Godot 4.7.2 downloads](https://godotengine.org/download/archive/4.7.2-stable/), [Android export setup](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_android.html)

This Windows host has Temurin JDK 17.0.21.1, Android SDK Build-Tools 36.0.0, and the 4.7.2 Android templates. The export profile lives under `%LOCALAPPDATA%/MarmotaToolchain/godot-profile`. Set `APPDATA` to that profile for the isolated Godot console invocation. Write APKs to `builds/android/`, which Git ignores. Verify the debug APK with the SDK's `apksigner verify` before installation. Use `adb` with an explicit device target when both a handset and an emulator are connected.

Debug builds disable Android Swappy frame pacing. Godot 4.7 can show a black screen in the Android emulator when Swappy is active. The project retains the Mobile Vulkan renderer and Android's release frame-pacing default. Record actual handset performance before shipping. [Godot issue](https://github.com/godotengine/godot/issues/121035), [upstream fix](https://github.com/godotengine/godot/pull/121701)

1. Read [Nodes and scenes](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/nodes_and_scenes.html), [First 2D game](https://docs.godotengine.org/en/4.7/getting_started/first_2d_game/index.html), [GDScript reference](https://docs.godotengine.org/en/4.7/tutorials/scripting/gdscript/gdscript_basics.html), and [Using signals](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/signals.html). Reuse the scene and signal patterns in a scratch project.
2. Review [Control anchors](https://docs.godotengine.org/en/4.7/tutorials/ui/size_and_anchors.html), [Multiple resolutions](https://docs.godotengine.org/en/4.7/tutorials/rendering/multiple_resolutions.html), [touch events](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html), [DisplayServer safe area](https://docs.godotengine.org/en/4.7/classes/class_displayserver.html#class-displayserver-method-get-display-safe-area), and [TileMapLayer usage](https://docs.godotengine.org/en/4.7/tutorials/2d/using_tilemaps.html).
3. Review [importing translations](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/importing_translations.html), [internationalization](https://docs.godotengine.org/en/4.7/tutorials/i18n/internationalizing_games.html), [saving](https://docs.godotengine.org/en/4.7/tutorials/io/saving_games.html) and the [command-line manual](https://docs.godotengine.org/en/4.7/tutorials/editor/command_line_tutorial.html).
4. Use matching engine export templates. For [Android](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_android.html), verify the documented JDK/SDK, app ID and real-device debug APK before a release AAB. For [iOS](https://docs.godotengine.org/en/4.7/tutorials/export/exporting_for_ios.html), arrange a macOS/Xcode build and a device/signing check if selected. Verify current storefront target API and release policies before shipping.
