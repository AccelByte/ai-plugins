---
last-verified: 2026-12-09
sources:
- https://docs.accelbyte.io/gaming-services/getting-started/setup-game-sdk/unreal-crash-reporting/
- https://github.com/AccelByte/accelbyte-unreal-crash-reporter
- https://github.com/AccelByte/accelbyte-unity-crash-reporter
see-also:
- '[router.md](router.md)'
- '[investigate.md](investigate.md)'
---

# Set Up the AGS Crash Reporter in a Game

Pick the section for the project's engine. Change only the lines named here, and never print secrets found in the SDK configuration.

## Unreal Engine

### What it is and what it supports

The AGS Crash Reporter is a separate Unreal plugin named `AccelByteCrashReporter`. It points Unreal's own Crash Report Client at AGS. It supports Windows (Win64) on Unreal Engine 5.7 and 5.8. Do not promise another platform or engine version.

The [AGS docs page for Unreal crash reporting](https://docs.accelbyte.io/gaming-services/getting-started/setup-game-sdk/unreal-crash-reporting/) has more detail.

### Prerequisites

- The AGS Unreal SDK plugin, `AccelByteUe4Sdk`, installed and configured.
- `Namespace`, `ClientId` and `BaseUrl` in `[/Script/AccelByteUe4Sdk.AccelByteSettings]` of `Config/DefaultEngine.ini`. The plugin reads them only from this section, not from per-environment sections, and only at start.
- `ProjectID` in `[/Script/EngineSettings.GeneralProjectSettings]` of `Config/DefaultGame.ini`.

Put the `BaseUrl` value in double quotes. Without quotes Unreal reads `//` as the start of a comment and only `https:` is left. Use the base URL of the studio's own AGS environment, the same one the SDK uses, never a host copied from an example.

```ini
[/Script/AccelByteUe4Sdk.AccelByteSettings]
Namespace=<namespace>
ClientId=<client_id>
BaseUrl="https://<your-base-url>"
```

### Get and install the plugin

The plugin is released in the public repository `AccelByte/accelbyte-unreal-crash-reporter`. Use the latest release unless the studio needs a specific version.

1. Close the Unreal Editor.
2. Download `AccelByteCrashReporter-Windows-<version>.zip` (for example `AccelByteCrashReporter-Windows-3.1.0.zip`) from the [AGS crash reporter releases for Unreal](https://github.com/AccelByte/accelbyte-unreal-crash-reporter/releases), or clone the repository at that release's tag.
3. Put the plugin in the project's `Plugins/AccelByteCrashReporter/` folder, next to `Plugins/AccelByteUe4Sdk`.
4. Build and open the project as usual. The plugin is on by default.

### Turn on crash reporting

In `Config/DefaultEngine.ini`:

```ini
[/Script/AccelByteCrashReporter.AccelByteCrashReporterSettings]
bEnableAdt=True
```

Restart the Unreal Editor. Under **Edit > Project Settings > Plugins > AGS Crash Reporter**:

- **From AccelByte Client Config** shows **Namespace**, **Client Id** and **Base Url**, read-only. Check that they are the AGS values.
- **Enable ADT** is on, and **Enable Crash Reporter** (on by default) is on.

Restart the editor after every change on this page.

### Version ID and Build ID

Both are optional free text that tells releases apart on sessions and crashes. The settings page stores them as `AdtVersion` and `AdtBuild` in the same section, so a build machine can write them before it packages:

```ini
[/Script/AccelByteCrashReporter.AccelByteCrashReporterSettings]
bEnableAdt=True
AdtVersion=1.4.0
AdtBuild=5521
```

If `Config/AccelByteCrashReporter.ini` sets `GameVersionID` or `BuildID` in its `[AccelByteCrashReporterSettings]` section, those values win.

### Package the game

1. Check that `bEnableAdt=True` is in `Config/DefaultEngine.ini`. A package made while it is off has no crash reporter library.
2. In a project without ADT, start the Unreal Editor once, so the plugin writes a `DataRouterUrl` line under `[CrashReportClient]`. Cooking and packaging do not write it.
3. Turn on **Include Crash Reporter** (**Project Settings > Packaging**, advanced settings), or set it in `Config/DefaultGame.ini`. Without it the packaged game has no Crash Report Client and sends no crashes.

```ini
[/Script/UnrealEd.ProjectPackagingSettings]
IncludeCrashReporter=True
```

4. If a build machine takes the project from source control, commit the crash reporter section and the `DataRouterUrl` line of `Config/DefaultEngine.ini`, and the `IncludeCrashReporter=True` line.

### If the game also uses ADT

Remove nothing: keep the `BlackBoxSDK` plugin, `Config/BlackBox.ini` and its `DataRouterUrl` line. ADT keeps its crash URL. At the next start of the game or the editor, the AGS Crash Reporter sends AGS its own copy of each crash from `Saved/Crashes`:

- only crashes from a run where the AGS Crash Reporter was on and had a session,
- only crashes up to 30 days old,
- at most 5 copies per start, newest first, one copy per crash.

So AGS gets the crash only after the player starts the game again. The log shows `AGS copy of crash <folder>: <state> (HTTP <code>)`, where the state is `sent`, `pending` (tried again at a later start) or `dropped`. `dropped` with `(HTTP 0)` is normal and needs no action.

### Check the setup from the log

Ask the user to filter **Window > Output Log** by `LogAccelByteCrashReporter`, or read the log file they point you to.

- The `Enable ADT` line ends with `TRUE`.
- Without ADT: `Config/DefaultEngine.ini` has the `DataRouterUrl` line under `[CrashReportClient]`, and the log has neither `DataRouterUrl already points at` nor `is the studio's own; leaving it`. Either means Unreal crashes go to another URL and AGS gets only the copy at the next start.
- With ADT: the log has `ADT v1 (BlackBoxSDK) is enabled: the Crash Report Client keeps its URL; AGS gets a copy of each crash at the next start`.
- The log has no `Skip Session in Editor is on`. If it does, the editor sends nothing to AGS.

| Log message | What to do |
|---|---|
| `Cannot run SDK, Missing ProjectID ...` | Add `ProjectID` to `Config/DefaultGame.ini`. |
| `Namespace not set` or `BaseUrl not set in the AccelByte SDK settings` | Set the value in the AccelByte settings section of `Config/DefaultEngine.ini`. |
| `Crash Report Client not pointed at ADT: base URL, namespace or client ID is missing` | Set all three values, then restart the editor. |
| `Could not write the Crash Report Client DataRouterUrl to <path> (read-only?)` | Make the file writable, then restart the editor. |
| `ADT is off: the module does not start` | Set `bEnableAdt=True`. |
| `Can't find AccelByteCrashReporter DLL at (<path>). ADT stays off.` | Turn on **Enable ADT**, then package the game again. |
| `AccelByteCrashReporter Setting to override AccelByteCrashReporter is exist. ...` | Remove the `Enable` line of `Config/AccelByteCrashReporter.ini`, which wins over the setting. |
| `AGS Crash Reporter configuration is invalid` | Fix the values named by the other `LogAccelByteCrashReporter` lines. |
| `Cannot create a new session [<code>]` | Check `ClientId` and `Namespace`. No crash arrives without a session. |
| `The core library at (<path>) is missing` | Install the plugin again. |

## Unity

The package is `com.accelbyte.crashreporter`, from the public [AGS crash reporter repository for Unity](https://github.com/AccelByte/accelbyte-unity-crash-reporter). The platforms covered here are Windows (x86_64) and Android (arm64-v8a). It needs Unity 2021.3 or later and the AGS Unity SDK, `com.accelbyte.unitysdk`; without the SDK it stays off.

Add it with the Unity Package Manager, in one of these ways:

- Git URL: in **Window > Package Manager**, click **+ > Add package from git URL...** and enter `https://github.com/AccelByte/accelbyte-unity-crash-reporter.git#<version>`, for example `#3.1.0`.
- Zip: download `AccelByteCrashReporter-Unity-<version>.zip` from the release the studio wants and extract it. In **Window > Package Manager**, click **+ > Add package from disk...** and pick `com.accelbyte.crashreporter/package.json`.

Then configure and build:

1. Set Namespace, Client Id and Base Url for each **Environment** with **AccelByte > Edit Client Settings**. The crash reporter reads them from the SDK configuration.
2. Open **AccelByte > Edit Crash Reporter Settings** and turn on **Enable ADT** (off by default).
3. Optionally enter **Version ID** and **Build ID**.
4. Press **Save**. The settings are stored in `Assets/Resources/AccelByteCrashReporterConfig.json`.
5. For Windows, build with Windows as the active platform (in batch mode, pass `-buildTarget Win64`). Windows 64-bit client builds with **Enable ADT** on get the files in `<Game>_Data/StreamingAssets/AccelByteCrashReporter/`. Dedicated server builds get none.
6. For Android, build with Android as the active platform (in batch mode, pass `-buildTarget Android`): the step that keeps the Java crash handler exists only then. The package's native libraries are set up for arm64-v8a only. Android builds with **Enable ADT** on get `AccelByteCrashReporter.ini` and `cacert.pem` in `StreamingAssets/AccelByteCrashReporter/` inside the app. The build writes them into `Assets/StreamingAssets` and removes the files it created afterwards; a file already there is used as is. It also adds a keep rule for `com.accelbyte.crashreporter` to the generated `proguard-unity.txt`, so a release build with minify (R8) on keeps the Java crash handler. The minimum Android API level, scripting backend and app permissions are not confirmed.

It does not start in a batch-mode editor, in Play Mode while **Skip Session in Editor** is on, or when crash reporting is turned off for the namespace in the Admin Portal. Its log tag is `AccelByteCrashReporter`.

## Monthly crash limit

By default AGS stores up to 1,000 crashes per studio each UTC calendar month. Above the limit it refuses each crash with HTTP 429 until 00:00 UTC on the first day of the next month. Unreal's Crash Report Client does not send a refused crash again; in a game that also uses ADT, the AGS copy tries again at a later start, within the 30 days. To read this month's count, see `investigate.md`.

## Data the crash reporter sends

Tell the studio to cover this in the game's privacy notice. This list is for the Unreal plugin.

- At every start while it is on, a session record: device ID, computer name, CPU name, Windows user name, Version ID and Build ID.
- With each crash, the report Unreal writes: crash context (including computer name and Windows user name), the full game log, a minidump and DxDiag system information. The AGS copy leaves out a minidump larger than 50 MB.
