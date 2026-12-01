# Get help

## Before opening an issue

1. Read [Troubleshooting](troubleshooting.md) — the most common causes are covered with the exact
   message they produce.
2. Run the app from a terminal with `TRIADE_LOG=debug` and keep the output.
3. Note the **version** from the title bar and the `[paths] cartella dati:` line.

## Report a bug

Open an issue on GitHub: <https://github.com/blastbeng/triade-ai/issues>

A useful report contains:

| Item | Why |
|---|---|
| **version** and OS | behaviour differs between Windows and Linux builds |
| **backend** (`llama`, `openai`, `anthropic`, `ollama`) and model | most failures are backend-specific |
| **GPU** and driver, if local | VRAM and Vulkan version decide what can start |
| **what you did**, in numbered steps | "it doesn't work" cannot be reproduced |
| **what you expected** vs **what happened** | separates bugs from design |
| **log excerpt** with the lines before the failure | the component that failed is named there |
| a **session JSON** if the transcript matters | `dati/sessioni/<id>.json` reproduces the exact state |

Please remove API keys, personal paths and private conversation content before pasting logs.

## Ask for a feature

Open an issue describing the problem, not only the solution: what you are trying to do, what the app
does today, and why the current behaviour is insufficient. Proposals that fit the local-first,
no-telemetry design are easier to accept.

## Contribute code

See [Contributing](../contributing.md). Small, focused pull requests with tests are the fastest path
to a merge.

## Sponsor

TriadeAI is maintained in spare time. Sponsoring covers test hardware and model downloads and pays
for the time behind the next fix: [Sponsor this project](../sponsor.md).
