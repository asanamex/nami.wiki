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
| `enableMonoBridge` | bool | `false` | Enables Tide, the bridge that lets mods call the game |
| `gameExe` | string or null | `null` (unset) | Which game exe `nami launch` runs. Unset means auto-detect |
| `steamAppId` | string or null | `null` (unset) | Steam app id used by `nami launch steam` for the relay |
| `steamRelaySkipInjection` | bool | `false` | When true, `nami launch steam` runs the game without Nami, then relays to Steam |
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

Default: `false` (off).

What it does:

1. `false`: Nami never touches the game runtime. Mods can log and run logic, but cannot call game code.
2. `true`: at boot, Nami runs the Tide self-test. Mods can then call into the game (Mono or IL2CPP, auto-detected). Every call runs on the game main thread.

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

Source: `src/Nami.Runtime/Boot.cs` (flag gates the self-test), `src/Nami.Core/Configuration/NamiConfig.cs` (default `false`).

Example:

```json
{
  "enableMonoBridge": true
}
```

Steps to enable game calls:

1. Set `"enableMonoBridge": true`.
2. Save. Restart the game.
3. Open `nami.log`. Find the `attaching Tide bridge...` line.
4. Check the next line says `Tide bridge OK`.

Expected output: the OK line. Your mod can now use `Tide.UnityLog` and `GameClass`. Full call guide: `Tide-Guide.md`.

Note: the flag is off by default because the Mono path patches a live game export. See `docs/modding.md` section on `enableMonoBridge` for background.

## 7. `gameExe`, `steamAppId`, `steamRelaySkipInjection`: which game runs

These three keys are written by `nami launch set`. You can also edit them by hand.

| Key | Default | Effect |
|---|---|---|
| `gameExe` | `null` (unset) | Path to the game exe. Unset means auto-detect the largest exe in the game folder |
| `steamAppId` | `null` (unset) | Steam app id number as a string. Used only by `nami launch steam` |
| `steamRelaySkipInjection` | `false` | Changes what `nami launch steam` does (see table below) |

### How `nami launch steam` behaves

| `steamAppId` | `steamRelaySkipInjection` | What happens |
|---|---|---|
| unset | any | Prints a note about the missing app id. Runs a normal Nami-injected launch. No Steam relay |
| set | `false` | Runs the game with Nami injected. After the game exits, opens `steam://rungameid/<appid>` for a clean unmodded Steam session |
| set | `true` | Runs the game directly WITHOUT Nami. After the game exits, opens `steam://rungameid/<appid>` for a clean Steam session. Use this for online or anti-cheat games |

Source: `src/Nami.Cli/Commands/LaunchCommand.cs` (`Run`, `SteamRelay`, `ResolveGameExe`).

### Game exe resolution order

1. If `gameExe` is set and the file exists, Nami runs it.
2. If `gameExe` is set but the file is gone, Nami throws: `configured game executable no longer exists`. Fix: re-run `nami launch set <game>.exe`.
3. If `gameExe` is unset, Nami auto-detects the largest exe in the game folder.

### Examples

Pin the exe and the Steam id by hand:

```json
{
  "gameExe": "C:/Games/MyGame/MyGame.exe",
  "steamAppId": "1234560",
  "steamRelaySkipInjection": false
}
```

Play online without mods touching the session:

```json
{
  "steamAppId": "1234560",
  "steamRelaySkipInjection": true
}
```

Steps to set them with the CLI (recommended):

1. Run `nami launch set MyGame.exe --steam-id 1234560`.
2. Open `nami.json`. Check `gameExe` and `steamAppId` are filled in.
3. Run `nami launch steam`.

Expected output: the game starts with Nami, and after you quit, a clean Steam session starts.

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

How it works, step by step:

1. You rebuild your mod DLL straight into `nami/mods` (or copy the new DLL over the old one).
2. Nami notices the file changed.
3. Nami waits `debounceMs` milliseconds of quiet so a burst of build writes collapses into one reload.
4. Nami runs `OnUnload`, releases the old load context, loads the fresh DLL as a new generation, and runs `OnLoad`.
5. Dropping a brand new DLL loads it. Deleting a DLL unloads it.
6. Mods that depend on the changed mod reload too, in dependency order.

Watch rules (important):

1. Only top-level `nami/mods/*.dll` files are watched.
2. Subdirectories are NOT watched (`IncludeSubdirectories = false`). DLLs installed by `.nmod` packages into `mods/<id>/` are discovered at boot but changes there do not auto-reload. Touch them by rebuilding a top-level DLL, calling `Context.RequestReload()`, or restarting.
3. Backup and temp files starting with `~$` or `.` are ignored.
4. If `enabled` is `false`, or `autoWatch` is `false`, the watcher never starts. Set both to `false` to pin a session to its mods until restart.

What you see in `nami.log`:

```
Hot reload watching <mods dir> (debounce 500 ms)
Hot reload: <ids>
Unloaded '...' (gen N)
Reloaded '...' gen N -> gen M
```

Source: `src/Nami.Core/Chainloader.cs` (`StartHotReload`, `OnModsFileEvent`, `DebouncedScan`), `src/Nami.Core/Configuration/NamiConfig.cs` (defaults `true`, `true`, `500`).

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

Expected output: the `Hot reload:` line, then `Unloaded` and `Reloaded` lines. Your mod state resets (fresh load).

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
  "enableMonoBridge": false,
  "gameExe": null,
  "steamAppId": null,
  "steamRelaySkipInjection": false,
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
  "steamRelaySkipInjection": false,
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
  "steamRelaySkipInjection": true,
  "profiler": { "enabled": false, "summaryIntervalSeconds": 30.0 },
  "hotReload": { "enabled": false, "autoWatch": false, "debounceMs": 500 },
  "pluginConfig": null
}
```

Steps: fix `gameExe` and `steamAppId` to your values, save, restart. Expected output: pinned exe, no reload watcher line, no profiler summaries, Steam launch runs without injection then relays clean.

## 14. What is UNVERIFIED

1. UNVERIFIED: whether unknown extra keys in `nami.json` survive a `Save` roundtrip. The code comment in `NamiConfig.cs` says they are preserved, but no extension-data property was found in the visible properties. Do not rely on it.
2. UNVERIFIED: whether `Context.Profiler` still records per-tick timings when `profiler.enabled` is `false`. The chainloader skips timing, so assume it does not.
3. UNVERIFIED: whether `pluginConfig` mod-id keys match case-sensitively. Use the exact mod id.
4. UNVERIFIED: exact profiler summary line format beyond `ticks/last/avg/p95/max` plus generation. Check your own `nami.log` for the current wording.
