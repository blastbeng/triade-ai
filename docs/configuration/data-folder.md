# Data folder

TriadeAI is portable by design: **everything lives in `dati/` next to the executable**, never in the
working directory and never inside the temporary folder where the AppImage or the portable exe is
unpacked.

```
dati/
├─ impostazioni.json     all settings (see Settings reference)
├─ modelli/              GGUF models + mmproj projectors, partial downloads as *.part
├─ memoria/              vector store: meta.json + vectors.bin
├─ sessioni/             one JSON per chat (resumable, written after every turn)
├─ cache/                extracted frames, fetched pages, audio, downloaded media
├─ run/                  llama-server pid files (orphan cleanup at startup)
├─ bin/                  native binaries, realigned with the bundled tree at every start
└─ aggiornamenti/        pending.json, esito.json, aggiorna.sh / aggiorna.ps1, aggiorna.log
```

## How the data root is resolved

In order:

1. `PORTABLE_EXECUTABLE_DIR` (Windows portable build);
2. `PORTABLE_EXECUTABLE_FILE` (variant used by some electron-builder versions);
3. `APPIMAGE` — the folder of the `.AppImage`, not the temporary mount;
4. on Linux, `/proc/self/cmdline` — recovers the real path when the AppImage runs with
   `--appimage-extract-and-run`;
5. the directory of the executable, if it is **writable**;
6. fallback: `<userData>/dati-app`.

The resolved path is logged at startup:

```
[paths] cartella dati: /home/you/apps/triade-ai/dati
```

If you cannot find your models, that line is the answer.

## Notes per folder

- **modelli/** — models older versions kept in `./models` are moved here automatically on first
  start, without re-downloading.
- **sessioni/** — a session left `running` by a crash is normalised to `paused` when loaded, so it
  can be resumed.
- **memoria/** — plain JSON: treat it like the chat history, back it up or delete it deliberately.
- **bin/** — the app compares this tree with the bundled one at every start, realigns it and removes
  foreign files (a stray whisper or CUDA DLL next to `llama-server` breaks the launch).
- **aggiornamenti/** — temporary update state; safe to delete when no update is pending.

## Backup, move, reset

| Goal | Action |
|---|---|
| **backup** | copy `dati/` (models included) while the app is closed |
| **move the installation** | move the executable **and** `dati/` together |
| **free disk** | delete individual models from *Settings → models*, or `dati/cache/` |
| **reset everything** | delete `dati/` and start again |
| **reset memory only** | delete `dati/memoria/` — sessions are untouched |
| **reset settings only** | delete `dati/impostazioni.json` — onboarding runs again |
