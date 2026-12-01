# Install on Linux

TriadeAI is distributed as an **AppImage** inside a `.tar.gz` (a zip would lose the executable bit).
Nothing is installed system-wide: extract it where you want the app to live and run it.

## 1. Download the archive

From the [latest release](https://github.com/blastbeng/triade-ai/releases/latest) take:

```
TriadeAI-<version>-linux-x64-appimage.tar.gz
SHA256SUMS.txt
```

Verify the download before running it:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## 2. Extract

```bash
mkdir -p ~/apps/triade-ai
tar -xzf TriadeAI-<version>-linux-x64-appimage.tar.gz -C ~/apps/triade-ai
```

The archive contains `TriadeAI.AppImage`, `VERSION-linux.txt` (version, SHA-256, instructions) and
is executable as shipped. Put it in a folder you own: **the `dati/` data folder is created next to
the AppImage**, not in the extracted temporary mount.

## 3. Run

```bash
~/apps/triade-ai/TriadeAI.AppImage
```

On the first start the app asks for language, backend, number of personalities and model, then
downloads what it needs. See [First run](first-run.md).

!!! tip "Optional: desktop entry"
    Create `~/.local/share/applications/triade-ai.desktop` so the app appears in your menu:

    ```ini
    [Desktop Entry]
    Type=Application
    Name=TriadeAI
    Exec=/home/<you>/apps/triade-ai/TriadeAI.AppImage
    Icon=/home/<you>/apps/triade-ai/TriadeAI.AppImage
    Terminal=false
    Categories=Utility;
    ```

    Point `Exec` at the AppImage file, never at an extracted copy: keeping the same path is also
    what makes in-place updates keep your shortcuts working.

## FUSE and the "AppImage does not start" case

AppImages need FUSE. If the runtime is missing:

```bash
# Debian / Ubuntu
sudo apt install libfuse2
# Fedora
sudo dnf install fuse-libs
```

Or skip FUSE entirely:

```bash
~/apps/triade-ai/TriadeAI.AppImage --appimage-extract-and-run
```

The app recognises this mode and still resolves the real `.AppImage` path, so data continues to be
written next to the file.

## Sandbox / GPU permissions

The bundled `llama-server` talks to the Vulkan driver directly. Flatpak and some hardened sandboxes
block that: run the AppImage outside a sandbox. On hybrid laptops make sure the discrete GPU is
selected in the driver settings (PRIME render offload, `DRI_PRIME=1`, or the vendor control panel).

## Updating

The app can update itself in place: a small `sh` supervisor replaces the AppImage (same file name)
and restores `<name>.old` if the new version fails to write its boot marker. Manual update is simply
downloading the new archive and replacing `TriadeAI.AppImage` — `dati/` stays untouched. See
[Updates](../configuration/updates.md).
