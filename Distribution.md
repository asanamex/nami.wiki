# Distribution

How mods reach players. Three lanes. Pick one row.

| Lane | For | Player needs |
|---|---|---|
| `.nmod` package | Your Nami mod | Nami installed, one `nmod install` command |
| Installer artifact (`pack` + `install --from`) | Whole modpacks, Nami itself | The zip file, one `install --from` command |
| `inex` legacy lane | Old BepInEx 5.x mods on Mono games | A working BepInEx tree, three `inex` commands |

## Lane 1: .nmod packages

A `.nmod` file is a zip with a new name. It holds your mod plus a manifest. Loose DLLs in `nami\mods\` still work. `.nmod` is the sharing format on top. (`src/Nami.Core/Plugins/NamiPackage.cs`.)

### Format

| Part | Required | Contents |
|---|---|---|
| `mod.json` at the zip root | Yes | `id`, `name`, `version`. Optional: `description`, `authors`, `dependencies` (id list), `incompatibilities` (id list). Case-insensitive keys. Comments and trailing commas allowed. |
| One or more plugin DLLs | Yes | Your built mod assembly. |
| Extra files | No | Native files, data files. Any subfolder layout. |

Minimal `mod.json`:

```json
{
  "id": "com.example.mymod",
  "name": "My Mod",
  "version": "1.0.0",
  "description": "Does a thing.",
  "authors": "Example",
  "dependencies": [],
  "incompatibilities": []
}
```

Rules:

1. No `mod.json` at the root means not a valid package.
2. No `id` means not a valid package.
3. Entries that escape the target folder (`../`) are refused at install.
4. The install folder name is the id with unsafe characters replaced by `_`. Example: `com:example/mymod` becomes `com_example_mymod`. (`Sanitize` in `src/Nami.Cli/Commands/NmodCommand.cs`.)

Make one (any zip tool):

1. Build your mod in Release.
2. Put `mod.json` and the DLLs in one folder.
3. Zip the folder contents (not the folder itself). Name it `MyMod.nmod`.

### Player flow: info then install

Step 1, look before installing:

```bat
nami nmod info MyMod.nmod
```

Expected output:

```text
id            : com.example.mymod
name          : My Mod
version       : 1.0.0
description   : Does a thing.
authors       : Example
dependencies  : (none)
incompatible  : (none)
package       : C:\dev\MyMod.nmod
```

Nothing is extracted. Missing file prints `nami nmod info: file not found: '...'`. Bad file prints `'...' is not a valid .nmod package (missing or broken mod.json)`.

Step 2, install:

```bat
nami nmod install MyMod.nmod "C:\Games\MyGame"
```

Steps:

1. Nami needs an install first. None found prints `no Nami install found in '...' - run nami install "..." first`.
2. Nami reads the manifest. Bad package stops here, `mods/` untouched.
3. Nami refuses incompatible packages. Example: `nami nmod install: 'new.mod' is incompatible with installed 'old.mod' - remove that package first`. Delete the old folder, try again.
4. Nami deletes `mods/<id>/` if it exists, then extracts the zip there.
5. Nami warns about missing dependencies. Example: `warning: 'my.mod' depends on 'other.mod' - not found among installed .nmod packages; ...`. Note: only `.nmod` packages are checked. A loose DLL dependency is not seen, and the warning says so.

Expected output:

```text
installed 'My Mod' 1.0.0 -> mods/com.example.mymod/
```

Step 3, check and play:

```bat
nami list "C:\Games\MyGame"
nami launch "C:\Games\MyGame"
```

After install the package is a plain folder. Discovery, isolation, quarantine, and hot reload all work the same as loose DLLs. Updating means installing again (the old folder is replaced).

## Lane 2: pack to release (modpack authors)

You ship Nami itself plus your mods in one zip. Players run one command. Uses `Stager.Pack` and `InstallFromArtifact` in `src/Nami.Cli/Stager.cs`.

### Author flow

Step 1, build everything Release:

```bat
dotnet build Nami.slnx -c Release
```

UNVERIFIED: the exact native build command for your machine. `docs/modding.md` suggests `cmake --build native/build`. Check what your checkout uses before packing.

Step 2, pack:

```bat
nami pack nami-1.0.2.zip
```

Expected output:

```text
packed Nami 1.0.2 (bundled .NET 10.0.0) -> C:\repo\nami-1.0.2.zip
  1234 files, 45.6 MB - self-contained installer artifact
next steps:
  nami install "<game>" --from C:\repo\nami-1.0.2.zip
  (or host the zip and point players at: nami install "<game>" --from <url>)
```

What is inside the zip (flat layout, about 150 MB with no `nami/` folder inside; players extract it anywhere and run `InstallNami.exe`, or extract it into `<game>/nami/` by hand):

| Entry | Source |
|---|---|
| `InstallNami.exe` (zip root) | `tools/nami-setup` publish output, the double-click wizard (see [[Installation]] Path A) |
| `Nami.Runtime.dll`, `Nami.Runtime.deps.json`, `Nami.Runtime.runtimeconfig.json`, `Nami.Core.dll`, `Nami.Sdk.dll`, `Nami.Tide.dll`, `Nami.Wave.dll` | `ManagedFiles` in `src/Nami.Cli/Stager.cs` |
| `native/nami_boot.exe`, `native/nami_loader.dll` | Native build output |
| `dotnet/...` | Bundled .NET runtime |
| `manifest.json` | `product`, `version`, `runtime`, SHA-256 per file |

Never inside: `mods/`, `inex/`, logs, markers. Your mods ship separately as `.nmod` files (or document manual DLL drops).

Step 3, host the zip anywhere (releases page, file host). Note the URL.

### Player flow

```bat
nami install "C:\Games\MyGame" --from https://example.com/nami-1.0.2.zip
```

Steps:

1. Nami downloads (URL) or opens (local path) the zip.
2. Nami rejects non-artifacts first: `is not a Nami installer artifact (no manifest.json ...)`. Nothing is changed.
3. Nami extracts each file to a temp file, checks its SHA-256, then moves it over. A tampered entry never kills a working file. Mismatch prints `artifact integrity check failed for '...' (expected ..., got ...)`.
4. Nami deletes obsolete root files and writes `nami.json` if missing.

Then:

```bat
nami launch set MyGame.exe "C:\Games\MyGame"
nami nmod install MyMod.nmod "C:\Games\MyGame"
nami launch "C:\Games\MyGame"
```

Give players exactly these three lines plus your download link.

## Lane 3: inex legacy lane end to end (BepInEx 5.x on Mono)

Runs real, unmodified BepInEx 5.x mods inside the game's own Mono. Nami boots them. No Doorstop proxy. Mono games only. IL2CPP and BepInEx 6 are not covered (BepInEx 6 needs its own CoreCLR lane; UNVERIFIED whether one exists yet). (`src/Nami.Cli/Commands/InexCommand.cs`, `native/loader/inex_bootstrap.cpp`.)

### Layout

```text
<game>\nami\inex\BepInEx\core\       BepInEx.Preloader.dll lives here
<game>\nami\inex\BepInEx\plugins\    drop legacy mod DLLs here
<game>\nami\inex\BepInEx\patchers\   optional, copied from source tree
<game>\nami\inex\BepInEx\config\     optional, copied from source tree
<game>\nami\inex\enabled             empty sentinel file = lane ON
```

The sentinel is the switch the native loader reads. Payload staged but sentinel missing means pure Nami boot.

### Full flow

Step 1, get a working BepInEx 5.x tree. It must contain `core/BepInEx.Preloader.dll`. Never copy `cache/`. (Source: a game folder where BepInEx 5.x already works.)

Step 2, stage it:

```bat
nami inex install "C:\WorkingGame\BepInEx" "C:\Games\MyGame"
```

Expected output:

```text
staged legacy payload: C:\Games\MyGame\nami\inex\BepInEx (42 files; cache/ skipped)
BepInEx mods go in nami/inex/BepInEx/plugins - then `nami inex enable`.
Disable Doorstop in the game folder (doorstop_config.ini: enabled=false); Nami injects instead.
```

Missing preloader prints `not a BepInEx 5.x tree (missing core/BepInEx.Preloader.dll): ...` and copies nothing.

Step 3, add legacy mods:

```text
Copy your BepInEx mod DLLs into C:\Games\MyGame\nami\inex\BepInEx\plugins\
```

Step 4, turn off Doorstop in the game folder. Open `doorstop_config.ini` if present. Set `enabled=false`. Nami injects instead of Doorstop. Skipping this causes double-boot fights (UNVERIFIED in repo tests: stated in `docs/modding.md` and the install output text; the failure mode wording here is our inference, marked honestly).

Step 5, enable:

```bat
nami inex enable "C:\Games\MyGame"
```

Expected output:

```text
legacy lane enabled: BepInEx boots on next launch (with Nami alongside).
```

No payload prints `no legacy payload staged - run nami inex install <srcDir> first`.

Step 6, launch:

```bat
nami launch "C:\Games\MyGame"
```

Step 7, check:

```bat
nami inex status "C:\Games\MyGame"
```

Expected output after a good boot:

```text
legacy payload : staged
legacy lane    : enabled
last inex run  :
  ...
bepinex log    : present (12345 bytes)
```

`last inex run` shows the last 3 lines of `nami\native\nami-inex.log`. `bepinex log` shows `nami\inex\BepInEx\LogOutput.log` size, or `absent (legacy runtime has not completed a boot)`.

Step 8 (optional), turn it off. Payload is kept:

```bat
nami inex disable "C:\Games\MyGame"
```

Expected output:

```text
legacy lane disabled: next launch is Nami-only (payload kept).
```

### Rules that differ from Nami mods

| Topic | Nami mods | Legacy lane |
|---|---|---|
| Crash | Quarantined, game keeps running | Game crashes. No quarantine inside game Mono. `nami inex disable` returns to pure Nami. |
| Config flag | `nami.json` keys | No `nami.json` flag. The switch is the `nami\inex\enabled` file only. |
| Timing | Load at boot | Late kick possible (see below). Legacy plugins can appear after the scene is live, not at process start. |

### Late-kick timing, honestly

Nami wants Doorstop timing (before first managed code), but the `mono_jit_init` detours are now transparent passthroughs: timing markers only, never the boot path. The watcher late sequence is the SOLE boot path (`native/loader/inex_bootstrap.cpp`): once a window is visible and the script domain is stable, one atomic drain call runs preloader `Start` (deferred out of `jit_init` so the AppDomain is stable) plus a chainloader kick (`Initialize` + `Start`, both guarded). Nami sets four `DOORSTOP_*` env vars first (`DOORSTOP_PROCESS_PATH`, `DOORSTOP_MANAGED_FOLDER_DIR` as `<exe>_Data\Managed`, `DOORSTOP_INVOKE_DLL_PATH` at `nami\inex\BepInEx\core\BepInEx.Preloader.dll`, `DOORSTOP_DLL_SEARCH_DIRS` at `nami\inex\BepInEx\core`). `doorstop_config.ini` is never read.

Net effect for players: legacy mods always load late; they can appear after the scene is live, not at process start. This is normal, not a missed hook. If `LogOutput.log` is absent, the legacy runtime has not finished a boot yet.

## Lane 4: interop offline projection flow (IL2CPP modders)

Dev-time only. Reads `global-metadata.dat` from the game folder. Never touches a running game. Versions 24 to 38. (`src/Nami.Interop/Il2CppMetadata.cs`, `src/Nami.Cli/Program.cs` `Interop`.)

Step 1, list images:

```bat
nami interop images "C:\Games\IL2CPPGame"
```

Expected output:

```text
metadata: ...\global-metadata.dat (version 29)
  Assembly-CSharp.dll
  ...
```

Step 2, inspect one image:

```bat
nami interop dump Assembly-CSharp.dll "C:\Games\IL2CPPGame"
```

Expected output:

```text
Assembly-CSharp.dll: 12 top-level type(s)
  MyGame.PlayerStats
      static get_MaxHealth(0)
      SetMaxHealth(1)
```

No name means `Assembly-CSharp.dll`.

Step 3, generate the projection:

```bat
nami interop generate Assembly-CSharp.dll GameInterop.g.cs "C:\Games\IL2CPPGame"
```

Expected output:

```text
wrote C:\dev\GameInterop.g.cs (12 top-level type(s) from Assembly-CSharp.dll)
```

Add the file to your mod project. Regenerate after every game update. The header of the file says the metadata version and type count.

Step 4 (only when things break), dump the raw header:

```bat
nami interop header "C:\Games\IL2CPPGame"
```

Works on unsupported versions too (it never parses structs). Paste this output in a bug report.

### Version and XOR notes

| Fact | Detail |
|---|---|
| Supported | Metadata versions 24 to 38. Older prints `older than the supported range (24-38)`. Newer prints `newer than the tested range (24-38)` plus the `header` hint. |
| v38 triplets | v38 writes `(offset, size, count)` triplets. The count is skipped. Handled. |
| XOR | Single-byte XOR obfuscation is undone automatically (key from first byte vs magic, accepted only if all four magic bytes decode). Multi-byte, rolling, or custom encryption needs per-game reversing (error text says: `single-byte XOR probe found no key: custom encryption/obfuscation needs per-game reversing`). |
| Multi-copy folders | If several `global-metadata.dat` files exist, Nami prefers `il2cpp_data/metadata/` and prints which file it used. |

## Sources

- `.nmod` format and extractor: `src/Nami.Core/Plugins/NamiPackage.cs`
- `nmod` commands: `src/Nami.Cli/Commands/NmodCommand.cs`
- `pack` and `install --from`: `src/Nami.Cli/Stager.cs`, `src/Nami.Cli/Commands/PackCommand.cs`
- `inex` commands: `src/Nami.Cli/Commands/InexCommand.cs`
- `inex` boot side (env vars, detour, fallback): `native/loader/inex_bootstrap.cpp`, `native/loader/inex_bootstrap.h`
- `interop` commands: `src/Nami.Cli/Program.cs` (`Interop`, `FindMetadata`)
- `interop` reader (versions, XOR, header): `src/Nami.Interop/Il2CppMetadata.cs`
- Secondary: `docs/modding.md` sections 3 (CLI reference) and BepInEx lane
