# Troubleshooting

Run the app from a terminal with `TRIADE_LOG=debug` before digging into any of these: most messages
name the component that failed.

## The app does not start

| Symptom | Cause and fix |
|---|---|
| AppImage does nothing / `dlopen(): error loading libfuse.so.2` | FUSE is missing. Install `libfuse2`, or run with `--appimage-extract-and-run` |
| Windows: *"Windows protected your PC"* | the exe is not commercially signed: **More info → Run anyway** |
| Windows: antivirus quarantines `llama-server.exe` | whitelist the app folder; it is a stock llama.cpp build |
| The app offers a remote API and then quits | no usable dedicated GPU: choose a remote backend, or fix the Vulkan driver |

## `llama-server` does not start

### Windows: 0xC0000139, *entry point not found*

A DLL from a different build (whisper.cpp, CUDA, another llama.cpp release) sits next to
`llama-server.exe`. At every start the app compares the whole `dati/bin` tree with the bundled one,
realigns it, removes foreign files and retries once. If it still fails:

```powershell
# close the app first
Remove-Item -Recurse -Force .\dati\bin
# start again: dati\bin is recreated from the package
```

### *llama-server non ha risposto*

The server did not answer in time. Check, in order: the model file exists and its size matches the
catalogue; VRAM is available (close other GPU applications); the log line right before the timeout
names the argument that failed. Lower the context in *Settings → general* to rule out memory.

### *Memoria GPU esaurita* / `failed to allocate`

Close other GPU applications, lower the context, switch the KV type to `q8_0`, or assign the chat to
another GPU. The planner refuses to start when the pool cannot reserve memory — an explicit message
is better than a driver reset.

## The GPU is not detected

Check *Settings → GPU*: it lists usable and excluded devices **with the reason**.

| Reason shown | Meaning |
|---|---|
| *tipo di dispositivo dichiarato dal driver (integrata)* | the Vulkan driver says integrated: excluded by design |
| *memoria dedicata < 1 GB (condivisa)* | the OS reports shared memory: iGPU |
| *espone N MiB su M MiB di RAM* | shared-memory heuristic on multi-GPU systems |
| no devices at all | `llama-server --list-devices` returned nothing: missing/broken Vulkan driver, or `bin/` not included |

On Linux, install `vulkan-tools` so `vulkaninfo --summary` can confirm the adapter type. On hybrid
laptops make sure the discrete GPU is selected by the driver (PRIME / `DRI_PRIME=1`).

## A model does not fit

The verdict is per quant and per **concurrent models**: the budget is divided by the number of
distinct models that will run together. Reducing personalities from 3 to 1, choosing a smaller
quant, or lowering the context can make the same model fit. MoE models can run with experts in RAM
(*experts on CPU*).

## Downloads fail or models are corrupt

- downloads resume from `.part`: just retry, do not delete unless asked;
- every block is verified in **64 MB** chunks against size and SHA-256: a corrupt file is deleted
  and fetched again;
- *Settings → models and download → repair (re-download)* removes the damaged file first;
- Windows path-length errors: enable `LongPathsEnabled` (see [Install on Windows](../getting-started/install-windows.md)).

## Web search returns nothing useful

Public SearXNG instances answer with a captcha, which the app cannot solve; the chain then falls back
to Bing HTML → Wikipedia → DuckDuckGo. Point *Settings → search* at your own instance and use **Test**
to confirm which engine answers. `TRIADE_DEBUG_SEARCH=1` prints the full chain.

## Remote API errors

Always press **Test** in *Settings → backend*: it performs a minimal generation and reports the
provider's exact message.

| Error | Fix |
|---|---|
| 401 / 403 / *invalid api key* | wrong key for that backend |
| 404 / *model not found* | wrong base URL or model name |
| 429 | rate limit: wait or switch backend |
| connection refused / timeout | endpoint unreachable: check the base URL and your network |

## The debate never ends

That is the default: `maxTurns = 0` means unlimited, and the group closes the debate only with a
consensus or a declared impossibility. Set a turn limit in *Settings → general* to force a closing
synthesis, or stop/pause from the UI.

## Context fills up immediately

The context bar shows absolute tokens; at the compression threshold (75% of the effective context)
the prompt window is summarised automatically. If it happens on the first turn, the model maximum
from the GGUF header is lower than your setting — the effective value is always
`min(setting, model max)`.

## An update failed or rolled back

Read `dati/aggiornamenti/aggiorna.log` and `esito.json`. A rollback means the new version did not
write its boot marker and `<name>.old` was restored: you are still on the working version. A
`swap-failed` is usually a permission or locked-file problem — close the app and replace the
executable manually ([Updates](../configuration/updates.md)).
