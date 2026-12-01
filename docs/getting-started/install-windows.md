# Install on Windows

TriadeAI ships as a **portable** Windows application: a `.zip` with a single `.exe`, no installer,
no service, no registry entries and no admin rights.

## 1. Download the archive

From the [latest release](https://github.com/blastbeng/triade-ai/releases/latest) take:

```
TriadeAI-<version>-windows-x64-portable.zip
SHA256SUMS.txt
```

Verify it before running (PowerShell):

```powershell
Get-FileHash .\TriadeAI-<version>-windows-x64-portable.zip -Algorithm SHA256
# compare with the line for the zip in SHA256SUMS.txt
```

## 2. Extract

Right-click → *Extract All…* into a folder **you can write to**, for example:

```
C:\Users\<you>\Apps\TriadeAI\
```

The folder must be writable: the app creates its `dati\` folder next to the executable. Do not keep
it in `C:\Program Files` — Windows blocks writes there and the app would fall back to
`%APPDATA%\triade-ai\dati-app`, which is easy to lose track of.

After extraction:

```
TriadeAI.exe
VERSION-windows.txt
```

## 3. Run

Double-click `TriadeAI.exe`.

!!! warning "SmartScreen"
    The executable is not signed with a commercial certificate, so Windows may show
    *"Windows protected your PC"*. Choose **More info → Run anyway**. If your antivirus quarantines
    the `llama-server.exe` binary, whitelist the app folder: it is a stock llama.cpp build.

The first start asks for language, backend, number of personalities and model; local models are
downloaded into `dati\modelli\`. See [First run](first-run.md).

## Long paths

The model folder contains deeply nested temporary paths during downloads. If downloads fail with a
path-length error, enable long paths:

```powershell
# elevated PowerShell
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
  -Name LongPathsEnabled -Value 1 -PropertyType DWord -Force
```

## Updating

Windows updates run through a generated PowerShell supervisor
(`dati\aggiornamenti\aggiorna.ps1`): the new executable replaces the old one **in place**, with the
same file name, and the previous file is restored if the new version does not write its boot marker.
The supervisor is exercised for real by the test suite on a `windows-latest` runner. Manual update:
quit the app, replace `TriadeAI.exe` with the new one, keep `dati\`. See
[Updates](../configuration/updates.md).

## Troubleshooting `0xC0000139`

*Entry point not found* means a DLL from a different build (whisper.cpp, CUDA, another llama.cpp
release) ended up next to `llama-server.exe`. The app compares the whole `dati\bin` tree with the
bundled one at every start, realigns it and removes foreign files, then retries the launch once. If
it still fails, delete `dati\bin` and start again: the folder is recreated from the package.
