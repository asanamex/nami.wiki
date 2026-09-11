# Configuration (nami.json)

This page explains every key in `nami.json`.
`nami.json` lives in the Nami root: `<game>/nami/nami.json`.
You edit it with any text editor. It is plain JSON.

Rule 1: if the file is missing, Nami boots with defaults.
Rule 2: if the file has broken JSON, Nami boots with defaults.
Rule 3: keys are case-insensitive when read, and written in camelCase.
Rule 4: only `JsonException` falls back to defaults. A disk read error still throws.

Verified against: `src/Nami.Core/Configuration/NamiConfig.cs`, `src/Nami.Core/Chainloader.cs`, `src/Nami.Runtime/Boot.cs`, `src/Nami.Core/Profiling/ModProfiler.cs`, `src/Nami.Sdk/IModMetrics.cs`, `src/Nami.Sdk/IPluginContext.cs`, `src/Nami.Core/Plugins/PluginConfig.cs`, `src/Nami.Cli/Commands/LaunchCommand.cs`, `docs/modding.md`.

## 1. Where the file lives and how to open it

Follow these steps:

1. Open your game folder in Explorer.
2. Open the `nami` subfolder.
3. Look for `nami.json`. If it is missing, that is normal. Nami uses defaults.
4. To create one, copy the default config from section 8 below into a new `nami.json` file.
5. Save the file. Restart the game so Nami reads it at boot.

Expected output: after restart, `nami/nami.log` starts with the line `Nami managed runtime booting (nami_root=...)`. That line proves Nami found your root folder.

## 2. All keys at a glance

| Key | Type | Default | What it does |
|---|---|---|---|
| `quarantineEnabled` | bool | `true` | Master switch for crash quarantine |
| `quarantineThreshold` | int | `5` | Consecutive `OnUpdate` throws before a mod is disabled |
| `logLevel` | string | `"Info"` | Minimum log level for console and file sinks |
| `enabledPlugins` | string array | `[]` (empty) | Only these mods load. Empty means all mods load |
| `enableMonoBridge` | bool | `true` | Enables Tide, the bridge that lets mods call the game |
| `gameExe` | string or null | `null` (unset) | Which game exe `nami launch` runs. Unset means auto-detect |
| `steamAppId` | string or null | `null` (unset) | Steam app id `nami launch steam` needs for Steam context (synced to `steam_appid.txt`) |
| `profiler.enabled` | bool | `true` | Times every `OnUpdate` per mod and logs summaries |
| `profiler.summaryIntervalSeconds` | number | `30.0` | Seconds between profiler summary lines in the log |
| `hotReload.enabled` | bool | `true` | Master switch for live mod reload |
| `hotReload.autoWatch` | bool | `true` | Watch `nami/mods/*.dll` automatically at boot |
| `hotReload.debounceMs` | int | `500` | Quiet window in ms that collapses one build into one reload |
| `pluginConfig` | object | `null` (unset) | Per-mod settings sections, one block per mod id |

## 3. Quarantine keys

| Key | Default | Effect |
|---|---|---|
| `quarantineEnabled` | `true` | `true`: a crashing mod is auto-disabled and the game keeps running. `false`: no auto-disable ever happens |
| `quarantineThreshold` | `5` | The number `N` of consecutive `OnUpdate` throws that trips quarantine |

How it works, step by step:

1. Your mod throws inside `OnUpdate`.
2. Nami counts it: `ConsecutiveFailures` goes up by 1.
3. Your mod runs again next frame. If it works, the counter resets.
4. If it throws `N` frames in a row (`N` = `quarantineThreshold`, default 5), Nami quarantines it.
5. Nami sets the mod state to `Quarantined`, unloads it (`OnUnload` runs), and logs the reason. The game keeps running.

What you see in `nami.log`:

```
OnUpdate threw (5 consecutive): <error text>
Quarantining plugin '<your.mod.id>' after 5 consecutive failures: <error text>
```

Source: `src/Nami.Core/Chainloader.cs` (`Update` wrapper counts, `Quarantine` disables).

Example:

```json
{
  "quarantineEnabled": true,
  "quarantineThreshold": 5
}
```

Tip for testing: set `"quarantineThreshold": 2` while you debug a crashy mod. Set it back to `5` when you are done.

## 4. `enabledPlugins`: choose which mods load

Default: `[]` (empty array). Empty means every discovered mod loads.

When the list is not empty, only matching mods load. The rest are skipped with this log line:

```
Plugin '<id>' is disabled by config
```

Source: `src/Nami.Core/Chainloader.cs` (`LoadOne` checks `Config.EnabledPlugins.Count > 0`).

### Glob rules

Each entry is a glob pattern. Matching is case-insensitive.

| Symbol | Meaning | Example | Matches |
|---|---|---|---|
| `*` | Any run of characters, including dots | `com.example.*` | `com.example.mymod`, `com.example.boss.hp` |
| `?` | Exactly one character | `com.exampl?.mymod` | `com.example.mymod` |
| anything else | Literal text | `com.example.mymod` | Only that exact id |
| empty list `[]` | All mods load | `[]` | Everything |

Source: `src/Nami.Core/Chainloader.cs` (`EnabledMatch`: `*` becomes `.*`, `?` becomes `.`, `IgnoreCase`).

### Examples

Load one mod only:

```json
{
  "enabledPlugins": ["com.example.mymod"]
}
```

Load all your mods but nothing else:

```json
{
  "enabledPlugins": ["com.example.*"]
}
```

Load two mods:

```json
{
  "enabledPlugins": ["com.example.mymod", "com.friend.coolmod"]
}
```

Steps to pin a test session to one mod:

1. Open `nami.json`.
2. Set `enabledPlugins` to your mod id only.
3. Save. Restart the game.
4. Open `nami.log`. Check that other mods show `disabled by config`.

Expected output: only your mod logs `OnLoad`. The rest are skipped.

## 5. `logLevel`: how much noise you see

Values, from quietest detail to loudest detail (most to least verbose on the left):

| Value | Shows |
|---|---|
| `Trace` | Everything, including very fine detail |
| `Debug` | Debug lines and everything below this row |
| `Info` | Normal lines and everything below this row (default) |
| `Warn` | Warnings and errors only |
| `Error` | Errors only |
| `Fatal` | Fatal crashes only |

Rules:

1. Spelling is case-insensitive. `"info"`, `"INFO"`, and `"Info"` all work.
2. Unknown values fall back to `Info`. Nami keeps the boot default (`Info`) when parsing fails.
3. The value sets the minimum level for the console sink and the file sink (`nami.log`).

Source: `src/Nami.Sdk/IPluginContext.cs` (the `LogLevel` enum), `src/Nami.Runtime/Boot.cs` (parses with `Enum.TryParse` ignore-case, leaves `MinimumLevel = Info` on failure).

Example:

```json
{
  "logLevel": "Warn"
}
```

Steps to go quiet:

1. Set `"logLevel": "Warn"`.
2. Save. Restart the game.
3. Open `nami.log`. Info lines are gone. Only warnings and errors remain.

Expected output: a much shorter log with only `Warn`, `Error`, and `Fatal` lines.

## 6. `enableMonoBridge`: the Tide switch

Default: `true` (on) since 1.0.4, so Tide mods work out of the box.

What it does:

1. `true`: at boot, Nami runs the Tide self-test. Mods can then call into the game (Mono or IL2CPP, auto-detected). Every call runs on the game main thread.
2. `false`: Nami never touches the game runtime. Mods can log and run logic, but any game call throws instead of running.

What you see in `nami.log` when it is `true`:

```
[boot] attaching Tide bridge...
Tide bridge OK: Unity Debug.Log executed on the game main thread
```

Failure lines you may see instead:

```
Tide bridge present but UnityLog failed
Tide unavailable: nami_loader not loaded
tide failed: <error text>
```

Source: `src/Nami.Runtime/Boot.cs` (flag gates the self-test), `src/Nami.Core/Configuration/NamiConfig.cs` (default `true`).

Example (opting out):

```json
{
  "enableMonoBridge": false
}
```

Steps to disable game calls:

1. Set `"enableMonoBridge": false`.
2. Save. Restart the game.
3. Open `nami.log`. Find the `Tide bridge disabled` line.

Expected output: the disabled line. Tide mods will report `Tide available: False` and skip game calls.

Note: the flag defaulted off before 1.0.4 because the Mono path patches a live game export; a refused prologue degrades to a logged no-op, so it is now on by default. See `docs/modding.md` section on `enableMonoBridge` for background.

## 7. `gameExe`, `steamAppId`: which game runs

These two keys are written by `nami launch set`. You can also edit them by hand.

| Key | Default | Effect |
|---|---|---|
| `gameExe` | `null` (unset) | Path to the game exe. Unset means auto-detect the largest exe in the game folder |
| `steamAppId` | `null` (unset) | Steam app id number as a string. Needed by `nami launch steam` for Steam context |

### How `nami launch steam` behaves

1. Ensures the Steam client is running (boots it via `steam://` and waits if needed).
2. Resolves the app id: `steamAppId` first, then an existing `steam_appid.txt` next to the game. No id anywhere means a hard error, not a fallback.
3. Syncs the id to `steam_appid.txt` (writes only when missing or different).
4. Launches with Nami injected. The game runs with full Steam context (in-game status, overlay). Nothing happens after exit.

Source: `src/Nami.Cli/Commands/LaunchCommand.cs` (`Run`, `EnsureSteamAppContext`, `ResolveGameExe`).

### Game exe resolution order

1. If `gameExe` is set and the file exists, Nami runs it.
2. If `gameExe` is set but the file is gone, Nami throws: `configured game executable no longer exists`. Fix: re-run `nami launch set <game>.exe`.
3. If `gameExe` is unset, Nami auto-detects the largest exe in the game folder.

### Examples

Pin the exe and the Steam id by hand:

```json
{
  "gameExe": "C:/Games/MyGame/MyGame.exe",
  "steamAppId": "1234560"
}
```

Steps to set them with the CLI (recommended):

1. Run `nami launch set MyGame.exe --steam-id 1234560`.
2. Open `nami.json`. Check `gameExe` and `steamAppId` are filled in.
3. Run `nami launch steam`.

Expected output: `steam context: app 1234560`, then the injected boot. Steam shows you in-game.

## 8. `profiler`: the built-in performance log

| Key | Default | Effect |
|---|---|---|
| `profiler.enabled` | `true` | Times every mod `OnUpdate`. Logs a summary line per mod on a timer |
| `profiler.summaryIntervalSeconds` | `30.0` | Seconds between summary lines in the log |

How it works:

1. Each `OnUpdate` call is timed per mod.
2. Every `summaryIntervalSeconds` seconds, Nami logs one line per mod under the `profiler` source.
3. The line shows `ticks`, `last`, `avg`, `p95`, `max` (all in ms), plus the mod generation.
4. When `enabled` is `false`, no timing happens and no summary lines are logged.

Source: `src/Nami.Core/Chainloader.cs` (gates on `Config.Profiler.Enabled`, computes `intervalTicks` from `SummaryIntervalSeconds * 1000.0 / 16.0`), `src/Nami.Core/Profiling/ModProfiler.cs` (histogram timing), `src/Nami.Core/Configuration/NamiConfig.cs` (defaults `true` and `30.0`).

Example:

```json
{
  "profiler": { "enabled": true, "summaryIntervalSeconds": 30.0 }
}
```

Steps to check it:

1. Keep `profiler.enabled` as `true`.
2. Run the game for 40 seconds.
3. Open `nami.log`. Search for `profiler`.

Expected output: one summary line per mod about every 30 seconds.

Turn summaries off but keep per-mod readings working in code: UNVERIFIED whether `Context.Profiler` still records when `enabled` is false. The chainloader skips timing when disabled, so treat in-code metrics as off too.

## 9. `hotReload`: iterate without restarting

| Key | Default | Effect |
|---|---|---|
| `hotReload.enabled` | `true` | Master switch for the reload machinery |
| `hotReload.autoWatch` | `true` | Watch `nami/mods/*.dll` automatically at boot |
| `hotReload.debounceMs` | `500` | Quiet window in ms. One build produces one reload, not many |

How it works, step by step (generation model):

1. You rebuild your mod DLL straight into `nami/mods` (or copy the new DLL over the old one).
2. Nami notices the file changed.
3. Nami waits `debounceMs` milliseconds of quiet so a burst of build writes collapses into one reload.
4. The candidate builds privately: new generation number, fresh load context, deps resolved, assemblies loaded, instance created, `OnLoad` runs, state migrated (see below), hook bindings prepared, `OnValidate()` gates it. The live mod keeps serving players the whole time.
5. Only when every step passes, one atomic snapshot publish swaps all readers to the new generation at once. Then the old generation retires: it drains in-flight executions, `OnUnload` runs exactly once (never while a callback is inside), owned resources clean up, and the load context unloads best-effort.
6. A failed candidate never touches the live mod: the last-known-good generation keeps serving, the failure goes to the log plus `status.json` / `reload-history.json`, and the candidate's id lands in the `Failed` list for that pass.
7. Dropping a brand new DLL loads it. Deleting a DLL unloads it.
8. Mods that depend on the changed mod reload with it: the whole dependent subgraph prepares, validates, and publishes in one transaction (startup order for init, reverse order for retire). A reload of D alone touches only D.

State across a reload: mods carry JSON state through `Context.State` (host-owned, per mod id); the candidate migrates it via `MigrateState(fromVersion, json)` against a read-only snapshot, and it commits only together with the generation. Migration failure keeps the current generation. Plain fields still reset (new instance). See [[First-Mod]] step 5.

Quarantine is per (mod, generation): a crashing new generation quarantines itself (stops new work, no auto-reactivation of the retired one). Recovery is a new validated reload via the watcher or `nami reload`. Threshold and switch are the `quarantineEnabled` / `quarantineThreshold` keys above.

Watch rules (important):

1. All `nami/mods/**/*.dll` files are watched, including subdirectories (`IncludeSubdirectories = true`). DLLs installed by `.nmod` packages into `mods/<id>/` auto-reload like top-level DLLs.
2. Discovery scans all directories at boot; the watcher keeps them live after boot.
3. Backup and temp files starting with `~$` or `.`, plus `*.tmp` / `*.lock` / `.~*`, are ignored. A file must look stable across two debounce windows (size + mtime) before it counts; locked files retry with backoff.
4. If `enabled` is `false`, or `autoWatch` is `false`, the watcher never starts. Set both to `false` to pin a session to its mods until restart.
5. `nami/reload-requests/*.request` files (`{ "modId", "sourceDll?" }`, written by `nami reload`) are a second input: same enqueue path, same validation, same generation swap.

Files the runtime writes (operator view):

| File | When | Shape |
|---|---|---|
| `nami/status.json` | On lifecycle transitions only (commit, retire, quarantine, reclamation, shutdown), never per-frame; writes are best-effort and never fail a reload | `{ version, updatedAt, mods: [{ id, current, lifetime, health, activeExecutions, tasks, timers, subscriptions, waveBindings, reloadCount, lastReload: { success, durationMs, at }, alc }], retiring: [{ modId, generation, lifetime, blockers }] }`, camelCase |
| `nami/reload-history.json` | Every reload attempt, last 50 entries | `[{ modId, from, to, success, error, durationMs, at }]` |

Read them with `nami status [--json]` and `nami reload-history <mod>` (see [[CLI-Reference]]). A `retiring` entry with `blockers: ["2 active execution(s)"]` means the old generation is still draining. That is normal during play, not an error.

What you see in `nami.log`:

```
Hot reload watching <mods dir> (debounce 500 ms)
Hot reload: <ids>
Unloaded '...' (gen N); reclamation observed best-effort (see status).
Reloaded '...' gen N -> gen M
```

Source: `src/Nami.Core/Chainloader.cs` (`StartHotReload`, `OnModsFileEvent`, `DebouncedScan`, coordinator + `ConsumeReloadRequests`), `src/Nami.Core/Chainloader.Status.cs` (`WriteStatus`, `RecordHistory`), `src/Nami.Core/Configuration/NamiConfig.cs` (defaults `true`, `true`, `500`).

Example:

```json
{
  "hotReload": { "enabled": true, "autoWatch": true, "debounceMs": 500 }
}
```

Steps to test it:

1. Run the game with your mod loaded.
2. Rebuild your mod into `nami/mods`.
3. Watch `nami.log`.

Expected output: the `Hot reload:` line, then `Unloaded` and `Reloaded ... gen N -> gen M` lines. Plain fields reset (new instance); `Context.State` JSON migrates via `MigrateState`.

## 10. `pluginConfig`: per-mod settings

Default: `null` (no sections). Each mod reads only its own section.

Config shape:

```json
{
  "pluginConfig": {
    "com.example.mymod": {
      "greeting": "hi",
      "volume": 8,
      "speed": 1.5,
      "shiny": true
    }
  }
}
```

Your mod reads it through `Context.Config`. Every getter takes a fallback. Missing keys, wrong types, and missing sections return the fallback. Nothing throws.

| Getter | Reads | Fallback wins when |
|---|---|---|
| `GetString(key, fallback)` | JSON string | Key missing, or value is not a string |
| `GetInt(key, fallback)` | JSON number (int32) | Key missing, or value is not an int number |
| `GetDouble(key, fallback)` | JSON number | Key missing, or value is not a number |
| `GetBool(key, fallback)` | JSON `true`/`false` | Key missing, or value is not a bool |
| `Has(key)` | Any | Returns `false` when the key is absent |

Source: `src/Nami.Core/Plugins/PluginConfig.cs` (`JsonPluginConfig`), `src/Nami.Core/Configuration/NamiConfig.cs` (`PluginConfig` dictionary).

## 11. Per-mod config authoring guide

Do this in your mod code:

1. Pick your mod id. It must match `pluginConfig.<id>` exactly.
2. Read each setting with a getter plus a fallback default.
3. Ship sane fallbacks so the mod works with no `nami.json` at all.
4. Never parse JSON yourself. Use `Context.Config`.

Copy-paste reader:

```csharp
public override void OnLoad()
{
    string greeting = Context.Config.GetString("greeting", "hi");
    int volume = Context.Config.GetInt("volume", 8);
    double speed = Context.Config.GetDouble("speed", 1.5);
    bool shiny = Context.Config.GetBool("shiny", true);
    Context.Log.Info($"config: greeting={greeting} volume={volume} speed={speed} shiny={shiny}");
}
```

Matching `nami.json` block:

```json
{
  "pluginConfig": {
    "com.example.mymod": {
      "greeting": "hello",
      "volume": 10,
      "speed": 2.0,
      "shiny": false
    }
  }
}
```

Expected output in `nami.log`: `config: greeting=hello volume=10 speed=2 shiny=False`.

Fallback demo (no config file at all):

1. Delete the `pluginConfig` block from `nami.json`.
2. Restart the game.

Expected output: `config: greeting=hi volume=8 speed=1.5 shiny=True`. The fallbacks carried the mod.

Authoring rules:

1. Keep keys lowercase simple words (`volume`, not `Volume Level!`).
2. Keep types stable. If `volume` is a number today, keep it a number forever, or old configs silently fall back.
3. Document each key and its fallback in your mod readme.
4. UNVERIFIED: whether plugin-id keys in `pluginConfig` are case-sensitive. Treat them as exact match.

## 12. Tweaking recipes

### Recipe A: quiet logging session

Goal: short log, warnings only.

1. Set `"logLevel": "Warn"`.
2. Save. Restart.

Expected output: `nami.log` has only `Warn`, `Error`, and `Fatal` lines.

```json
{
  "logLevel": "Warn"
}
```

### Recipe B: pin-mods test session

Goal: only your mod loads, no surprises.

1. Set `enabledPlugins` to your mod id.
2. Save. Restart.

Expected output: other mods log `disabled by config`. Only yours runs.

```json
{
  "enabledPlugins": ["com.example.mymod"]
}
```

### Recipe C: disable reload for a stable session

Goal: nothing reloads mid-session (recordings, benchmarks, screenshots).

1. Set both `hotReload.enabled` and `hotReload.autoWatch` to `false`.
2. Save. Restart.

Expected output: no `Hot reload watching` line in `nami.log`. Rebuilding a DLL mid-game does nothing until restart.

```json
{
  "hotReload": { "enabled": false, "autoWatch": false, "debounceMs": 500 }
}
```

### Recipe D: performance overlay in your mod

Goal: show live timing on screen or in the log using `IModMetrics`.

Available fields (`src/Nami.Sdk/IModMetrics.cs`):

| Field | Type | Meaning |
|---|---|---|
| `TickCount` | long | Total `OnUpdate` ticks recorded |
| `LastMs` | double | Most recent `OnUpdate` time in ms |
| `AvgMs` | double | Mean `OnUpdate` time in ms |
| `P95Ms` | double | 95th percentile time in ms (0 until enough samples) |
| `MaxMs` | double | Worst time seen in ms |
| `TideOpCount` | long | Tide game-bridge ops completed during your `OnUpdate` |
| `TideOpAvgMs` | double | Mean Tide op latency in ms |
| `ToSummaryLine()` | string | Whole snapshot as one readable line |

Copy-paste overlay logger:

```csharp
public override void OnUpdate()
{
    var m = Context.Profiler;
    if (m.TickCount > 0 && m.TickCount % 600 == 0)
    {
        Context.Log.Info("perf: " + m.ToSummaryLine());
    }
    if (m.TickCount > 0 && m.P95Ms > 8.0)
    {
        Context.Log.Warn($"slow frame budget: p95={m.P95Ms:F2}ms max={m.MaxMs:F2}ms");
    }
}
```

Steps:

1. Keep `profiler.enabled` as `true`.
2. Add the code above to your mod.
3. Run the game for one minute.
4. Open `nami.log`. Search for `perf:`.

Expected output: lines like `ticks=600 last= 0.123ms avg= 0.100ms p95= 0.200ms max= 0.500ms`. Format comes from `src/Nami.Core/Profiling/ModProfiler.cs` (`ToSummaryLine`).

## 13. Three copy-paste configs

### Config 1: default (same as a fresh install)

Use this when: you want a clean starting point.

```json
{
  "quarantineEnabled": true,
  "quarantineThreshold": 5,
  "logLevel": "Info",
  "enabledPlugins": [],
  "enableMonoBridge": true,
  "gameExe": null,
  "steamAppId": null,
  "profiler": { "enabled": true, "summaryIntervalSeconds": 30.0 },
  "hotReload": { "enabled": true, "autoWatch": true, "debounceMs": 500 },
  "pluginConfig": null
}
```

Steps: paste into `<game>/nami/nami.json`, save, restart. Expected output: normal boot, all mods load, reload watching is on.

### Config 2: quiet (focus session)

Use this when: you are testing one mod and want a short log.

```json
{
  "quarantineEnabled": true,
  "quarantineThreshold": 5,
  "logLevel": "Warn",
  "enabledPlugins": ["com.example.mymod"],
  "enableMonoBridge": true,
  "gameExe": null,
  "steamAppId": null,
  "profiler": { "enabled": true, "summaryIntervalSeconds": 60.0 },
  "hotReload": { "enabled": true, "autoWatch": true, "debounceMs": 500 },
  "pluginConfig": {
    "com.example.mymod": {
      "greeting": "hi"
    }
  }
}
```

Steps: replace `com.example.mymod` with your mod id, save, restart. Expected output: only your mod loads, log shows warnings and errors only, Tide self-test runs at boot.

### Config 3: locked-down (stable or online session)

Use this when: you benchmark, record, or play online and want zero movement.

```json
{
  "quarantineEnabled": true,
  "quarantineThreshold": 5,
  "logLevel": "Info",
  "enabledPlugins": ["com.example.mymod"],
  "enableMonoBridge": false,
  "gameExe": "C:/Games/MyGame/MyGame.exe",
  "steamAppId": "1234560",
  "profiler": { "enabled": false, "summaryIntervalSeconds": 30.0 },
  "hotReload": { "enabled": false, "autoWatch": false, "debounceMs": 500 },
  "pluginConfig": null
}
```

Steps: fix `gameExe` and `steamAppId` to your values, save, restart. Expected output: pinned exe, no reload watcher line, no profiler summaries, Steam launch runs injected with Steam context.

## 14. What is UNVERIFIED

1. VERIFIED: unknown extra keys in `nami.json` are dropped on `Save`. `NamiConfig` has no `JsonExtensionData` member (see the class docstring in `src/Nami.Core/Configuration/NamiConfig.cs`). Do not store custom data in `nami.json`; use your mod's own file or `pluginConfig`.
2. UNVERIFIED: whether `Context.Profiler` still records per-tick timings when `profiler.enabled` is `false`. The chainloader skips timing, so assume it does not.
3. UNVERIFIED: whether `pluginConfig` mod-id keys match case-sensitively. Use the exact mod id.
4. UNVERIFIED: exact profiler summary line format beyond `ticks/last/avg/p95/max` plus generation. Check your own `nami.log` for the current wording.
