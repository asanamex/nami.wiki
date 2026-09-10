# FAQ

Short answers. Each one says what to do next.

## 1. Can I get banned for this?

Nobody can promise safety. Nami injects code into the game process. Anti cheat systems are allowed to dislike that.

Steps to stay safe:

1. Play offline and single player for your first Nami sessions.
2. For online or anti cheat titles, either do not inject or launch clean without Nami.
3. Nami cannot make injection undetectable and does not try to hide.

Expected output: no ban promise exists because none can be kept. This matches `TUTORIAL.md` section 0 and section 5.

## 2. My antivirus flags `nami_boot.exe`. Is it a virus?

That is the expected heuristic hit for the injection technique: suspended launch plus remote thread. Debuggers and legit tooling trigger the same hit.

Steps:

1. Allow the file in your antivirus, or stop here and do not use Nami.
2. Never disable your antivirus wholesale for a mod loader.

Source: `TUTORIAL.md` section 0.

## 3. Does Nami slow my game down?

With no mods, the cost is the injection plus a per frame hook that costs two atomic reads when idle. That idle cost was verified stable over thousands of ticks in game.

Steps when frames drop:

1. Suspect mods first. Mods cost whatever the mods do.
2. Open `nami.log`. Read the `profiler` source lines for exact per mod timings.
3. Turn off the heaviest mod and compare.

Source: `TUTORIAL.md` section 5, profiler summary in `src/Nami.Core/Chainloader.cs`, interval in `src/Nami.Core/Configuration/NamiConfig.cs`.

## 4. Where do mods come from?

From mod authors. There is no central Nami mod store.

Steps:

1. Get a loose mod DLL from its author.
2. Drop it directly into `<game>/nami/mods/`, top level, not subfolders.
3. Boot the game with Nami. Look for `Loaded <id> <version> (<file>)` in `nami.log`.
4. CLI users can also install `.nmod` packages with `nami nmod install`.

Expected output: the mod loads once and the `Loaded` line names it. Source: `src/Nami.Core/Chainloader.cs`.

## 5. How do I update Nami?

Steps:

1. Download the new release zip.
2. Extract it over `<game>/nami/`.
3. Boot once. Check the log head for the new version line.

Expected output: mods, config, logs, and markers survive. Framework files refresh. Source: `src/Nami.Cli/Stager.cs`, `TUTORIAL.md` section 5.

## 6. How do I uninstall Nami?

Steps:

1. Delete `<game>/nami/`.
2. Delete your shortcut or batch file if you made one.

Expected output: the game is exactly as before. Nami touches only that one folder. Verify against your backup if you want to be thorough. Source: `TUTORIAL.md` section 0.

## 7. Which platforms work?

Windows 10 or 11 on x64. That is it today.

| Platform | Status |
|---|---|
| Windows 10/11 x64, Unity Mono games | Works |
| Windows 10/11 x64, Unity IL2CPP games | Works |
| Linux, Steam Deck, Mac | Not yet |

How to tell Mono from IL2CPP: open the game folder. A `*_Data/Managed/` folder with no `GameAssembly.dll` means Mono. A `GameAssembly.dll` next to the exe means IL2CPP. Source: `TUTORIAL.md` section 0.

## 8. Can I use Nami in multiplayer or on anti cheat games?

Assume no. See question 1.

Steps:

1. Prefer offline single player.
2. For Steam titles that need online, `nami launch steam` runs injected with full Steam context (in-game status, overlay). Set the id first with `nami launch set --steam-id <appid>`.
3. For protected (anti-cheat) games, do not inject at all — launch clean from Steam. There is no uninjected relay lane; Nami never hides injection.

Source: `src/Nami.Cli/Commands/LaunchCommand.cs`, `src/Nami.Core/Configuration/NamiConfig.cs`.

## 9. The game updated and mods broke. What now?

Normal. Game updates change game code that mods and hooks target.

Steps:

1. Wait for mod updates.
2. Read `nami.log`. Member not found errors after a game patch mean exactly this.
3. Do not edit game files to force old mods back.

Source: `TUTORIAL.md` section 5.

## 10. Can I take donations or sell my mod?

Yes to donations and videos. No to selling without written permission. Nami is proprietary under `LICENSE.md`. Details in `COMMERCIAL.md`.

| Scenario | Allowed? |
|---|---|
| Free mod supported by Patreon | Yes |
| Free mod with optional donations | Yes |
| YouTube or Twitch creator monetizing videos featuring the mod | Yes |
| Paid modpack containing a Nami mod | Permission required |
| Developer building and commercially distributing a game using Nami | Permission required |
| Studio using Nami internally | Permission required |
| Paid game shipping with a free Nami mod | Permission required |

Table source: `LICENSE.md` section 8. Sections 3 and 4 withhold all commercial exploitation without prior written permission. Each grant is agreed separately.

Steps to ask for commercial permission:

1. Open an issue at `https://github.com/asanamex/nami/issues` titled `Commercial license request: <your mod or product>`.
2. Describe what you are selling, where, and for how much.
3. Wait for written approval before you charge anything.

Source: `COMMERCIAL.md`.

## 11. Do I need to credit Nami in my mod?

Yes for public mods. Any publicly distributed mod made using Nami must state it was made using Nami and include the required attribution.

Steps:

1. Add the Nami credit line to your mod page or readme.
2. Keep the credit in every public release.

What credit does not do: it implies no endorsement either way, and it grants no trademark rights beyond attribution. Source: `LICENSE.md` sections 2, 5, 6, summarized in `COMMERCIAL.md`.

## 12. The game opens but Nami never boots. What is the 60 second check?

Steps:

1. Confirm `native/nami_boot.exe` and `native/nami_loader.dll` exist.
2. Check `nami.json` names the right exe. Auto detect picks the largest exe and sometimes grabs a crash handler.
3. Check antivirus quarantine.
4. Open `nami.log`. No `[boot]` block means Nami never injected.

Full table for this and 19 more symptoms: see `Troubleshooting.md` section 3.

## 13. How do I reload a mod without restarting the game?

Rebuild the DLL into `nami/mods/` (subfolders count too) and keep playing. Nami prepares the new version privately, validates it, and swaps it in atomically — the game never restarts and scene state never resets. Plain mod fields reset (new instance); JSON state in `Context.State` migrates via `MigrateState`.

Steps:

1. Rebuild into `nami/mods/` (or run `nami reload <modId> [--source <dll>]` to queue the same path from a script).
2. Watch `nami.log` for `Reloaded '<id>' gen N -> gen M`.
3. Check `nami status` for the new generation row and `nami reload-history <mod>` for the attempt record.

If the new version is broken, the old one keeps serving — a failed candidate never unloads the last-known-good generation. A crashing new version quarantines only its own generation; recovery is another reload, never an automatic rollback. No `status.json` while the game runs means no live runtime yet.

Source: `src/Nami.Core/Chainloader.cs` (coordinator), `src/Nami.Core/Chainloader.Status.cs`, `src/Nami.Cli/Commands/ReloadCommand.cs`. Full behavior: [[Configuration]] section 9, commands: [[CLI-Reference]].

UNVERIFIED: download URLs for future release zips and any central mod listing that may appear later. Today there is no Nami run mod store, per `TUTORIAL.md` section 5.
