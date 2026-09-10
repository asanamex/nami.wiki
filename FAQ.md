# FAQ

**Can I get banned?**
Nobody can promise safety. Nami injects code into the game process; anti-cheat systems
are allowed to dislike that. Offline single-player is the sane default.

**My antivirus flags nami_boot.exe.**
Expected heuristic behavior for the injection technique (suspended launch plus remote
thread). Allow the file or stop here; never disable antivirus wholesale for a mod loader.

**The game opens but Nami never boots.**
Wrong exe path, antivirus removal, or a stale install. Re-check paths, confirm
`native/nami_boot.exe` and `native/nami_loader.dll` exist, and read `nami/nami.log`.

**A mod loads then disappears.**
Quarantine tripped on repeated throws. The log names the mod and reason; the game kept
running, which is the feature working.

**How do I update?**
Re-extract the new release zip over `<game>/nami/`. Mods, config, logs, and markers
survive; framework files refresh.

**How do I uninstall?**
Delete `<game>/nami/`. Done.

**Where do mods come from?**
Mod authors. Loose DLLs go in `nami/mods/`. There is no central Nami mod store.

**Linux / Mac / Steam Deck?**
Not yet. Windows x64 only.
