# TriadeAI

**One model, up to three personalities, a real debate — or a plain assistant chat.**

TriadeAI is a local-first desktop app (Electron + React + TypeScript) that puts two or three AI
agents in the same conversation and lets them argue until they reach a **validated consensus**, or
until the group declares that no shared answer exists. With a single personality it is an ordinary
chat assistant. Inference runs either on a **local `llama-server` over Vulkan** — no ROCm or HIP
required — or through a **remote API** (OpenAI, Anthropic, Ollama), and every personality can pick
its own.

```
┌─ TriadeAI ─────────────────────────────────────────────────────────────┐
│  ◆ Architect      ▲ Devil's advocate     ● Researcher                  │
│  own prompt       own prompt             own prompt                    │
│  own model/GPU    own model/GPU          own model/GPU                 │
├────────────────────────────────────────────────────────────────────────┤
│  topic + attachments, choose who answers, send  →                      │
└────────────────────────────────────────────────────────────────────────┘
```

[Get started :material-arrow-right:](getting-started/index.md){ .md-button .md-button--primary }
[Download the latest release](https://github.com/blastbeng/triade-ai/releases){ .md-button }

## What makes it different

<div class="grid cards" markdown>

- :material-account-group: **Personalities that actually talk to each other**

    One, two or three agents with separate system prompts, separate models and separate GPUs. They
    rotate turns, call each other by name with `@Name`, and can hand the floor over *mid-sentence*
    with `[[PASSA A: Name]]`.

- :material-gavel: **A debate with a real ending**

    The cycle closes on **consensus** — a judge call validates the proposal — or on a **declared
    impossibility**, accepted only after at least three agent turns. Otherwise it keeps going: no
    turn limit by default, no silent stop.

- :material-gpu: **Local inference that does not fall over**

    A planner reads the GGUF header and the real VRAM, then derives context, KV cache type,
    ubatch, projector placement and offload per GPU. The pool reserves memory per device and
    refuses to start with an explicit message instead of dying with an OOM.

- :material-api: **Local and remote side by side**

    Architect on the local `llama-server`, Researcher on OpenAI, the Devil's advocate on Ollama:
    each chat picks backend and model per personality, and only the personalities on `llama`
    start a process.

- :material-image-multiple: **Vision, video, audio, documents**

    Images go to the model through the `mmproj`; video is sampled with ffmpeg and its audio
    transcribed locally with whisper.cpp; audio files and documents are ingested once and cached.

- :material-memory: **Memory that belongs to the chat**

    Every turn and a distilled set of facts land in a local vector store. Past sessions are
    recalled by similarity — and deleting a chat deletes the memory it produced.

</div>

## At a glance

| | |
|---|---|
| **Platforms** | Windows 10/11 x64 (portable) · Linux x64 (AppImage) |
| **Backends** | local `llama-server` (Vulkan) · OpenAI-compatible · Anthropic · Ollama |
| **Local GPU** | dedicated AMD or NVIDIA through Vulkan; integrated GPUs are excluded |
| **Memory** | 8 GB VRAM minimum for the 9B default at 131k context, 12–16 GB comfortable |
| **Disk** | ~12 GB for the local default (model, projector, whisper, binaries) |
| **Privacy** | data stays in the `dati/` folder next to the executable; no telemetry |
| **Languages** | English, Italian, German, French, Spanish |

## Start in three steps

1. **[Check the requirements](getting-started/requirements.md)** — a dedicated GPU only matters
   for the local backend; an API key is enough otherwise.
2. **[Install](getting-started/index.md)** — download the archive for your platform, extract it,
   run the executable. No installer, no service, no admin rights.
3. **[First run](getting-started/first-run.md)** — choose language, backend, how many
   personalities, and the model. Everything can be changed later in *Settings*.

!!! tip "Reading order"
    New to the app: [Start here](getting-started/index.md) → [First run](getting-started/first-run.md)
    → [The debate engine](guide/debate.md). Looking for a setting: go straight to the
    [Settings reference](configuration/settings.md).

## Sponsor this project

TriadeAI is a spare-time project: no ads, no telemetry, no paid tier, and the whole stack runs on
your own machine. If it earned a place in your workflow, a one-off tip pays for the time behind the
next fix — GPU time for testing included.

[![Donate with PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=W8JMMLVY3G62C)
[![Sponsor on GitHub](https://img.shields.io/badge/GitHub-Sponsor-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/blastbeng)

More on the [Sponsor page](sponsor.md).
