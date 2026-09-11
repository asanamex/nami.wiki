# Nami Wiki: start here (60 seconds)

**What Nami is, in 3 lines:**

1. Nami is a mod loader for Unity games on Windows 10/11 x64.
2. It starts your game in a special way, then hosts a modern .NET 10 runtime inside the game process.
3. Your mods run on that runtime, each in isolation: one crashing mod disables itself, the game keeps playing.

**Key facts:** Nami works with Unity Mono and IL2CPP games. It never changes your game files: everything it needs lives in one new `<game>/nami/` folder. Deleting that folder uninstalls Nami completely.

**New in 1.0.2:** the release zip holds a double-click `InstallNami.exe` wizard ([[Installation]] Path A); mods reload as isolated generations without restarting ([[Configuration]] section 9, [[FAQ]] 13); `nami reload`, `nami status`, and `nami reload-history` drive and inspect the live game ([[CLI-Reference]]).

**New in 1.0.4:** the Tide bridge is on by default, so Tide mods work immediately after install; game calls made while it is off now fail cleanly instead of crashing ([[Configuration]] section 6).

## Read the pages in this order

| Page | Who it is for | What you get |
|---|---|---|
| [[Installation]] | Everyone, first | Nami installed and booting with your game, step by step |
| [[Demo-Mods]] | Anyone who wants working examples | Four tiny prebuilt mods to try in-game, no coding |
| [[First-Mod]] | Future mod authors | Your first tiny working mod, built and running in-game |
| [[Tide-Guide]] | Mod authors | How to read and change game state (the Tide bridge) |
| [[Wave-Guide]] | Mod authors | How to patch game methods (the Wave engine) |
| [[Configuration]] | Mod authors and players | Settings files, per-mod config, hot reload |
| [[CLI-Reference]] | Anyone using the `nami` command | Every command with examples |
| [[Distribution]] | Mod authors ready to share | How to package and share your mod |
| [[Troubleshooting]] | Anyone stuck | Symptom table: cause and fix for each common failure |
| [[FAQ]] | Everyone | Bans, antivirus, updates, uninstall, platform support |

## Your first 3 steps

1. Do [[Installation]] now. It takes a few minutes and needs no coding.
2. Then play your game once with Nami to prove it works with zero mods.
3. Then pick your path: try the [[Demo-Mods]], play with mods from their authors, or write your own starting at [[First-Mod]].

## Help make the engine better: test your games

Nami is verified on a handful of titles and every Unity build is a little different. The single most valuable thing you can do is run it against YOUR games and report back — working or broken, both count. See [[Verified-Games]] for the current list.

To report a title, [open an issue](https://github.com/asanamex/nami/issues/new) titled `Title: <game name>` and paste:

```
Nami version:
Unity version (from the game log or output_log.txt):
Mono or IL2CPP:
What you tried (boot / SlowMo toggle / demo mod / your own mod):
What happened:
nami/nami.log lines around the problem (last ~30):
```

No account beyond a free GitHub login, no coding, no logs longer than asked. Confirmed reports get added to [[Verified-Games]] so the next player knows what to expect.

## Status and license (one line each)

- Status: beta. Expect rough edges and report them: [issues](https://github.com/asanamex/nami/issues).
- License: source-available, free for personal and noncommercial use, paid use needs permission: [LICENSE](https://github.com/asanamex/nami/blob/master/LICENSE.md) and [COMMERCIAL](https://github.com/asanamex/nami/blob/master/COMMERCIAL.md).

## Project links

- [Main repo](https://github.com/asanamex/nami): code, releases, issue tracker.
- [Full install tutorial](https://github.com/asanamex/nami/blob/master/TUTORIAL.md): the long version of [[Installation]] with FAQ.
- [Modding guide](https://github.com/asanamex/nami/blob/master/docs/modding.md): writing mods, Tide, config, CLI.
- [Architecture](https://github.com/asanamex/nami/blob/master/docs/architecture.md): how the loader, runtime host, and bridges fit together.
- [Tide reference](https://github.com/asanamex/nami/blob/master/docs/tide.md): the game bridge in full detail.
- [Wave reference](https://github.com/asanamex/nami/blob/master/docs/wave.md): the patching engine in full detail.
