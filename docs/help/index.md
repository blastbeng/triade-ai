# Help

| Page | When to read it |
|---|---|
| [Troubleshooting](troubleshooting.md) | the app does not start, `llama-server` fails, the GPU is not detected, a download or an API call fails |
| [FAQ](faq.md) | behaviour questions: assistant mode, context, memory, data location, updates |
| [Get help](community.md) | how to report a bug so it can actually be reproduced |

## First, find the log

Everything is logged to the **terminal** (there is no log file in `dati/`). Run the app from a
terminal to see it:

```bash
# Linux
~/apps/triade-ai/TriadeAI.AppImage

# Windows (PowerShell, from the app folder)
.\TriadeAI.exe
```

Raise the detail with `TRIADE_LOG=debug`. The first useful line is always:

```
[paths] cartella dati: /home/you/apps/triade-ai/dati
```

which tells you exactly which `dati/` folder the running instance is using.
