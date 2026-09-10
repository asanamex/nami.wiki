# Installation

The short path. Nami touches exactly one new folder (`<game>/nami/`) and never modifies
game files. Back up the game folder first anyway.

1. Download `nami-1.0.0.zip` from the
   [releases page](https://github.com/asanamex/nami/releases).
2. Copy the `nami/` folder from the zip directly inside the game folder, next to the game exe.
3. Create `<game>/nami/nami.json` naming the exe (double backslashes in JSON):
   ```json
   {
     "gameExe": "C:\\Games\\YourGame\\YourGame.exe"
   }
   ```
4. Optionally drop mod DLLs straight into `<game>/nami/mods/`. Skip for a smoke test.
5. From `<game>/nami/native/`, run:
   ```bat
   nami_boot.exe "C:\Games\YourGame\YourGame.exe" "C:\Games\YourGame\nami\native\nami_loader.dll"
   ```
6. Confirm in `<game>/nami/nami.log`: look for `Nami managed runtime booting` and
   `chainloader activated`.
7. Optional: save step 5 as a `.bat` next to the game exe for double-click boots.
   Starting the game exe directly always boots it clean and unmodded.

Uninstall: delete `<game>/nami/`. That is everything Nami ever created.

Full guide with troubleshooting and FAQ: [TUTORIAL](https://github.com/asanamex/nami/blob/master/TUTORIAL.md).
