# CLI Reference

Every `nami` command. Copy a block, run it, compare your output.

Rule: the last argument can be the game folder. If it is an existing folder, Nami uses it as the game. If not, Nami uses the current folder. (See `ParseGameDir` in `src/Nami.Cli/Program.cs`.)

Short form used below: `"C:\Games\MyGame"` means your game folder.

## All commands at a glance

| Command | What it does | Needs a Nami install first |
|---|---|---|
| `version` | Print version | No |
| `install` | Create `<game>/nami/` | No |
| `pack` | Build a shareable installer zip | No (needs repo checkout) |
| `launch set` | Remember which exe is the game | Yes |
| `launch` | Start the game with Nami | Yes |
| `create` | Write double-click shortcuts | Yes |
| `run` | Build a mod, stage it, launch | Yes |
| `doctor` | Check the install, print status | Yes |
| `list` | List installed mods | Yes |
| `interop` | IL2CPP offline tools (4 subcommands) | No (needs IL2CPP game) |
| `inex` | Legacy BepInEx lane (4 subcommands) | Yes |
| `nmod` | Mod packages (2 subcommands) | `install` needs it, `info` does not |
| `reload` | Queue a live-reload request for the running game | Yes |
| `status` | Render the live runtime's `status.json` | Yes (needs a live game) |
| `reload-history` | Render recorded reloads for one mod | Yes |
| `help` | Show help | No |

## version

```bat
nami version
```
Expected output:

```text
Nami 1.0.4 (mod loader for Unity games)
```

Your number will differ. It comes from the CLI assembly version (`src/Nami.Cli/Program.cs`, `Version()`).

## install

```bat
nami install "C:\Games\MyGame"
```

Steps:

1. Nami copies files into `C:\Games\MyGame\nami\`.
2. Nami creates `nami\mods\`.
3. Nami creates `nami\nami.json` if missing.

Expected output:

```text
staged Nami root: C:\Games\MyGame\nami
  created C:\Games\MyGame\nami\Nami.Runtime.dll
  created ...
next steps:
  nami launch set <game>.exe "C:\Games\MyGame"
  nami launch "C:\Games\MyGame"
```

(`src/Nami.Cli/Commands/InstallCommand.cs`.)

### install --from (player flow)

```bat
nami install "C:\Games\MyGame" --from nami-1.0.4.zip
```

Or from a web address:

```bat
nami install "C:\Games\MyGame" --from https://example.com/nami-1.0.4.zip
```

Steps:

1. Nami downloads the zip if you gave a URL (into a temp file).
2. Nami checks every file against SHA-256 hashes in `manifest.json`.
3. Nami extracts over the existing root. It only touches framework files.
4. Your `mods/`, `inex/`, logs, and boot markers are never touched.

Expected output:

```text
installed Nami 1.0.4 from nami-1.0.4.zip
staged Nami root: C:\Games\MyGame\nami
```

A bad zip fails before anything is changed. Errors look like: `is not a Nami installer artifact (no manifest.json ...)`, `artifact integrity check failed for '...'`, `artifact is corrupt: ...`. (`src/Nami.Cli/Stager.cs`, `InstallFromArtifact`.)

### Freshness refusal (read this if install or pack fails)

`install` (without `--from`) and `pack` refuse stale build outputs. Two rules:

1. No Debug tree newer than Release. If you built Debug after Release, rebuild Release.
2. No native binary older than its C++ sources. `nami_boot.exe` is checked against `native/injector/` + `native/core/`. `nami_loader.dll` is checked against `native/loader/` + `native/core/`.

Error looks like:

```text
refusing to stage stale build outputs:
  Nami.Core.dll (Release ... < Debug ...)
Rebuild Release outputs (dotnet build Nami.slnx -c Release && cmake --build native/build) or pass --artifacts <root> to stage an explicit tree.
```

Fix, pick one:

```bat
dotnet build Nami.slnx -c Release
```

```bat
nami install "C:\Games\MyGame"
```

Or point at an explicit tree (skips the freshness check):

```bat
nami pack out.zip --artifacts C:\path\to\artifacts
```

(`src/Nami.Cli/Stager.cs`, `EnsureRepoSourcesFresh`.)

### Obsolete-file cleanup

Every install deletes retired root-level `nami_loader.dll` copies. A stale copy at the root hijacks DLL loading and causes phantom missing-entry errors. `doctor` also reports it (see `layout` line below). (`src/Nami.Cli/Stager.cs`, `ObsoleteRootFiles`, `RemoveObsoleteRootFiles`.)

## pack

```bat
nami pack
```

With explicit file name and artifacts root:

```bat
nami pack my-pack.zip --artifacts C:\path\to\artifacts
```

Steps:

1. Nami collects managed files + `native/nami_boot.exe` + `native/nami_loader.dll` + the bundled .NET runtime + `InstallNami.exe` (the double-click setup wizard, at the zip root).
2. Nami hashes every file (SHA-256) into `manifest.json`.
3. Nami writes one zip (`nami-<ver>.zip`, about 150 MB, flat layout: no `nami/` folder inside).

Expected output:

```text
packed Nami 1.0.4 (bundled .NET 10.0.10) -> C:\repo\nami-1.0.4.zip
  1234 files, 45.6 MB - self-contained installer artifact
next steps:
  nami install "<game>" --from C:\repo\nami-1.0.4.zip
  (or host the zip and point players at: nami install "<game>" --from <url>)
```

(`src/Nami.Cli/Commands/PackCommand.cs`, `src/Nami.Cli/Stager.cs`, `Pack`.)

## launch set

```bat
nami launch set MyGame.exe "C:\Games\MyGame"
```

With a Steam id:

```bat
nami launch set MyGame.exe --steam-id 123456 "C:\Games\MyGame"
```

Force a helper exe (see crash-handler caveat below):

```bat
nami launch set Helper.exe --force "C:\Games\MyGame"
```

Rules:

1. The exe must exist. A bare name is searched in the game folder first, then subfolders.
2. It must end in `.exe` and look like a Windows program (MZ + PE check).
3. Known helper names are refused unless you pass `--force`.
4. `--steam-id` must be digits only.

Expected output:

```text
game exe set: C:\Games\MyGame\MyGame.exe
steam app id set: 123456
```

Error examples: `game executable not found: ...`, `'...' is not an .exe file`, `looks like a crash handler / updater / anti-cheat helper, not the game. Use --force ... to override.`, `invalid steam app id: '...'`. (`src/Nami.Cli/Commands/LaunchCommand.cs`, `Set`; `src/Nami.Cli/GameLocator.cs`, `ResolveExplicit`, `ValidateGameExe`.)

## launch

```bat
nami launch "C:\Games\MyGame"
```

```bat
nami launch offline "C:\Games\MyGame"
```

```bat
nami launch steam "C:\Games\MyGame"
```

What each does:

| Form | Behavior |
|---|---|
| `launch` or `launch offline` | Start the game with Nami injected. Wait for exit. |
| `launch steam` with a Steam id set | Ensure the Steam client runs, sync the id to `steam_appid.txt`, start injected with full Steam context (in-game status, overlay). Nothing after exit. |
| `launch steam` with no Steam id | Fail with `nami: error: no Steam app id is set` — run `nami launch set --steam-id <appid>` first. |

Expected output (offline):

```text
launching 'C:\Games\MyGame\MyGame.exe' with Nami...
... (boot message from nami_boot)
```

Expected output (steam, id set):

```text
steam app id 123456 written to steam_appid.txt
steam context: app 123456
launching 'C:\Games\MyGame\MyGame.exe' with Nami...
... (boot message from nami_boot)
```

(`steam_appid.txt` is only written when missing or different; an existing matching file is left alone.)

Expected output (steam, no id anywhere):

```text
nami: error: no Steam app id is set — run `nami launch set --steam-id <appid>` first.
```
(`src/Nami.Cli/Commands/LaunchCommand.cs`, `Run` + `EnsureSteamAppContext`. Under the hood it runs `nami_boot.exe "<game.exe>" "<root>\native\nami_loader.dll"`; see `src/Nami.Cli/Launcher.cs`.)

## Auto-detect rule and crash-handler caveat

When no exe was set with `launch set`, Nami guesses. Steps (`src/Nami.Cli/GameLocator.cs`, `AutoDetect`):

1. List `*.exe` directly in the game folder. Skip known helpers. Pick the largest file. Done if found.
2. Else look one level into each subfolder (skip `_Data/` and `nami/`). Skip helpers. Pick the largest. Done.
3. Else fail: `could not auto-detect the game executable in '...'. Run nami launch set <game>.exe.`

Known helpers are never picked. Full list (`KnownNonGameExes` in `src/Nami.Cli/GameLocator.cs`): `UnityCrashHandler`, `UnityCrashHandler64`, `UnityWebBrowser` (+ `Engine.Cef`, `Engine.Shared`, `Engine`), `UnityBugReporter`, `CrashReport`, `CrashReportClient`, `Redist`, `Uninstall`, `Uninstaller`, `Setup`, `installer`, `updater`, `Updater`, `EAC`, `EasyAntiCheat`, `BattlEye`, `BEService`, `steam`, `steamclient`, `dxdiag`, `vc_redist`, `vcredist`, `UEPrereqSetup`, `UEPrereqHandler`, `DotNetInstaller`, `Launcher`, `GameLauncher`, `start_protected_game`, `doomlauncher`, `GalaxyClient`, `EpicGamesLauncher`, `Notepad`. Match is case-insensitive.

If Nami picks the wrong exe, set it by hand:

```bat
nami launch set RealGame.exe "C:\Games\MyGame"
```

If you really mean a helper exe, add `--force`.

## create

```bat
nami create "C:\Games\MyGame"
```

```bat
nami create steam "C:\Games\MyGame"
```

Steps:

1. Nami resolves the game exe (set value, else auto-detect).
2. Nami writes `nami\launchNami.exe` (embedded shim) and `nami\run-with-nami.bat` (plain fallback that calls `native\nami_boot.exe` directly).
3. Steam mode with no id prints a warning and writes offline-style shortcuts.

Expected output:

```text
created C:\Games\MyGame\nami\launchNami.exe
created C:\Games\MyGame\nami\run-with-nami.bat

double-click launchNami.exe (or run-with-nami.bat) to launch the game with Nami.
```

Double-click `launchNami.exe` to play without opening a terminal. (`src/Nami.Cli/Commands/CreateCommand.cs`, `src/Nami.Cli/ShortcutGenerator.cs`.)

## run

```bat
nami run MyMod\MyMod.csproj "C:\Games\MyGame"
```

Steps:

1. Nami builds your project: `dotnet build "<proj>" -c Release`.
2. Nami copies the built DLLs into `nami\mods\` (skips `Nami.*` framework files).
3. Nami launches the game with Nami injected.

Expected output:

```text
building C:\dev\MyMod\MyMod.csproj ...
staged 1 assembly(ies) into C:\Games\MyGame\nami\mods
launching 'C:\Games\MyGame\MyGame.exe' with Nami...
...
```

Errors: no arg prints usage and returns 1. Missing project file prints `project not found: ...`. Missing output dir prints `could not find build output ... build the project first`. (`src/Nami.Cli/Commands/RunCommand.cs`.)

## doctor

```bat
nami doctor "C:\Games\MyGame"
```

It prints 8 lines. Each line and what it means:

| Line | Good value | Bad value and fix |
|---|---|---|
| `Nami root:` | Path to `nami\` | `no Nami install found in '...'` means run `nami install` first |
| `mods dir :` | Path to `nami\mods` | Missing folder means reinstall |
| `quarantine:` | `enabled (threshold 5)` or your config | `disabled` means crash quarantine is off in `nami.json` |
| `plugins  :` | `N found` (top-level `*.dll` count) | `0 found` means no loose DLLs at the top level (note: `.nmod` packages live in subfolders and are NOT counted here) |
| `game exe :` | Set path, or `auto-detect -> ...` | `none found` means run `nami launch set <game>.exe` |
| `launcher  :` | `complete` | `MISSING ...` lists files to restore (needs `Nami.Runtime.dll`, `Nami.Runtime.runtimeconfig.json`, `Nami.Core.dll`, `Nami.Sdk.dll`, plus boot exe, loader, bundled dotnet; see `MissingRootFiles` in `src/Nami.Cli/Launcher.cs`) |
| `layout   :` | `current` | `OBSOLETE nami_loader.dll ... delete (shadow-load risk)` means a retired root-level copy exists; reinstall or delete it by hand |
| `inex     :` | `no payload`, or `payload staged (enabled/disabled)` | Staged-but-disabled means run `nami inex enable` to use it |
| `bootguard:` | `normal` | `SAFE MODE ...` means the last boot crashed; native stages were skipped. It auto-clears after clean boots. Delete `nami\safe-mode` to restore now. `(boot-pending ...)` means a boot is running or the last one died mid-boot. |

Full example (good install):

```text
Nami root: C:\Games\MyGame\nami
mods dir : C:\Games\MyGame\nami\mods
quarantine: enabled (threshold 5)
plugins  : 2 found
game exe : C:\Games\MyGame\MyGame.exe
launcher  : complete
layout   : current
inex     : no payload
bootguard: normal
```

(`src/Nami.Cli/Program.cs`, `Doctor`; `src/Nami.Cli/Stager.cs`, `FindObsoleteRootFiles`.)

## list

```bat
nami list "C:\Games\MyGame"
```

Expected output:

```text
ID                                       VERSION      NAME
com.example.mymod                        1.0.0        My Mod
    depends on: other.mod.id>=1.2.0
```

No mods prints `no plugins found`. No install prints `no Nami install found in '...'`. Discovery uses the real chainloader (`src/Nami.Cli/Program.cs`, `List`).

## interop (4 subcommands)

Offline IL2CPP tools. Dev-time only. Never touch a running game. They read `global-metadata.dat` straight from the game folder. (`src/Nami.Cli/Program.cs`, `Interop`.)

```bat
nami interop images "C:\Games\IL2CPPGame"
```

Lists assemblies in the metadata. Expected output:

```text
metadata: C:\Games\IL2CPPGame\Game_Data\il2cpp_data\Metadata\global-metadata.dat (version 29)
  Assembly-CSharp.dll
  UnityEngine.CoreModule.dll
  ...
```

```bat
nami interop dump Assembly-CSharp.dll "C:\Games\IL2CPPGame"
```

Prints types and methods of one image (default image is `Assembly-CSharp.dll`). Expected output:

```text
metadata: ...\global-metadata.dat (version 29)
Assembly-CSharp.dll: 12 top-level type(s)
  MyGame.PlayerStats
      static get_MaxHealth(0)
      SetMaxHealth(1)
      ...
```

```bat
nami interop generate Assembly-CSharp.dll GameInterop.g.cs "C:\Games\IL2CPPGame"
```

Writes a typed projection file. The output path defaults to `GameInterop.g.cs` in the current folder. Expected output:

```text
metadata: ...\global-metadata.dat (version 29)
wrote C:\dev\GameInterop.g.cs (12 top-level type(s) from Assembly-CSharp.dll)
```

Missing image name prints `usage: nami interop generate <imageName> [out.cs] [gameDir]` and returns 1.

```bat
nami interop header "C:\Games\IL2CPPGame"
```

Dumps raw header pairs for diagnostics. Works even on unsupported versions because it never parses structs. Expected output:

```text
metadata: ...\global-metadata.dat (version 31, 27 pairs)
  pair  1: offset=       128 size=      ...
```

No metadata file prints `nami interop: no global-metadata.dat found under '...' (is this an IL2CPP game?)` and returns 1. If several copies exist, Nami prefers the canonical `il2cpp_data/metadata/` path and tells you: `N metadata files found; using '...'`. A broken file prints its reason plus `hint: run nami interop header [gameDir] ...`.

Supported range is metadata version 24 to 38. Single-byte XOR obfuscation is undone automatically. Other encryption needs per-game reversing (UNVERIFIED beyond this: the exact games using XOR are not listed in the repo). (`src/Nami.Interop/Il2CppMetadata.cs`, `MetadataVersion` check, `ReadVersion`, `DumpHeaderPairs`.)

## inex (4 subcommands)

Legacy BepInEx 5.x lane. Mono games only. (`src/Nami.Cli/Commands/InexCommand.cs`.)

```bat
nami inex install "C:\WorkingGame\BepInEx" "C:\Games\MyGame"
```

Copies `core`, `plugins`, `patchers`, `config` into `nami\inex\BepInEx\`. Never copies `cache/`. The source must contain `core/BepInEx.Preloader.dll` or install refuses it. Stays disabled until you enable. Expected output:

```text
staged legacy payload: C:\Games\MyGame\nami\inex\BepInEx (42 files; cache/ skipped)
BepInEx mods go in nami/inex/BepInEx/plugins - then `nami inex enable`.
Disable Doorstop in the game folder (doorstop_config.ini: enabled=false); Nami injects instead.
```

```bat
nami inex enable "C:\Games\MyGame"
```

Writes the empty `nami\inex\enabled` sentinel. Needs a staged payload first. Expected output:

```text
legacy lane enabled: BepInEx boots on next launch (with Nami alongside).
```

```bat
nami inex disable "C:\Games\MyGame"
```

Deletes only the sentinel. Payload is kept. Next boot is pure Nami. Expected output:

```text
legacy lane disabled: next launch is Nami-only (payload kept).
```

```bat
nami inex status "C:\Games\MyGame"
```

Expected output:

```text
legacy payload : staged
legacy lane    : enabled
last inex run  :
  ...
bepinex log    : present (12345 bytes)
```

Staged-but-disabled adds: `hint: nami inex enable to boot it (Doorstop stays off; Nami injects).` No boot yet shows: `bepinex log    : absent (legacy runtime has not completed a boot)`.

Full end to end flow is in Distribution.md.

## nmod (2 subcommands)

`.nmod` package handling. (`src/Nami.Cli/Commands/NmodCommand.cs`.)

```bat
nami nmod info MyMod.nmod
```

Reads the manifest. Extracts nothing. Expected output:

```text
id            : com.example.mymod
name          : My Mod
version       : 1.0.0
description   : Does a thing.
authors       : Example
dependencies  : other.mod.id
incompatible  : rival.mod.id
package       : C:\dev\MyMod.nmod
```

Missing file prints `nami nmod info: file not found: '...'`. Bad file prints `'...' is not a valid .nmod package (missing or broken mod.json)`.

```bat
nami nmod install MyMod.nmod "C:\Games\MyGame"
```

Steps:

1. Nami reads the manifest first. Bad package stops before touching `mods/`.
2. Nami refuses if the package lists an already-installed id as incompatible: `'...' is incompatible with installed '...' - remove that package first`.
3. Nami extracts to `mods/<id>/` (unsafe characters replaced with `_`). An existing folder with the same id is deleted first.
4. Nami warns about each missing dependency: `warning: '...' depends on '...' - not found among installed .nmod packages; ...` (loose DLL mods are not checked, the warning says so honestly).
5. Nami prints the result.

Expected output:

```text
installed 'My Mod' 1.0.0 -> mods/com.example.mymod/
```

No install prints `no Nami install found in '...' - run nami install "..." first`.

## reload

```bat
nami reload com.example.mymod "C:\Games\MyGame"
```

```bat
nami reload --all "C:\Games\MyGame"
```

```bat
nami reload com.example.mymod --source C:\dev\MyMod.dll "C:\Games\MyGame"
```

Queues a live-reload request for the running game. The CLI only writes a file; the runtime picks it up at the next safe point between ticks. Nothing is reloaded by the CLI itself.

Steps:

1. Nami validates the id against installed mod manifests (the same scan `nami list` uses). Unknown id prints `nami reload: unknown mod '...'` to stderr and returns 1 — nothing is written, no bytes are staged.
2. With `--source <dll>`, Nami copies the file over `mods/<basename>` first (plain overwrite). Missing source prints `nami reload: source not found: '...'` and returns 1.
3. Nami writes `nami/reload-requests/<modId>.request` containing `{ "modId": "<id>", "sourceDll": "<basename>" }` (camelCase; `sourceDll` omitted without `--source`). `--all` writes one file per installed mod.
4. The game's watcher enqueues the request; the runtime prepares a new generation, validates it, and publishes it. Watch `nami.log` and `nami status` for the result.

Rules:

1. `--source` with `--all` is rejected: `nami reload: --source cannot be combined with --all (stage per mod instead)`, exit 1, nothing written. One staged file cannot serve many mods.
2. `--all` with no mods installed prints `nami reload: no mods installed`, exit 1.
3. No arg (or both `<modId>` and `--all`) prints usage, exit 1.

Expected output:

```text
reload queued for 'com.example.mymod' -> reload-requests/com.example.mymod.request
```

(`src/Nami.Cli/Commands/ReloadCommand.cs`. Runtime side: `src/Nami.Core/Chainloader.cs`, `ConsumeReloadRequests`.)

## status

```bat
nami status "C:\Games\MyGame"
```

```bat
nami status --json "C:\Games\MyGame"
```

Renders the live runtime's `nami/status.json` (read-only; the game writes it on lifecycle transitions only, never per-frame). Needs a game running with Nami. No `status.json` means no live runtime: prints `no live runtime` to stderr, exit 1.

Default output is a table, one row per loaded mod:

```text
runtime version 12 updated 2026-09-10T12:00:00.0000000+00:00
ID                                       GEN   LIFETIME     HEALTH     EXEC  TASKS  TIMERS  SUBS  BIND  RELOADS  LAST
com.example.mymod                         2     Running      healthy    0     0      1       0     3     1        ok 21ms 2026-09-10T...
retiring: com.example.mymod#1 Quiescing blockers: []
```

| Column | Meaning |
|---|---|
| `GEN` | Current generation number (`gen 1 -> gen 2` in the log) |
| `LIFETIME` | Generation state (`Running`, `Retiring`, `Quiescing`, `Quarantined`, ...) |
| `HEALTH` | `healthy` or `quarantined` |
| `EXEC` | Ordinary executions currently inside the mod (leases) |
| `TASKS` / `TIMERS` / `SUBS` | Tracked tasks, owned disposables (timers included), event subscriptions |
| `BIND` | Wave hook bindings owned by the generation |
| `RELOADS` | Total reloads of this mod; `LAST` is the last reload result |
| `retiring:` rows | Old generations draining: id, generation, state, blockers (e.g. `2 active execution(s)`) |

`--json` prints the file raw (same camelCase schema the runtime wrote: `{ version, updatedAt, mods: [{ id, current, lifetime, health, activeExecutions, tasks, timers, subscriptions, waveBindings, reloadCount, lastReload: { success, durationMs, at }, alc }], retiring: [{ modId, generation, lifetime, blockers }] }`).

(`src/Nami.Cli/Commands/StatusCommand.cs`. Writer: `src/Nami.Core/Chainloader.Status.cs`, `WriteStatus` — best-effort, a failed write never fails a reload.)

## reload-history

```bat
nami reload-history com.example.mymod "C:\Games\MyGame"
```

Renders the `nami/reload-history.json` ring (last 50 entries: `{ modId, from, to, success, error, durationMs, at }`), filtered to one mod id. Read-only.

Expected output:

```text
2026-09-10T12:00:00.0000000+00:00 com.example.mymod 1->2 ok 21ms
2026-09-10T11:00:00.0000000+00:00 com.example.mymod 0->1 FAIL 5ms <error text>
```

No history file prints `no reload history`, exit 1. A mod with no entries prints `no reload history for '<id>'`, exit 0. (`src/Nami.Cli/Commands/ReloadHistoryCommand.cs`.)

## help

```bat
nami help
```

Also `nami --help` and `nami -h`. Prints the command list (same table as the top of this page, short form). Unknown commands print `nami: unknown command '...'` then the same help. (`src/Nami.Cli/Program.cs`, `Help`, `Unknown`.)

## Sources

- Command dispatch and all output text: `src/Nami.Cli/Program.cs`
- `install`, `pack`, freshness, obsolete files, artifact install: `src/Nami.Cli/Stager.cs`
- `install` wrapper: `src/Nami.Cli/Commands/InstallCommand.cs`
- `pack` wrapper: `src/Nami.Cli/Commands/PackCommand.cs`
- `launch set` and `launch`: `src/Nami.Cli/Commands/LaunchCommand.cs`
- `create`: `src/Nami.Cli/Commands/CreateCommand.cs`
- `run`: `src/Nami.Cli/Commands/RunCommand.cs`
- Auto-detect and helper list: `src/Nami.Cli/GameLocator.cs`
- Boot command and required files: `src/Nami.Cli/Launcher.cs`
- Shortcuts: `src/Nami.Cli/ShortcutGenerator.cs`
- `inex`: `src/Nami.Cli/Commands/InexCommand.cs`, boot side in `native/loader/inex_bootstrap.cpp`
- `nmod`: `src/Nami.Cli/Commands/NmodCommand.cs`, `src/Nami.Core/Plugins/NamiPackage.cs`
- `reload`: `src/Nami.Cli/Commands/ReloadCommand.cs`
- `status`: `src/Nami.Cli/Commands/StatusCommand.cs`, writer `src/Nami.Core/Chainloader.Status.cs`
- `reload-history`: `src/Nami.Cli/Commands/ReloadHistoryCommand.cs`
- `interop` reader: `src/Nami.Interop/Il2CppMetadata.cs`
