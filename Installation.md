# Installation

Goal: Nami booting next to your game, proved by log lines you read yourself. No coding. No build tools. About 10 minutes.

How Nami stays safe: it creates exactly one new folder, `<game>/nami/`, and never changes your game files. Deleting that folder uninstalls everything.

## Before you start: what you need

| Need | Details | How to check |
|---|---|---|
| Windows 10/11 x64 | Only supported platform | Settings: System: About |
| A Unity game (Mono or IL2CPP) | Any Unity game on Windows x64 | See step 0 below |
| `nami-1.0.2.zip` | About 150 MB, from the [releases page](https://github.com/asanamex/nami/releases) | File exists in Downloads |
| Backup of the game | A copy of the game folder, or ability to re-download | Second copy exists, or Steam/GOG verify available |
| No Doorstop proxy in the game folder | `winhttp.dll` or `doorstop_config.ini` with `enabled=true` conflicts with Nami | Game folder has neither file |

**Step 0. Find out which Unity type your game is.** Open the game folder and look:

| What you see | Game type | What it changes for you |
|---|---|---|
| `YourGame_Data/Managed/` exists, no `GameAssembly.dll` | Mono | Nothing. Install is identical. |
| `GameAssembly.dll` next to the exe, plus `YourGame_Data/il2cpp_data/` | IL2CPP | Nothing. Install is identical. A few log lines differ. |

**Play offline first.** Nami injects code into the game process. No one can promise an anti-cheat system will like that. Offline single-player is the safe zone for your first sessions.

**If your antivirus flags `nami_boot.exe`:** this is expected. The flag is for the injection technique (suspended launch plus remote thread). This is the same technique debuggers use. Either allow the file or stop here. Never turn off your antivirus for a mod loader.

## Path A: setup wizard (recommended, no build tools)

The release zip holds `InstallNami.exe` at its root, next to `manifest.json`, `native/`, and `dotnet/`. Double-click it and answer 5 questions. That is the whole install.

1. Extract `nami-1.0.2.zip` anywhere (Downloads is fine). Keep all extracted files together: the wizard needs its payload (`manifest.json` + `native/nami_boot.exe`) beside it. Separating the exe prints `installer payload not found beside InstallNami.exe`.
2. Double-click `InstallNami.exe`.
3. Step 1, find your game: type the game folder path, or pick from your installed Steam games (default library only, read from `steamapps\common`; the Steam app id is auto-detected from `appmanifest_*.acf`).
4. Step 2, confirm the game executable: pick the real game exe, not a crash handler or updater.
5. Step 3, Steam or offline: Steam games run with full Steam context (in-game status, overlay); anything else just runs. The choice is saved to `nami.json` (`gameExe`, `steamAppId`) and the id is synced to `steam_appid.txt`.
6. Step 4, install: the wizard copies the framework into `<game>/nami/`, writes `nami.json`, and writes `launchNami.exe` + `run-with-nami.bat` shortcuts.
7. Step 5, done: the wizard offers to launch the game now (Steam mode needs the Steam client running first).

Expected result: `<game>/nami/` exists with `mods/` inside, double-clicking `launchNami.exe` starts the game with Nami, and `nami.log` shows the boot block (same check as Path B step 6).

Repair or upgrade later by re-running the `InstallNami.exe` copy inside `<game>/nami/` — same answers, fresh framework files, your mods and config untouched.

## Path B: manual unzip (same zip, by hand)

Every step states its expected result. Go slowly. Each step takes seconds.

### Step 1. Back up the game

1. Copy the whole game folder to a second location.
2. Skip this only if you can re-download the game quickly.

Expected result: two copies of the game exist, or you confirmed you can re-download.

### Step 2. Unzip into place

1. Open `nami-1.0.2.zip`. Inside is the *contents* of a `nami/` folder (flat framework layout: `native/`, `dotnet/`, managed DLLs, plus a `manifest.json` of SHA-256 hashes, plus `InstallNami.exe` at the zip root) — there is no `nami/` folder in the zip itself.
2. Create a `nami/` folder directly inside the game folder, next to the game exe, extract the zip into it, then create an empty `mods/` folder inside:

```
YourGame/
  YourGame.exe
  YourGame_Data/
  nami/                  <-- create this, extract the zip into it
    Nami.Runtime.dll
    Nami.Core.dll
    native/nami_boot.exe
    native/nami_loader.dll
    dotnet/              <-- bundled .NET, you do nothing with it
    manifest.json        <-- hash manifest, leave it alone
    mods/                <-- create empty
```

Expected result: `<game>/nami/mods/` exists and is empty. Nothing else in the game folder changed.

### Step 3. Tell Nami which exe is the game

1. Create the file `<game>/nami/nami.json`.
2. Put this inside it, with your real exe name and your real path:

```json
{
  "gameExe": "C:\\Games\\YourGame\\YourGame.exe"
}
```

3. Note the double backslashes. JSON paths need them.

Why this matters: without this line Nami guesses the largest `.exe`, which is sometimes a crash handler. Then "nothing happens" in confusing ways. This one line removes that whole problem.

Expected result: the file `<game>/nami/nami.json` exists and names your game exe.

### Step 4. Add mods (or skip)

1. For a first test, skip this step entirely. Nami boots fine with zero mods.
2. Booting with zero mods proves the machinery before any mod is involved.
3. When you have mod DLLs later, drop the loose `.dll` files straight into `<game>/nami/mods/`. Not into subfolders.

Expected result: `nami/mods/` is still empty (first test), or holds loose `.dll` files at the top level.

### Step 5. Boot it

1. Open a terminal in `<game>/nami/native/`.
2. Run this command, with your real paths, keeping the quotes:

```bat
nami_boot.exe "C:\Games\YourGame\YourGame.exe" "C:\Games\YourGame\nami\native\nami_loader.dll"
```

3. The game window should open the way it always does.

What is happening: the game starts paused for a moment, Nami loads, then the game resumes and plays normally.

Expected result: the game window opens and plays normally.

### Step 6. Confirm it worked (read the log)

1. While the game runs, open `<game>/nami/nami.log` in a text editor.
2. Look for the boot block:

```
[boot]        Nami managed runtime booting (nami_root=...\nami)
[boot]        clr=10.0.10 os=Microsoft Windows ... arch=X64
[boot]        chainloader activated: 1 plugin(s) loaded
```

3. With zero mods the count reads `0 plugin(s)`. That is still a pass.
4. If a mod is present, you should also see one `Loaded <id> <version> (<file>)` line per mod.
5. Close the game normally when done. The log stays on disk.

Expected result: you see the boot block above in `nami.log`. That is proof Nami ran.

### Step 7. Make a double-click shortcut (optional)

1. Create a file named `Start with Nami.bat` next to the game exe.
2. Put the same command from step 5 inside it, with your real paths.
3. Double-click it whenever you want mods.

Note: starting the game exe directly always boots it clean and unmodded. That is useful for comparison when something looks off.

Expected result: double-clicking the `.bat` starts the game with Nami. Starting the exe starts it without Nami.

## First-boot log anatomy (what each line means)

A healthy boot with one sample mod looks like this (timestamps removed for clarity):

```
[INFO ] [boot] Nami managed runtime booting (nami_root=...\nami)
[INFO ] [boot] attaching Tide bridge...
[INFO ] [boot] Tide bridge OK: Unity Debug.Log executed on the game main thread
[INFO ] [chainloader] Loaded dev.nami.samples.tideprobe 0.1.0 (TideProbe.dll)
[INFO ] [dev.nami.samples.hello] HelloNami update tick 120 (running on .NET 10.0.10)
```

| Line | Meaning | What to do |
|---|---|---|
| `Nami managed runtime booting` | Nami injected and its .NET runtime is starting | None. This is the key pass/fail line. |
| `attaching Tide bridge...` then `Tide bridge OK` | The game bridge connected and ran game code once | None. If missing on a Mono title, see [[Troubleshooting]]. |
| `Loaded <id> <version> (<file>)` | One mod loaded, with its id and version | None. Missing means the mod was not found: check step 4. |
| `update tick 120 (running on .NET ...)` | The mod's per-frame loop is alive | None. This proves mods are ticking. |

On IL2CPP titles the executor needs a visible game window first, so bridge lines can appear slightly later. Game-call failures add detail to `nami/native/nami-tide.log`.

If the `[boot]` block is missing entirely, Nami never injected. Work through [[Troubleshooting]] top to bottom.

## Path C: the CLI path (build from source)

Do this only if you want the `nami` command (one-line install and launch, mod scaffolding, health checks) or if you plan to write mods. Players who finished Path A can stop here.

1. Install [.NET SDK 10.0+](https://dotnet.microsoft.com/download). For the native injector also install CMake 3.20+, Ninja, and a C++17 compiler.
2. Build everything from the repo root:

```bat
:::: everything (src + tests + fixtures + samples + Wave.Bench + launch-shim)
dotnet build Nami.slnx

:::: native injector + loader
cmake -S native -B native/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build native/build
```

Expected result: both builds finish with no errors.

3. Then, from the repo root, use these commands:

| Command | What it does |
|---|---|
| `nami install "C:\path\to\YourGame"` | Stages a Nami root into the game folder from build outputs |
| `nami launch set "C:\path\to\YourGame\YourGame.exe" "C:\path\to\YourGame"` | Remembers the game exe once (add `--steam-id <appid>` for Steam titles) |
| `nami launch "C:\path\to\YourGame"` | Runs the game with Nami injected |
| `nami create "C:\path\to\YourGame"` | Writes a double-clickable shortcut plus batch file into the nami root |
| `nami run "MyFirstMod\MyFirstMod.csproj" "C:\path\to\YourGame"` | Builds a mod project, stages it into `nami/mods`, launches |
| `nami doctor "C:\path\to\YourGame"` | Health check of an install (see below) |

Two behaviors that surprise people, both deliberate:

- Stage refuses stale build outputs (a Debug tree newer than Release, or native binaries older than their C++ sources) instead of silently booting old code. Rebuild Release outputs and retry.
- Every stage deletes retired root-level `nami_loader.dll` copies (an old layout left one next to the managed DLLs, where it hijacks loading).

4. Check your install with `nami doctor`. Healthy output includes these lines:

| Line | Meaning |
|---|---|
| `layout   : current` | Folder layout is current. `OBSOLETE` means a retired file is present: delete it. |
| `bootguard: normal` | No crash marker. `SAFE MODE` means a previous boot crashed: Nami boots the game clean until it auto-clears after 3 clean boots, or delete `nami/safe-mode` to restore now. |

Full command list with flags: [[CLI-Reference]].

## Upgrading Nami

1. Download the new `nami-1.0.2.zip` (new version number) from the [releases page](https://github.com/asanamex/nami/releases).
2. Easiest: extract it anywhere and run its `InstallNami.exe`, pointing at the same game folder (repair/upgrade entry point). Or re-extract it over `<game>/nami/` by hand, letting files overwrite.
3. Your mods, config, logs, and markers survive. Framework files refresh.
4. Boot once and check the log head for the new version line.

Expected result: the log shows the new version. Your mods are still in `nami/mods/`.

| Keeps | Refreshes |
|---|---|
| `nami/mods/` (your mods) | Nami DLLs (`Nami.*.dll`) |
| `nami/nami.json` (your config) | `native/` injector and loader |
| `nami/nami.log` and markers | `dotnet/` runtime tree |

## Uninstalling Nami

1. Delete `<game>/nami/`.
2. Delete your shortcut or `.bat` file if you made one.
3. Optionally verify the game folder matches your backup (or verify files through Steam/GOG).

Expected result: the game folder looks exactly as before Nami. Starting the exe boots the plain game.

That is everything Nami ever created. There is nothing else to clean.

## If something looks wrong

| Symptom | Where to look first |
|---|---|
| Game opens, log has no `[boot]` block | Re-check the step 5 paths letter by letter. Confirm `native/nami_boot.exe` and `native/nami_loader.dll` exist. Check antivirus quarantine. |
| Game opens clean, log ends before mods load | Look for a `safe-mode` file in `nami/`. See [[Troubleshooting]]. |
| `Loaded` line missing for your mod | DLL must sit directly in `nami/mods/`. See [[Troubleshooting]]. |
| Anything else | [[Troubleshooting]] answers almost everything with `nami/nami.log` plus `nami/native/nami-tide.log`. |

## What next

- Run the bundled sample mod: with the CLI, `nami run "samples\HelloNami\HelloNami.csproj" "<game>"`. Without it, place the compiled `HelloNami.dll` in `nami/mods/` by hand.
- Write your own mod: [[First-Mod]].
- Share your mod with others: [[Distribution]].
- How Nami works inside: [architecture](https://github.com/asanamex/nami/blob/master/docs/architecture.md).

## Sources (repo files this page was verified against)
- `tools/nami-setup/Program.cs`: the 5-step wizard (Steam picker via `steamapps\common` + `appmanifest_*.acf`, repair entry point).

- [TUTORIAL.md](https://github.com/asanamex/nami/blob/master/TUTORIAL.md): all 7 zip steps, log block, CLI commands, upgrade and uninstall rules.
- `native/injector/injector_exe.cpp`: `nami_boot <game.exe> <loader.dll>` usage.
- `src/Nami.Cli/Launcher.cs`: boot file locations and the injected-launch message.
- `src/Nami.Cli/Stager.cs`: staged layout, stale-output refusal, retired file cleanup.
- `src/Nami.Cli/Program.cs`: `nami doctor` layout and bootguard lines.
- `native/core/bootguard.cpp`: safe-mode auto-clears after 3 clean boots.
- [docs/tide.md](https://github.com/asanamex/nami/blob/master/docs/tide.md): representative in-game log lines.
- [README](https://github.com/asanamex/nami): beta status, Windows x64 scope.
