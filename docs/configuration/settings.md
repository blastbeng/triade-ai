# Settings reference

All values are stored in `dati/impostazioni.json`. The app writes them on **Save** in the settings
dialog; changing context, GPU layers, flash attention, KV type or models **restarts the active
`llama-server` processes**.

## General

| Field | Default | Range | Effect |
|---|---|---|---|
| **context** | `131072` | ≥ 2048, step 1024 | context window shared by all chats. The effective value is `min(this, model maximum from the GGUF header)` |
| **compression threshold** | `75%` | 50–95% | fraction of the effective context at which prompt compression starts |
| **max tokens per turn** | `0` | 0 – 262144 | `0` = no explicit cap: the turn gets whatever budget is left up to the threshold |
| **max turns** | `0` | ≥ 0 | `0` = unlimited. A positive value makes the engine ask for a closing synthesis at the limit |
| **temperature** | `0.85` | 0 – 2 | sampling temperature for every agent |
| **GPU layers** | `999` | 0 – 999 | `999` means "leave it to llama.cpp's `fit`", which offloads what fits in VRAM at that moment |
| **flash attention** | on | on/off | llama.cpp flash attention |
| **KV cache type** | `q8_0` | `q8_0`, `f16` | `q8_0` saves VRAM, `f16` is more precise |
| **auto-tune** | on | on/off | derives context, KV, ubatch and projector placement from real VRAM (see [Models](../guide/models.md)) |
| **tools** | on | on/off | exposes `web_search`, `fetch_page`, `image_search`, `find_media` to the agents |
| **ASR model** | `ggml-base.bin` | file name | whisper model used for audio and video |
| **ASR language** | `it` | ISO code | transcription language for whisper |

### Embeddings

| Field | Default | Effect |
|---|---|---|
| **engine** | `llama` | `llama` (local), `openai`, `ollama` |
| **model** | `Qwen3-Embedding-0.6B-Q8_0.gguf` | local GGUF or remote model name |
| **Test** | — | embeds a probe string and reports the exact error |

If the engine is unreachable the store falls back to the built-in hashed embedding (`hash-768`);
entries are re-indexed when engine or dimension changes. See [Memory](../guide/memory.md).

## Backend

| Field | Effect |
|---|---|
| **backend** | default backend for personalities without an explicit choice |
| **base URL** | endpoint root, per remote backend |
| **API key** | stored locally, sent only to that endpoint |
| **model** | provider model name; **Load models** reads `/v1/models` |
| **Test** | minimal generation, reports the exact provider error |

Per-personality choices are stored separately (`backendByPersona`, `models.byPersonaBackend`) and
survive backend switches. See [Backends and models](../guide/backends.md).

## Search

| Field | Default | Effect |
|---|---|---|
| **provider** | `searxng` | `searxng`, `brave`, `tavily`, `googlecse` |
| **SearXNG URL** | `https://searx.be` | your own instance is strongly recommended |
| **Brave / Tavily key** | empty | provider API keys |
| **Google key + cx** | empty | Google Programmable Search credentials |
| **max results** | `5` | results per query |
| **Test** | — | runs a real query and shows which engine answered |

Whatever the provider, the fallback chain (Bing HTML → Wikipedia → DuckDuckGo) stays active. See
[Tools and web search](../guide/tools.md).

## Personalities

- **count**: 1 (assistant mode), 2, 3 (default);
- **prompt** per personality: free text; edits are preserved across language changes.

## UI

| Field | Default | Range |
|---|---|---|
| **language** | `en` | en, it, de, fr, es |
| **text size** | `1` | 0.85 – 1.6 |
| **font family** | `system` | system, sans, serif, mono |
| **density** | `comfortable` | comfortable, compact |
| **line height** | `1.55` | 1.3 – 1.9 |
| **corner radius** | `10` | 0 – 16 |
| **accent** | `#5eead4` | colour picker |
| **timestamps** | on | on/off |
| **token counter** | on | on/off |
| **markdown** | on | on/off (rendered preview in the panel) |

## Models

| Field | Effect |
|---|---|
| **active** | the model used when a personality has no explicit choice |
| **installed** | ids present in `dati/modelli/` |
| **byPersona / byPersonaBackend** | per-personality and per-backend model memory |
| **custom** | HuggingFace models added after verification |
| **delete files** | removes the GGUF (and projector) from disk |

## GPU

Per-personality device choice, when more than one usable dedicated GPU exists. An empty value means
automatic selection. See [GPU and VRAM](gpu.md).

## Updates

`updates.enabled` (default on) controls the startup check; `skippedVersion` remembers a version you
chose to skip. See [Updates](updates.md).
