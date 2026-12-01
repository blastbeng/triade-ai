# Updates

The app checks GitHub for the latest release at startup (7 second timeout, silent on failure) and
offers a one-click update when the published version is newer. Development builds never update: the
target would be Electron's own executable.

## What the update does

1. reads the latest release of `blastbeng/triade-ai` and picks the asset for the current platform;
2. downloads the archive **and** `SHA256SUMS.txt`, verifies the checksum, extracts it under
   `dati/aggiornamenti/`;
3. hands over to a **supervisor** script:
   - Linux → `dati/aggiornamenti/aggiorna.sh` (`sh`);
   - Windows → `dati/aggiornamenti/aggiorna.ps1` (PowerShell);
4. the supervisor quits the app, replaces the executable **in place** (same path, same file name, so
   shortcuts keep working), keeps the previous file as `<name>.old`, and starts the new version;
5. the new version writes a **boot marker**. If it does not, the supervisor restores `.old`.

`dati/` is never touched by an update: models, chats, memory and settings survive.

## Outcomes

| Result | Meaning |
|---|---|
| `ok` | the running version is the new one |
| `rolledback` | the new version did not boot; the previous file has been restored |
| `failed` | the swap did not complete; the running app is intact |
| `swap-failed` | the replacement itself failed (permissions, locked file) |

The verdict comes from disk — `dati/aggiornamenti/esito.json`, the running version, and a
**3-minute grace** for an update left half-way — not from a timer that declares a slow first boot a
failure. A slow first start (copying binaries, GPU check dialog) is therefore not mistaken for a
crash.

A version can be **skipped**: it is remembered in `updates.skippedVersion` and not offered again.
Disable the check entirely with `updates.enabled = false`.

## Manual update

The archives are self-contained and the data folder is independent:

=== "Linux"

    ```bash
    # quit the app, then:
    tar -xzf TriadeAI-<version>-linux-x64-appimage.tar.gz -C ~/apps/triade-ai
    chmod +x ~/apps/triade-ai/TriadeAI.AppImage   # the tar keeps the bit, chmod is free insurance
    ```

    Replace `TriadeAI.AppImage` in the same folder that holds `dati/`.

=== "Windows"

    Quit the app, unzip the new archive and replace `TriadeAI.exe` in the same folder that holds
    `dati\`. Keep the folder path identical so the desktop shortcut keeps working.

Rollback manually: the previous file is next to the executable (`<name>.old`) until the new version
has booted successfully. Keep a copy of `dati/` before a major version jump.

## Why the AppImage keeps its name

In-place replacement requires a stable file name. The version lives in the **archive** name
(`TriadeAI-<version>-linux-x64-appimage.tar.gz`), while the extracted file is always
`TriadeAI.AppImage` (and `TriadeAI.exe` on Windows). Shortcuts, autostart entries and scripts
therefore survive every update.
