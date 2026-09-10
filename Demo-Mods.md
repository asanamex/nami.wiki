# Demo Mods

Four tiny working mods to try before writing your own. Sources: [nami-demo](https://github.com/asanamex/nami-demo). Compiled DLLs: [demo release v1.0.1](https://github.com/asanamex/nami-demo/releases/tag/v1.0.1) (`nami-demo-mods-1.0.1.zip`, 4 DLLs).

## Prerequisites

- Windows 10/11 x64, a Unity game (Mono or IL2CPP).
- Nami 1.0.4 installed: extract the `nami-1.0.4.zip` release file next to its `InstallNami.exe`, run `InstallNami.exe` inside the game folder (creates `<game>/nami/`).
- Tide mods (SlowMo, FpsOverlay) work out of the box: the bridge is on by default since Nami 1.0.4 (only needed `"enableMonoBridge": true` on older installs).
- .NET SDK 10.0+ only if you build from source (option A below).

## Install (either option)

**Option A — build from source, one mod at a time** (builds the mod, stages the DLL into `<game>/nami/mods/`, launches the game):

```bat
nami run "SlowMo\SlowMo.csproj" "C:\Games\YourGame"
```

**Option B — prebuilt DLLs:** download `nami-demo-mods-1.0.1.zip` from the [demo release](https://github.com/asanamex/nami-demo/releases/tag/v1.0.1) and drop the 4 DLLs into `<game>/nami/mods/`. Nothing else is needed (`Nami.Sdk.dll` already ships with every Nami install).

Watch `<game>/nami/nami.log` while the game runs.

## SlowMo — slow motion on a keypress

Toggles `Time.timeScale` 1.0 / factor on F8 (Tide mod). Run: `nami run "SlowMo\SlowMo.csproj" "C:\Games\YourGame"`. Success in `nami.log`:

```
[demo.nami.slowmo] SlowMo loaded: press key 289 to toggle timeScale 1.0/0.3. Tide available: True
[demo.nami.slowmo] SlowMo ON: timeScale=0.3
```

## FpsOverlay — FPS and camera readout

Logs FPS plus `Camera.main` name/position every 5 seconds (Tide mod; FPS works without Tide). Run: `nami run "FpsOverlay\FpsOverlay.csproj" "C:\Games\YourGame"`. Success in `nami.log`:

```
[demo.nami.fpsoverlay] FpsOverlay loaded: logging every 5s. Tide available: True
[demo.nami.fpsoverlay] FpsOverlay: 60 fps | camera='MainCamera' pos=12.3,4.5,6.7 (tick 301)
```

## SkipSplash — skip a method via Wave

A Wave prefix that returns `false` to skip a config-driven target; the default target is the in-mod stand-in `FakeSplash.Show`, so it works in any game with no game code involved. Run: `nami run "SkipSplash\SkipSplash.csproj" "C:\Games\YourGame"`. Success in `nami.log`:

```
[demo.nami.skipsplash] SkipSplash loaded: prefix on Nami.Demo.SkipSplash.FakeSplash.Show (skip=True)
[demo.nami.skipsplash] SkipSplash: splash skipped by prefix (total skips=1, plays=0)
```

## QuarantineDemo — watch Nami quarantine a bad mod

Throws every 3rd frame; Nami quarantines it after 5 consecutive `OnUpdate` throws while the game keeps running. Run: `nami run "QuarantineDemo\QuarantineDemo.csproj" "C:\Games\YourGame"`. Success in `nami.log`:

```
[demo.nami.quarantinedemo] QuarantineDemo loaded: throwing every 3 frames. ...
[chainloader] Quarantining plugin 'demo.nami.quarantinedemo' after 5 consecutive failures: QuarantineDemo boom ...
```

Remove its DLL from `<game>/nami/mods/` afterwards; there is nothing else to configure.

## Next step

Worked through the demos? Write your own starting at [[First-Mod]].
