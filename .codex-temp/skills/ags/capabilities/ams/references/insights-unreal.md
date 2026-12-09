---
last-verified: 2026-11-27
see-also:
- '[insights.md](insights.md)'
- '[insights-unity.md](insights-unity.md)'
- '[insights-memory.md](../insights-memory.md)'
- '[insights-build-size.md](../insights-build-size.md)'
- '[insights-capture-setup.md](../insights-capture-setup.md)'
---

# AMS Insights on Unreal Engine

Read this when a capture or server image reports `engine: "unreal"`. It maps the engine-neutral steps of the AMS
Insights capabilities to Unreal terms, files and settings. AMS Insights analyses Unreal captures and server images in
full.

## Captures

- A capture is an Unreal Insights trace (`.utrace`) that the CaptureSDK writes when a trigger fires.
- **Memory tags** are Unreal LLM tags, grouped by tracker: `Default` (engine and game tags such as `EngineMisc`,
  `Textures`, `Meshes`) and `Platform` (allocator-level tags such as `FMalloc`, `Untracked`). The same memory can show
  in both trackers: do not add them together.
- LLM totals, such as a tracker's `Total`, count virtual memory. They are not comparable with the memory budget, which
  applies to `capture_trigger.metric` (for example `UsedPhysical`).
- **The capture's own cost:** the `TraceLog` tag (the trace buffers, including the trace tail set by `-tracetailmb`),
  the `LLMOverhead` tag, and the hitch of writing the snapshot. Note them before blaming the game.
- **Triggers after a capture:** one cooldown (`-CaptureCooldown`, default 300 s) is shared by every trigger. The budget
  trigger fires again only after memory drops below the budget times `-CaptureRearm` (default 0.90); the growth and
  stall triggers keep watching on their own. A budget below startup memory therefore fires once and never again, while
  stall and growth still fire after the cooldown.
- **Timers** are Unreal CPU scopes. Their `file` is the path on the machine that built the server: map it to the
  project by the longest end of the path that exists there, usually the part after `Source/`.
- **Asset loads:** narrow by Unreal class, for example `Texture2D` when the `Textures` tag grew, or `StaticMesh` when
  `Meshes` grew.
- A Shipping build cannot record memory tags or traces. A capture with no memory tags has the `no_llm` warning; its
  `recapture` gives the flags to add.

## Server images

- **Containers** are IoStore (`.utoc`/`.ucas`) and legacy `.pak` files.
- **Mount points:** `/Game` is the project's content, `/Engine` the engine's, and a plugin's content has its own mount
  point (for example `/NNEDenoiser`).
- **Classes** are Unreal asset classes (`Texture2D`, `SoundWave`, `StaticMesh`, …). A dedicated server draws nothing
  and plays no sound, so large texture, audio, UI and plugin shares are the first suspects.

### The project settings that include content

| Finding | Where to look |
|---|---|
| A plugin's mount point | The `.uproject` plugin list, and the plugin's `.uplugin` (`TargetAllowList`, `PlatformAllowList`) |
| A folder that is always cooked or never cooked | `Config/DefaultGame.ini`: `DirectoriesToAlwaysCook`, `DirectoriesToNeverCook`, `MapsToCook` |
| Loose files staged into the server | `Config/DefaultGame.ini`: `DirectoriesToAlwaysStageAsUFS…` and `DirectoriesToAlwaysStageAsNonUFS…` (the `…Server` variants apply to server builds only) |
| A program or module in the server | The server target, `*Server.Target.cs` |

Examples of fixes: disable a plugin for the server target, stop staging a folder for the server, or leave out a
client-only program.

## Capture setup

- `capture-guidance` takes `engine: "unreal"`. Its flags include the trace channels, `-llm` and `-tracetailmb`.
  `-CaptureDir` must stay `${artifact_path}`, because AMS collects only the files written there.
- Readiness for Unreal checks that the CaptureSDK is in the server binary, that the build is not Shipping, and that the
  binary is Linux x86_64.
