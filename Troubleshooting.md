# Troubleshooting

This page fixes the common failures. Work top to bottom. Check the logs first, then find your symptom in the table.

Rule 1: the log is always right. Rule 2: fix one thing at a time, then boot again.

## 1. Log anatomy: where Nami writes what

Nami keeps all logs inside the nami folder. Open them with Notepad while the game is running or after it closes.

| File | Where | What it holds |
|---|---|---|
| `nami.log` | `<game>/nami/nami.log` | Main log. Boot block, mod load lines, quarantine notes, profiler summaries. Start here always. |
| `nami-tide.log` | `<game>/nami/native/nami-tide.log` | Game call failures. Tide member lookups, hook install results, native side errors. Read this for game call failures. |
| `nami-loader.log` | `<game>/nami/native/nami-loader.log` | Native loader steps. Written by `nami_loader.dll` at boot. Read this when `nami.log` has no boot block. Source: `native/loader/loader_main.cpp`. |
| `nami-crash.log` | `<game>/nami/nami-crash.log` | Crash records. One line per hard fault: time, stage, code, address, thread. Written by the boot guard. Source: `native/core/bootguard.cpp`. |
| `status.json` | `<game>/nami/status.json` | Live generation table. Written on lifecycle transitions only. Read with `nami status`. Missing means no live runtime. Source: `src/Nami.Core/Chainloader.Status.cs`. |
| `reload-history.json` | `<game>/nami/reload-history.json` | Last 50 reload attempts with per-attempt errors. Read with `nami reload-history <mod>`. |
| `nami-inex.log` | `<game>/nami/native/nami-inex.log` | Legacy lane log. Only exists if you staged BepInEx with `nami inex`. Source: `native/loader/inex_bootstrap.cpp`. |

Log sources inside `nami.log` (the word in brackets at the line start):

| Source | Meaning |
|---|---|
| `[boot]` | Managed runtime boot. Look for `Nami managed runtime booting (nami_root=...)` then a `clr=` line. Source: `src/Nami.Runtime/Boot.cs`. |
| `chainloader` | Mod loading. Look for `Loaded <id> <version> (<file>)` per mod. Source: `src/Nami.Core/Chainloader.cs`. |
| `profiler` | Per mod timing summaries, about every 30 seconds. Format: `mod '<id>' gen=<n> ...`. Source: `src/Nami.Core/Chainloader.cs`, interval from `ProfilerConfig.SummaryIntervalSeconds` in `src/Nami.Core/Configuration/NamiConfig.cs`. |
| `safe-mode` text | Not a log source. A marker file. See section 2. |

How to read a failure, in order:

1. Open `<game>/nami/nami.log`. Look at the last 30 lines first.
2. If there is no `[boot]` block, open `<game>/nami/native/nami-loader.log`. The native side never got far enough.
3. If the failure names a game class or method, open `<game>/nami/native/nami-tide.log` for the native detail.
4. If the game crashed, open `<game>/nami/nami-crash.log` plus check for the `safe-mode` marker.

## 2. Boot guard markers and the 3 boot rule

Two small files in `<game>/nami/` control crash recovery. Source: `native/core/bootguard.h`, `native/core/bootguard.cpp`.

| Marker | Meaning |
|---|---|
| `boot-pending` | A Nami boot is in progress. Written at boot start with the current stage. Deleted by the managed runtime once it is ticking (see `src/Nami.Runtime/Boot.cs`). If it is still there, the last boot crashed mid boot. |
| `safe-mode` | The last boot crashed. While it exists, the loader skips native stages and the game boots clean and unmodded. It holds a reason line plus a boots remaining count. |

The 3 boot rule:

1. A hard crash writes one line to `nami-crash.log` and writes `safe-mode` with count 3. Constant: `kSafeBootsRemaining = 3` in `native/core/bootguard.cpp`.
2. Each clean boot consumes one count. The file is deleted at 0. Then Nami is fully back.
3. Expected output: after 3 clean boots, `safe-mode` is gone. Smoke test `TestBootGuardFiles` in `native/smoke/smoke_main.cpp` checks exactly this.
4. To restore Nami now instead of waiting: delete `<game>/nami/safe-mode` by hand, then boot again.

Only hard faults trip the guard: access violation, illegal instruction, stack overflow, heap corruption, and similar codes. Catchable C++ and .NET exceptions pass through untouched and never mark safe mode. Source: `CrashHandler` in `native/core/bootguard.cpp`.

Check state fast with the CLI:

1. Run `nami doctor "C:\path\to\YourGame"`.
2. Read the `bootguard:` line. It says `normal`, or `SAFE MODE`, plus `boot-pending` notes. Source: `src/Nami.Cli/Program.cs`, `Doctor`.

## 3. Symptom table

Find your symptom. Do the fix. Then check the verifying log line.

| # | Symptom | Cause | Fix | Verifying log line |
|---|---|---|---|---|
| 1 | Game opens but `nami.log` has no `[boot]` block | Nami never injected. Wrong exe path, antivirus removed a file, or stale root. | 1. Re check the boot command paths letter by letter. 2. Confirm `native/nami_boot.exe` and `native/nami_loader.dll` exist. 3. Check antivirus quarantine. | `[boot] Nami managed runtime booting (nami_root=...)` appears in `nami.log`. Source: `src/Nami.Runtime/Boot.cs`. |
| 2 | Game opens clean, log ends before mods load, game has no mods | Safe mode from an earlier native crash. The loader skipped Nami on purpose. | 1. Look for `<game>/nami/safe-mode`. 2. Read `<game>/nami/nami-crash.log` for the stage and code. 3. Delete `safe-mode` to restore now, or boot clean 3 times. | `bootguard: SAFE MODE` in `nami doctor` output. `safe-mode` file holds `reason:` plus a count. Source: `src/Nami.Cli/Program.cs`, `native/core/bootguard.cpp`. |
| 3 | `Loaded` line missing for your mod | Mod not discovered. DLL is in a subfolder, or `enabledPlugins` in `nami.json` excludes it. | 1. Put the loose DLL directly in `nami/mods/`, top level only. 2. Set `enabledPlugins` to empty (means all load) or add your id. 3. Look for a load error naming the file. | `Loaded <id> <version> (<file>)` from source `chainloader` in `nami.log`. Source: `src/Nami.Core/Chainloader.cs`. |
| 4 | Mod loads then disappears from later ticks, game keeps running | Quarantine tripped. The mod threw in `OnUpdate` past the threshold. Default threshold is 5. | 1. Read the `Quarantining plugin` line for the reason. 2. Fix the mod code. 3. Reboot. The game surviving is the feature working. | `Quarantining plugin '<id>' after <n> consecutive failures: <reason>` from source `chainloader`. Source: `src/Nami.Core/Chainloader.cs`, threshold `QuarantineThreshold` in `src/Nami.Core/Configuration/NamiConfig.cs`. |
| 5 | `TideException ... code -1` | Member not found or invalid args. Wrong assembly, class, member spelling, case, or arg count. Common after a game update. | 1. Check names against the game version. 2. Read `nami-tide.log` for the native detail. | `TideException` with `Code` `-1` means not found or invalid. Source: `src/Nami.Tide/Tide.cs` (`Code` docs: 0 ok, -1 not found or invalid, -2 Mono exception, -3 pump). |
| 6 | `TideException ... code -2` | The game method was found but it threw inside the game. | 1. Read the detail text after the colon in the exception message. 2. Fix the call args or call timing. | `IsMonoException` is true when `Code == -2`. Source: `src/Nami.Tide/Tide.cs`. |
| 7 | `TideException ... code -3`, or `no game window yet` | No main thread pump yet. On IL2CPP titles the executor needs a visible game window. | 1. Retry after the game window exists. 2. Call `Tide.EnsureReady()` first and wait for true. | `IL2CPP hook ... failed: main-thread executor unavailable (no game window yet? retry after the window exists / Tide.EnsureReady())`. Source: `src/Nami.Wave/Wave.Il2Cpp.cs`. |
| 8 | `detour refused` or hook returns null in `nami-tide.log` | Method prologue too short or unsafe to patch. Nami refused rather than corrupt code. | 1. Do not force it. 2. That specific hook is unsupported on this title. Hook a caller instead. | Refusal when the prologue has relative or indirect control flow, or ends the block too early. Source: `src/Nami.Wave/Internal/Detour.cs` (`TryDecode` returns null). |
| 9 | `nami install` says `refusing to stage stale build outputs` | Mixed trees from source builds. A Debug tree is newer than Release, or native binaries are older than C++ sources. | 1. Rebuild Release outputs. 2. Retry. Or install `--from` the release zip. | Error text `refusing to stage stale build outputs` plus the file list. Source: `src/Nami.Cli/Stager.cs`. |
| 10 | `nami doctor` says `layout : OBSOLETE nami_loader.dll` | Old layout. A retired root level `nami_loader.dll` sits next to managed DLLs and hijacks loading. | 1. Delete `<game>/nami/nami_loader.dll` (root level only). 2. Keep `native/nami_loader.dll`. | `layout : OBSOLETE ... shadow-load risk`. Source: `src/Nami.Cli/Program.cs`, list `ObsoleteRootFiles` in `src/Nami.Cli/Stager.cs`. |
| 11 | `nami doctor` says `launcher : MISSING ...` | Boot files missing. Antivirus removal or half copied zip. | 1. Re extract the release zip over `nami/`. 2. Check antivirus quarantine. | `launcher : complete` when fixed. Source: `Launcher.MissingRootFiles` in `src/Nami.Cli/Launcher.cs`, reported in `src/Nami.Cli/Program.cs`. |
| 12 | Wrong game boots, or a crash handler or launcher boots instead of the game | Auto detect picked the wrong exe. Default is the largest exe, which is sometimes a crash handler. | 1. Run `nami launch set "C:\path\to\YourGame\YourGame.exe" "C:\path\to\YourGame"`. 2. Boot again. | `game exe : <your path>` in `nami doctor`. Auto detect logic skips helpers like installers and launchers. Source: `src/Nami.Cli/GameLocator.cs`, `src/Nami.Cli/Commands/LaunchCommand.cs`. |
| 13 | `nami inex ...` does nothing, BepInEx never loads | Legacy lane is staged but not enabled, or payload missing. The sentinel file is the switch. | 1. Run `nami inex status`. 2. If it says disabled, run `nami inex enable`. 3. Mods go in `nami/inex/BepInEx/plugins`. | `nami inex status` shows `payload staged (enabled)` plus `last inex run` tail from `native/nami-inex.log`. Source: `src/Nami.Cli/Commands/InexCommand.cs`. |
| 14 | Steam build boots oddly, overlay missing, or online modes complain | Default launch is offline injection with no Steam context. | 1. Run `nami launch set --steam-id <appid>`. 2. Use `nami launch steam`. 3. For anti cheat games, do not inject at all. | `steam context: app <id>` in CLI output; Steam shows you in-game. With no app id anywhere, steam mode fails instead of launching context-less. Source: `src/Nami.Cli/Commands/LaunchCommand.cs`. |
| 15 | Game updated, mods broke, member not found errors everywhere | Normal. Game updates change game code that mods and hooks target. | 1. Wait for mod updates. 2. Check `nami.log` for member not found lines. 3. Do not downgrade game files by hand. | `TideException` code `-1` lines right after a game patch. See row 5. |
| 16 | Updated Nami, old behavior persists | Old files cached. Something kept the old framework files. | 1. Re extract the new zip over `<game>/nami/`. 2. Boot once. 3. Check the log head for the new version line. | New `clr=` and boot lines in `nami.log`. Stage never touches `mods/`, `inex/`, logs, or markers. Source: `src/Nami.Cli/Stager.cs`. |
| 17 | `nami reload` says `unknown mod '...'` | Id typo, or the mod is a filename not a manifest id (validation uses assembly manifests, the same scan as `nami list`). | 1. Run `nami list` and copy the exact id. 2. Retry. Nothing was written: no bytes staged, no `.request` file. | `reload queued for '<id>' -> reload-requests/<id>.request`. Source: `src/Nami.Cli/Commands/ReloadCommand.cs`. |
| 18 | `nami status` says `no live runtime` | No `status.json`: the game is not running with Nami, or no lifecycle transition has happened yet. | 1. Launch the game with Nami. 2. Wait for the boot block in `nami.log`. 3. Retry. | `runtime version <n> updated <time>` table. Source: `src/Nami.Cli/Commands/StatusCommand.cs`, writer `src/Nami.Core/Chainloader.Status.cs`. |
| 19 | Rebuilt a mod, game keeps running the old version | Candidate failed validation: `OnLoad` threw, state migration failed, or `OnValidate()` returned false. By design the last-known-good generation keeps serving. | 1. Read the `Candidate for '<id>' rejected:` / `failed during OnLoad:` line in `nami.log`. 2. Run `nami reload-history <id>` for the `FAIL` entry with `durationMs` and error. 3. Fix the mod, rebuild. | `Reloaded '<id>' gen N -> gen M` after the fix; `nami status` shows the new `GEN` with `LAST ok`. A failed pass never unloads the good generation. |
| 20 | `nami status` shows `retiring:` rows that never clear | Old generation still draining (in-flight executions, uncooperative task, surviving resource) or ALC collection not yet observed. Blockers name the cause. | 1. Read the `blockers:` list: `N active execution(s)` drains on its own. 2. Task/timer survivors mean the mod did not honor `Context.Lifetime`, so fix the mod to cancel cooperatively. 3. Reclamation is observed best-effort, never forced: a stuck row is a diagnostic, not a hang. | Row clears when the drain finishes; `nami.log` shows the retirement outcome. Source: `src/Nami.Core/Chainloader.Status.cs`. |

## 4. Reading hook and patch failures

Hooks fail in two places. The table tells you which log to open.

1. Managed side (`nami.log`): Wave throws with the target name and code. Example: `IL2CPP hook of <target> failed (code <rc>)`. Fix step: if it says executor unavailable, do row 7. Else go to step 2.
2. Native side (`nami-tide.log`): the `tide_il2cpp_patch.cpp` logger appends the real reason. Fix step: read the last 20 lines and match the code. Source: `native/loader/tide_il2cpp_patch.cpp`, header `native/loader/tide_il2cpp_patch.h` (hook codes: -1 resolution or install failure, -3 executor unavailable).
3. Mono side hook refusal: short prologue or relative branch inside the patch window. There is no retry flag. Pick another hook point. Source: `src/Nami.Wave/Internal/Detour.cs`.
4. Game method threw (code -2): the hook installed fine but the target threw. Fix your args. Source: `src/Nami.Tide/Tide.cs`.

Steps for any `Wave` patch failure:

1. Copy the exact failing line from `nami.log`.
2. Open `nami-tide.log`. Copy the matching lines with the same target name.
3. Note the code: -1 (not found or unsafe), -2 (game threw), -3 (no window or pump yet).
4. Apply the matching row from section 3.
5. Boot again. Expected output: no exception line, and the mod `Loaded` line stays across ticks.

## 5. The report that gets fixed fastest

If none of this fits, bring this list:

1. Game name plus Unity version (Mono or IL2CPP: check for `GameAssembly.dll`).
2. What you expected.
3. What happened instead.
4. Last 30 lines of `nami.log`.
5. Last 20 lines of `nami-tide.log` for game call failures.
6. The `nami-crash.log` line plus `nami doctor` output for crashes.
7. Your `nami.json` content (remove nothing; it has no secrets).

UNVERIFIED: exact text of future `nami-loader.log` boot lines. The file path is verified in `native/loader/loader_main.cpp`. The line wording may change between builds, so match on stage names, not exact strings.
