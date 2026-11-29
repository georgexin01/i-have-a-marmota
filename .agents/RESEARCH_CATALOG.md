# Research catalog

Snapshot from the GitHub repository API on 2026-11-29. Stars show popularity of the whole repository. Compatibility and quality still need a scoped check. Release versions and usage rights should be refreshed at adoption. See the [official Godot 4.7.2 archive](https://godotengine.org/download/archive/4.7.2-stable/) and the versioned learning sequence in the [runbook](GODOT_RUNBOOK.md).

| Source | Snapshot and rights | Use |
|---|---|---|
| [Awesome GameDev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/c6ca6c41c839b68319ffc08430b99ab768debc32/skills/godot) | 12,231 stars, Apache-2.0 | Strongest popularity signal for agent skills. Start with nodes/scenes, GDScript, resources, Control UI, headless testing and export. Read only the relevant skill and inspect its relative references before downloading or installing |
| [EL4CTEO Godot Skills](https://github.com/EL4CTEO/godot-skills/tree/ff0fe6fcd2482e8d3ffd4fdc5b3e5a7ba676b132/skills) | 54 stars, MIT, advertises 4.7.2 | Version specific cross-check for 2D, architecture, mobile/web, input, testing/debug and game feel. Verify APIs and local command flags directly |
| [hbilal9 Godot AI Skills](https://github.com/hbilal9/godot-ai-skills/tree/4770a8baf392bbf0437536e23e3701f66f659d7c/skills) | 5 stars, MIT, describes a 4.6 scaffold | Optional UI, direction, asset and QA prompts. Review any referenced generator, credentials, cost and code separately. Keep the existing project scaffold |
| [Official Godot demo projects](https://github.com/godotengine/godot-demo-projects/tree/281a99f02178db944bcddef39aa694e3bfbe354a) | 9,854 stars, MIT repository license | Open relevant 2D, GUI and input examples separately. Match tag/branch and inspect asset notices before reuse |
| [GDQuest Learn GDScript](https://github.com/GDQuest/learn-gdscript/tree/7331b86145ac986522098656e2de9867225db43a) | 2,831 stars, MIT code and CC BY 4.0 art | Free browser-based language practice. Reuse code or art only under its own terms |
| [gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4/tree/2e4c574fa5fc989396e3e6444dfaeeb04c1a3d9d) | 1,322 stars, MIT | Optional GDScript and scene tests after a pure rules layer exists. Confirm Godot 4.7 compatibility and CI contract against the chosen release |
| [Godot MCP by Coding Solo](https://github.com/Coding-Solo/godot-mcp/tree/1209744fad78f3998f98c7394fd0f6ef50da5281) | 6,813 stars, MIT | Optional agent-to-engine bridge. It documents editor launch, project run and debug output. Test actual advertised methods on a disposable project before relying on them |

## How to adopt

- The [local Marmota skill](skills/marmota-godot-2d/SKILL.md) and native CLI are ready as the entry route. A pinned upstream page provides a reference the agent can open on demand. A skills repository, an editor add-on and an MCP server are different integrations.
- To download for review, use the selected repository's archive at its pinned commit or a shallow checkout of a reviewed release in a scratch directory. Check the exact license and notices, all linked files, scripts and dependency/network behavior. For an approved reusable skill, copy only that reviewed folder and its needed references into project `.agents/skills`, retain notices, check for name collisions, and validate discovery/behavior. Prefer project scope over a catch-all global install. The projects above were researched and are adoption candidates.
- For supporting art, [Kenney](https://kenney.nl/support) documents CC0 for its asset pages. Check the intended pack, such as [UI Pack](https://kenney.nl/assets/ui-pack), before downloading. [Poly Haven](https://polyhaven.com/license) is a CC0 source of textures and optional Blender props. For the mascot and signature tile faces, use the original generation briefs in the [art pipeline](ART_PIPELINE.md).

## Reviewed patterns for the first playable

These four skills were retrieved and reviewed at the pinned commits. The project can apply the adaptations below while keeping its runtime dependency free.

| Upstream skill | Apply in Marmota |
|---|---|
| [Nodes and scenes](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/c6ca6c41c839b68319ffc08430b99ab768debc32/skills/godot/godot-nodes-scenes/SKILL.md) | Give the board one reusable `PackedScene` for tile views. Initialize each with tile ID and appearance before adding it to the tree if its `_ready()` needs that data. Verify a restart recreates one view per remaining tile |
| [Control UI](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/c6ca6c41c839b68319ffc08430b99ab768debc32/skills/godot/godot-ui-control/SKILL.md) | Anchor the overall layout and let containers size the header and tray. Give the board its own coordinate space to preserve overlap geometry. Confirm a long localized label leaves the tray usable |
| [Touch and input](https://github.com/EL4CTEO/godot-skills/blob/ff0fe6fcd2482e8d3ffd4fdc5b3e5a7ba676b132/skills/godot-input/SKILL.md) | Route board events only after the HUD has had a chance to handle them. If using `_unhandled_input()`, verify the board surface allows events through and a popup consumes them. Map mouse and touch to one selection path |
| [Headless GDScript checks](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/c6ca6c41c839b68319ffc08430b99ab768debc32/skills/godot/godot-gdscript-headless-testing/SKILL.md) | Use a `SceneTree` runner for deterministic solution and loss replays once the rules exist. Return a nonzero exit code on failure and require an explicit completion marker. A frame timeout without the marker leaves the replay unverified |

## Next GitHub references to use

| Gap | Verified repository target | Decision |
|---|---|---|
| Portrait sizing and touch | Official 4.7 demos for [multiple resolutions](https://github.com/godotengine/godot-demo-projects/tree/4.7-6ad6167/gui/multiple_resolutions) and [multitouch input](https://github.com/godotengine/godot-demo-projects/tree/4.7-6ad6167/mobile/multitouch_view) | Run separate demos when building the layout and touch path, then check Marmota on a handset |
| Language layout | Official 4.7 [pseudolocalization demo](https://github.com/godotengine/godot-demo-projects/tree/4.7-6ad6167/gui/pseudolocalization) | Use to study longer strings, then check English and Simplified Chinese with real fonts and translations |
| Automated replay growth | [gdUnit4 v6.2.3](https://github.com/godot-gdunit-labs/gdUnit4/releases/tag/v6.2.3) and its [GitHub Action](https://github.com/godot-gdunit-labs/gdUnit4-action) | Start with the native headless runner. If a framework becomes useful, verify the pinned release in a scratch copy with the installed Godot build before migration. GitHub CI belongs after the project has its own Git setup |
| Optional WeChat build | [Godot Mini Game v0.3.3](https://github.com/AnranS/godot_for_minigame/releases/tag/v0.3.3), MIT. Upstream advertises a matching 4.7.2 template | Test this separately if WeChat is selected. Project export and device support remain unverified |
