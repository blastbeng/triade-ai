# First run

On the first start TriadeAI shows a four-step onboarding: **language → backend → number of
personalities → model**. Every choice can be changed later in *Settings*; nothing is permanent.

## 1. Language

Five interface languages: **English** (default), Italian, German, French and Spanish. The default
system prompts of the personalities and the date formats follow the language you pick here.

## 2. Backend

- **llama-server (default)** — the bundled local server over Vulkan plus the default Ornith model.
  Nothing else to configure; the app checks the GPU and downloads what is missing.
- **OpenAI / Anthropic / Ollama** — enter **base URL**, **API key** and **model** (the picker loads
  the provider's model list; Ollama's `models[].name` is supported), then use **Test** to run a
  minimal generation. The button reports the exact error if something is wrong.

With a remote backend the models step is skipped entirely: no GPU check, no download. If your
machine has no usable dedicated GPU, the app offers a remote API first instead of quitting.

Remote defaults:

| Backend | Base URL |
|---|---|
| OpenAI | `https://api.openai.com/v1` |
| Anthropic | `https://api.anthropic.com/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |

## 3. Personalities

| Choice | What you get |
|---|---|
| **1** | plain assistant chat, single column. No debate, no rotation, no consensus |
| **2** | Architect + Devil's advocate, debating each other |
| **3** (default) | Architect + Devil's advocate + Researcher |

The ids are stable across languages, so per-chat model and GPU assignments survive edits to the
prompts. See [Personalities](../guide/personalities.md).

## 4. Model

The default card is **Ornith 1.5 9B uncensored** (`qwen35` hybrid architecture, 32 layers of which
8 with full attention, 262144 native context, vision tower). Two files are downloaded:

| File | Repo | Size |
|---|---|---|
| `Ornith-1.5-9B-uncensored.i1-Q4_K_M.gguf` | imatrix repo | ≈ 5.6 GB |
| `Ornith-1.5-9B-uncensored.mmproj-Q8_0.gguf` | **base** repo (imatrix repos have no projector) | ≈ 0.7 GB |

Downloads go into `dati/modelli/`, resume from `.part`, never block the UI, and are verified in
**64 MB blocks** against the official size and SHA-256: a corrupted file is deleted and retried.
Plan for ~12 GB of disk in total, whisper and binaries included.

Any other model can be searched on **HuggingFace** from the same screen or later from
*Settings → models and downloads*. Every candidate is checked before being offered — vision
projector present, best quant that fits the VRAM you actually have, MoE supported with experts on
CPU — see [Models and downloads](../guide/models.md).

## After onboarding

You land on the chat screen with the three columns. Type a topic, attach files if you want, choose
who answers first and press send. The debate runs on its own: read
[The debate engine](../guide/debate.md) to understand mentions, hand-offs and how a conclusion is
declared, and [Settings reference](../configuration/settings.md) for the knobs.

!!! note "Where the data goes"
    Everything — models, chats, memory, cache, settings — lives in `dati/` **next to the
    executable**, never in the working directory and never inside the temporary AppImage mount.
    The resolved path is logged at startup as `[paths] cartella dati: …`. Full layout:
    [Data folder](../configuration/data-folder.md).
