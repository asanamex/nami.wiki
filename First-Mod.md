# First Mod

Goal: you end with a mod that loads in the game and logs a tick line every ~2 seconds. You also learn the update loop.

You need zero Unity modding experience. You need basic C# and a command line.

## What you need first

| Need | How to check | Expected output |
|---|---|---|
| .NET 10 SDK (the template targets `net10.0`) | Run `dotnet --version` | A version number starting with `10.` |
| A game with Nami installed | The folder `<game>/nami/` exists (see [[Installation]]) | You see `<game>/nami/native/` and `<game>/nami/nami.log` after one boot |
| A text editor | Open any `.cs` file | You can edit and save |
| The Nami repo checked out (for the template source) | Folder `tools/templates/nami-mod/` exists | You see `Plugin.cs`, `NamiMod.csproj`, `TideExample.cs` |

UNVERIFIED: the exact NuGet feed that hosts `Nami.Sdk` and `Nami.Tide` version `1.0.0`. If restore fails, ask in [[Troubleshooting]] instead of guessing a feed URL.

## Step 1: Install the project template

1. Open a command line in the Nami repo root.
2. Run:
   ```bat
   dotnet new install tools\templates\nami-mod
   ```
3. Expected output: a success line naming the `nami-mod` template (exact wording varies by SDK version, so any "installed" or "success" line counts). UNVERIFIED: exact success text.
4. If it fails: check you are in the repo root and the `tools/templates/nami-mod/.template.config/template.json` file exists.

## Step 2: Scaffold your mod

1. Go to the folder where you keep projects:
   ```bat
   cd C:\MyMods
   ```
2. Run (pick your own id and name):
   ```bat
   dotnet new nami-mod -n MyFirstMod --PluginId com.example.myfirstmod --PluginName "My First Mod"
   ```
3. Expected output: a new folder `MyFirstMod/` with these files:

   | File | What it is |
   |---|---|
   | `MyFirstMod.csproj` | Project file. Targets `net10.0`. References `Nami.Sdk` and `Nami.Tide`. |
   | `Plugin.cs` | Your mod entry point. Edit this. |
   | `TideExample.cs` | Optional commented example of calling into the game. Safe to delete. |

Template options (from `tools/templates/nami-mod/.template.config/template.json`):

| Option | Default | What it does |
|---|---|---|
| `--PluginId` | `com.example.mymod` | Replaces `PLUGIN_ID` in `Plugin.cs`. Use reverse-DNS style. |
| `--PluginName` | `My Nami Mod` | Replaces `PLUGIN_NAME` in `Plugin.cs`. Display name. |
| `--NamiVersion` | `1.0.0` | Replaces `NAMI_VERSION` in the two `PackageReference` lines. |
| `--UseTide false` | `true` | Leaves out `TideExample.cs`. The `Nami.Tide` package reference stays. |

## Step 3: Read your project file

Open `MyFirstMod.csproj` (source: `tools/templates/nami-mod/NamiMod.csproj`). It looks like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>latest</LangVersion>
    <RootNamespace>MyFirstMod</RootNamespace>
    <AssemblyName>MyFirstMod</AssemblyName>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Nami.Sdk" Version="1.0.0" />
    <PackageReference Include="Nami.Tide" Version="1.0.0" />
  </ItemGroup>
</Project>
```

| Line | Meaning for a junior |
|---|---|
| `TargetFramework net10.0` | Your DLL must target .NET 10. Do not change this. |
| `Nullable enable`, `ImplicitUsings enable` | Standard C# quality of life. Leave on. |
| `RootNamespace`, `AssemblyName` | Set from your project name by the template. |
| `CopyLocalLockFileAssemblies true` | Copies needed DLLs next to your mod so you can drop it straight into `nami/mods`. Leave on. |
| `PackageReference Nami.Sdk` | The mod API: base class, attributes, logging, config, profiler. Always needed. |
| `PackageReference Nami.Tide` | The game bridge. Needed only if you call into the game. See [[Tide-Guide]]. |

## Step 4: Read Plugin.cs line by line

Open `Plugin.cs` (source: `tools/templates/nami-mod/Plugin.cs`). Yours looks like this after scaffolding (id and name filled in):

```csharp
using Nami.Sdk;

namespace MyFirstMod;

[NamiPlugin]
[PluginInfo("com.example.myfirstmod", "My First Mod", "0.1.0", Description = "A Nami mod.")]
public sealed class MyMod : NamiPlugin
{
    private int _ticks;

    public override void OnLoad()
    {
        Context.Log.Info($"My First Mod loaded on .NET {Environment.Version}");
    }

    public override void OnUpdate()
    {
        // Log every ~2 seconds (120 ticks x 16 ms).
        if (++_ticks % 120 == 0)
        {
            Context.Log.Info($"My First Mod tick {_ticks}");
        }
    }
}
```

| Line | Meaning |
|---|---|
| `using Nami.Sdk;` | Brings in the mod API. |
| `public sealed class MyMod : NamiPlugin` | Your mod class. It must derive from `NamiPlugin` (source: `src/Nami.Sdk/NamiPlugin.cs`). |
| `[NamiPlugin]` | Marks this class as the entry point. Rules (source: `src/Nami.Sdk/NamiPluginAttribute.cs`): the class must be public, must derive from `NamiPlugin`, must have a public parameterless constructor. Exactly one per DLL. |
| `[PluginInfo(id, name, version)]` | Your mod identity (source: `src/Nami.Sdk/PluginInfoAttribute.cs`, `src/Nami.Sdk/PluginInfo.cs`). See the field table below. |
| `private int _ticks;` | Plain per-mod state. Each hot reload resets it (new instance). |
| `Context` | Runtime services handed to your mod (log, profiler, config, reload). Set by `Attach()` before `OnLoad`. Reading `Context` before `OnLoad` throws `InvalidOperationException` (source: `src/Nami.Sdk/NamiPlugin.cs`). |
| `OnLoad()` | Runs once when your mod loads. Put setup here. |
| `OnUpdate()` | Runs every tick while your mod is active. Put per-frame work here. |
| `Context.Log.Info(...)` | Writes one line to the Nami log tagged with your mod id. |

`[PluginInfo]` fields (source: `src/Nami.Sdk/PluginInfoAttribute.cs`):

| Field | Required | Rules |
|---|---|---|
| `Id` (1st) | Yes | Stable unique id. Reverse-DNS style, example: `com.example.myfirstmod`. Never change it after release. |
| `Name` (2nd) | Yes | Display name shown in logs and `nami list`. |
| `Version` (3rd) | Yes | SemVer string, example: `0.1.0`. |
| `Description = ...` | No | One line shown in `nami list`. |
| `Authors = ...` | No | Comma separated names. |

## Step 5: Learn the lifecycle order

The chainloader (source: `src/Nami.Core/Chainloader.cs`) drives every mod through the same order:

| Order | Call | When | What you do there |
|---|---|---|---|
| 1 | `Attach(context)` | Right after construction. Internal, not yours. | Nothing. This is when `Context` becomes valid. |
| 2 | `OnLoad()` | Once per generation, after dependencies load. | Setup: read config, restore `Context.State`, log a hello line. |
| 3 | `OnUpdate()` | Every tick while the generation is `Running`. Typically ~16 ms apart (host driven). | Small per-tick work. Return fast. |
| 4 | `OnUnload()` | Exactly once per retired generation, after in-flight executions drain — never while a callback is inside your mod. Triggers: game exit, hot reload, delete, quarantine. | Cleanup of anything you did not hand to `Context`. Runs even when quarantine fires. |

Rules that bite juniors:

1. `OnLoad` throwing does not crash the game. That generation is marked `Failed` and never serves; at boot a failed record is kept for diagnostics, on reload the previous generation keeps serving. The error goes to the log.
2. `OnUpdate` throwing does not crash the game either. The miss is counted. After 5 consecutive throws (default `quarantineThreshold`, source: `src/Nami.Core/Configuration/NamiConfig.cs`), Nami quarantines that generation: new executions stop, `OnUnload` runs after the drain, the game keeps running. Quarantine never reactivates the previous generation — recovery is a new validated reload.
3. Keep `OnUnload` simple. It runs on the teardown path where scheduling new work (`Track`, `OnCleanup`, `Subscribe`, `RequestReload`) is rejected.
4. A new hot-reload generation means a brand new instance. Plain fields reset. To carry state across reloads, use `Context.State` (host-owned JSON per mod id) plus `MigrateState(fromVersion, json)` for schema bumps — the candidate migrates against a read-only snapshot and it commits only with the generation. Returning `false` from `OnValidate()` rejects the candidate before anything publishes.
5. Own your resources: hand disposables to `Context.Own(...)`, background work to `Context.Track(task)` (combine the body with `Context.Lifetime` so retirement can cooperatively stop it), cleanup callbacks to `Context.OnCleanup(...)`, event wiring to `Context.Subscribe(add, remove, handler)`. Retirement disposes in order with a budget and reports survivors in `status.json`. A bare `new Timer()` you never hand over is untracked — Nami reports retention symptoms but guarantees nothing for it.

## Step 6: Declare dependencies (only if you need them)

Skip this step on your first mod. Come back when two mods must load together.

```csharp
[PluginDependency("other.mod.id", MinimumVersion = "1.2.0")]
[PluginIncompatibility("rival.mod.id")]
```

| Attribute | Repeatable | Meaning (sources: `src/Nami.Sdk/PluginDependencyAttribute.cs`, `src/Nami.Sdk/PluginIncompatibilityAttribute.cs`) |
|---|---|---|
| `[PluginDependency(id)]` | Yes (one per line) | The other mod loads first and its `OnLoad` runs before yours. `MinimumVersion` is optional. When set, it is a numeric SemVer compare. When absent, any version is accepted. |
| `[PluginIncompatibility(id)]` | Yes (one per line) | The two mods must not run together. If both are present, one is skipped with a warning at load time. |

## Step 7: Log so you can see yourself

`Context.Log` (sources: `src/Nami.Sdk/IPluginContext.cs`, `src/Nami.Core/Chainloader.cs` `PluginContext` class) writes to the Nami log tagged with your mod id.

| Method | When to use it |
|---|---|
| `Context.Log.Info(msg)` | Normal events: loaded, tick, reloaded. Start here. |
| `Context.Log.Warn(msg)` | Something looks wrong but the mod continues. |
| `Context.Log.Error(msg)` | Something failed. |
| `Context.Log.Debug(msg)` | Noisy detail. Visible only when `logLevel` is `Debug` or lower. See [[Configuration]]. |
| `Context.Log.Trace(msg)` | Very noisy detail. Same rule as `Debug`. |
| `Context.Log.Fatal(msg)` | Your mod cannot continue. |

Where the lines go: `<game>/nami/nami.log`. Each line carries your mod id. Minimum visible level defaults to `Info` (source: `src/Nami.Core/Configuration/NamiConfig.cs` `LogLevel = "Info"`).

## Step 8: Build, stage, run

There are two loops. Use loop A first. Loop B teaches what A does for you.

### Loop A: `nami run` (easiest)

1. Run from anywhere (pass your project file and the game folder):
   ```bat
   nami run C:\MyMods\MyFirstMod\MyFirstMod.csproj C:\Games\YourGame
   ```
   What it does (source: `src/Nami.Cli/Commands/RunCommand.cs`): builds your project with `dotnet build -c Release`, copies the built DLLs (skipping `Nami.*` framework files) into `<game>/nami/mods/`, then launches the game with Nami injected.
2. Expected output on the console:
   - A `building ...` line.
   - A `staged N assembly(ies) into ...\nami\mods` line.
   - A `launching ... with Nami...` line.
3. Expected output in `<game>/nami/nami.log`: a `Loaded com.example.myfirstmod 0.1.0 (MyFirstMod.dll)` line from source `chainloader`, then your `My First Mod loaded on .NET ...` line.
4. Play the game about 10 seconds. Expected output: `My First Mod tick 120`, then `tick 240`, and so on (120 ticks at ~16 ms is ~2 seconds).

### Loop B: manual DLL drop (what `nami run` automates)

1. Build Release yourself:
   ```bat
   dotnet build C:\MyMods\MyFirstMod\MyFirstMod.csproj -c Release
   ```
   Expected output: `Build succeeded.` plus the output path, normally `bin/Release/net10.0/`.
2. Copy `MyFirstMod.dll` (and any of your own dependency DLLs, but never `Nami.*.dll`) into the mods folder:
   - Simplest: `<game>/nami/mods/MyFirstMod.dll`
   - Also fine: `<game>/nami/mods/MyFirstMod/MyFirstMod.dll` (subfolders are discovered at boot AND watched for hot reload; source: `src/Nami.Core/Chainloader.cs` watcher uses `IncludeSubdirectories = true`)
3. Launch the game with Nami (see [[Installation]] Path B step 5, or Path A for the wizard).
4. Expected output: same `Loaded ...` and `tick ...` lines as loop A.

### Where files land

| Path | What lives there |
|---|---|
| `<game>/nami/mods/**/*.dll` | Your mod DLLs, top level or subfolders — all watched. This is the only folder you write to as a modder. |
| `<game>/nami/nami.log` | Chainloader lines (`Loaded`, `Unloaded`, `Hot reload:`, `Reloaded ... gen N -> gen M`, `Removed: ...`) plus your `Context.Log` lines. |
| `<game>/nami/nami.json` | Nami settings. You do not need to edit it for this page. See [[Configuration]]. |

## Step 9: The hot reload loop (edit without restarting)

Hot reload defaults (source: `src/Nami.Core/Configuration/NamiConfig.cs`): `hotReload.enabled = true`, `hotReload.autoWatch = true`, `hotReload.debounceMs = 500`.

1. Keep the game running.
2. Edit `Plugin.cs` (change the tick message, example: add `" v2"` to the string).
3. Rebuild in place:
   ```bat
   dotnet build C:\MyMods\MyFirstMod\MyFirstMod.csproj -c Release
   ```
   Then copy the fresh DLL over `<game>/nami/mods/MyFirstMod.dll`.
4. Wait about 1 second (500 ms debounce plus load time).
5. Expected output in `nami.log`:
   - `Hot reload: com.example.myfirstmod`
   - `Unloaded 'com.example.myfirstmod' (gen 1)` (your old generation's `OnUnload` ran)
   - `Reloaded 'com.example.myfirstmod' gen 1 -> gen 2` (your new generation's `OnLoad` ran, `_ticks` reset to 0; plain fields reset, `Context.State` JSON migrates)

Rules (source: `src/Nami.Core/Chainloader.cs` reload coordinator; status writer `src/Nami.Core/Chainloader.Status.cs`):

| Action | Result |
|---|---|
| Rebuild or overwrite a watched DLL | The candidate prepares privately while the old generation keeps serving. If it validates, one atomic publish swaps readers, the old generation drains, `OnUnload` runs once, and the load context unloads best-effort. If it fails, the old generation keeps serving and the failure lands in the log + `status.json` + `reload-history.json`. |
| Drop a brand new DLL into `nami/mods` | It is discovered and loaded. Look for `Discovered new plugin ...`. |
| Delete a DLL | The mod unloads. Look for `Removed: ...`. |
| Rebuild a mod others depend on | The mod plus every transitive dependent prepares, validates, and publishes in one transaction (init in dependency order, retire in reverse). A reload of D alone touches only D. |
| Build twice in under 500 ms | The two writes collapse into one reload. Rapid sequences supersede: the newest valid candidate wins (`superseded` in the log). |
| Reload from another machine / script | `nami reload <id> [--source <dll>]` writes `reload-requests/<id>.request`; the game picks it up the same way. `nami status` and `nami reload-history <id>` show the result. See [[CLI-Reference]]. |

A mod can ask for its own reload from code:

```csharp
public override void OnUpdate()
{
    if (somethingChangedOnDisk)
    {
        Context.RequestReload(); // returns true when the request was queued
    }
}
```

`RequestReload` (source: `src/Nami.Sdk/IPluginContext.cs`, `src/Nami.Core/Chainloader.cs`) queues the reload for the next safe point between ticks. It never interrupts a running `OnUpdate`. It returns `false` when your id is not loaded.

## Step 10: Self-check with the profiler

`Context.Profiler` (source: `src/Nami.Sdk/IModMetrics.cs`) is your own live timing snapshot. Reading it is cheap.

| Property | Meaning |
|---|---|
| `TickCount` | How many `OnUpdate` ticks are recorded. |
| `LastMs` | Last tick duration in ms. |
| `AvgMs` | Mean tick duration in ms. |
| `P95Ms` | 95th percentile in ms. `0` until enough samples exist. |
| `MaxMs` | Worst tick in ms. |
| `TideOpCount`, `TideOpAvgMs` | Game-bridge call count and mean latency (see [[Tide-Guide]]). `0` when you make no Tide calls. |
| `ToSummaryLine()` | Renders all of the above as one line. |

Add this guard to `OnUpdate` (from `docs/modding.md`):

```csharp
public override void OnUpdate()
{
    var m = Context.Profiler;
    if (m.TickCount > 0 && m.P95Ms > 8.0)
    {
        Context.Log.Warn($"slow frame budget: p95={m.P95Ms:F2}ms max={m.MaxMs:F2}ms");
    }
}
```

Expected output: silence when your mod is fast (a logging mod measures near 0 ms). If the warn line appears, your `OnUpdate` is doing too much per tick: do less per tick, cache work in `OnLoad`, or move game calls behind a timer.

Nami also logs every mod's summary line under the `profiler` source every 30 seconds by default (sources: `src/Nami.Core/Chainloader.cs` `MaybeLogProfilerSummary`, `src/Nami.Core/Configuration/NamiConfig.cs` `SummaryIntervalSeconds = 30.0`). Look for `mod 'com.example.myfirstmod' gen=2 ...` lines in `nami.log`.

## Done checklist

You are finished when all of these are true:

1. `nami.log` shows `Loaded com.example.myfirstmod`.
2. `nami.log` shows your `loaded on .NET` line.
3. `nami.log` shows `tick 120` (and growing) while the game runs.
4. After a rebuild, `nami.log` shows `gen 1 -> gen 2`.
5. You can point at `OnLoad`, `OnUpdate`, `OnUnload` in your `Plugin.cs` and say when each runs.

If any line is missing, go to [[Troubleshooting]] (mod does not load section) before changing code.

## Next pages

| Page | Why |
|---|---|
| [[Tide-Guide]] | Call into the game from your mod. |
| [[Wave-Guide]] | Patch game methods. |
| [[Configuration]] | `nami.json`, per-mod config via `Context.Config`, log levels, quarantine and profiler settings. |
| [[CLI-Reference]] | Full `nami run`, `list`, `doctor` reference. |
| [[Distribution]] | Share your mod as a DLL or `.nmod` package. |
| [[Troubleshooting]] | Mod does not load, reload loops, log reading. |
| [[FAQ]] | Bans, antivirus, updates, uninstall. |

## Sources checked

`tools/templates/nami-mod/Plugin.cs`, `tools/templates/nami-mod/NamiMod.csproj`, `tools/templates/nami-mod/TideExample.cs`, `tools/templates/nami-mod/.template.config/template.json`, `src/Nami.Sdk/NamiPlugin.cs`, `src/Nami.Sdk/NamiPluginAttribute.cs`, `src/Nami.Sdk/PluginInfoAttribute.cs`, `src/Nami.Sdk/PluginInfo.cs`, `src/Nami.Sdk/PluginDependencyAttribute.cs`, `src/Nami.Sdk/PluginIncompatibilityAttribute.cs`, `src/Nami.Sdk/IPluginContext.cs`, `src/Nami.Sdk/IModMetrics.cs`, `src/Nami.Sdk/IPluginConfig.cs`, `src/Nami.Core/Chainloader.cs`, `src/Nami.Core/Configuration/NamiConfig.cs`, `src/Nami.Core/Plugins/PluginDiscoverer.cs`, `src/Nami.Cli/Commands/RunCommand.cs`, `docs/modding.md`.
