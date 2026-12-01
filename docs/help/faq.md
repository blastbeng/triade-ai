# FAQ

### Do I need a GPU?

Only for the **local** backend. With OpenAI, Anthropic or Ollama you need no GPU, no model download
and no whisper: the app skips every local check.

### How much VRAM do I need?

**8 GB minimum** for the 9B default at 131k context with `q8_0` KV; **12–16 GB** comfortable. Less
VRAM means a smaller context, a smaller quant, or a MoE model with experts on CPU. The app tells you
which quant fits before downloading.

### One personality or three?

One personality is an **assistant chat**: single column, one answer, no rotation, no consensus —
the same as any chat UI. Two or three personalities start the **debate engine** with mentions,
hand-offs and a validated conclusion. Switch any time in *Settings → personalities*.

### Is the model really arguing, or is it just a prompt?

The engine is real orchestration: turns are selected, `@Name` mentions decide the next speaker,
`[[PASSA A: …]]` aborts generation mid-sentence, and the conclusion requires a separate judge call
for consensus. Each personality has its own prompt, backend, model and GPU.

### Does the debate stop by itself?

Only with a **consensus** or a **declared impossibility** (accepted after at least three turns).
There is no turn limit by default. Set one if you want a closing synthesis at a fixed point.

### Does anything leave my machine?

- **local backend** — no. Searches and page fetches happen only when an agent calls a tool.
- **remote backend** — prompts and attachments go to the provider you configured, nothing else.
- **updates** — one request to GitHub for the latest release, disableable.
- no telemetry, no analytics, no account.

### Where are my chats and settings?

In `dati/` next to the executable: `sessioni/` for chats, `impostazioni.json` for settings,
`memoria/` for the vector store. They are plain JSON, not encrypted — treat them like any local
history and see [Data folder](../configuration/data-folder.md).

### Can I use my own GGUF?

Yes: *Settings → models and downloads → search HuggingFace*. The model must have a vision projector
(`mmproj`/`projector`); text-only models are excluded because the app sends images. The best quant
that fits your VRAM is proposed.

### Why Vulkan and not CUDA/ROCm?

One binary covers AMD and NVIDIA, which keeps the download and the support surface small. The app
detects devices dynamically and does not rely on vendor toolkits.

### Can two personalities use different models?

Yes, that is the point of per-personality selection: local model, another local model, or a remote
API — including the same model on two GPUs. One `llama-server` is started per model+GPU pair.

### Can I run it on macOS or a Raspberry Pi?

Not packaged. The local backend needs a dedicated Vulkan GPU; a remote backend would work on any
platform Electron supports, but there is no build for it.

### What happens if I delete a chat?

The transcript and **the memory it produced** (turns and distilled synthesis) are deleted. The
confirmation dialog says so before anything is removed.

### Can I move the installation?

Move the executable **and** the `dati/` folder together. The app resolves the data root next to the
executable, so both must travel. A copy clones the whole installation, models included.

### Do updates delete my data?

No. Updates replace only the executable, in place, with a rollback if the new version does not boot;
`dati/` is untouched. See [Updates](../configuration/updates.md).

### Why does web search sometimes return captcha pages?

Public SearXNG instances often answer with a captcha. Point the setting at your own instance for
reliable results; the app falls back to Bing HTML, Wikipedia and DuckDuckGo and reports which engine
answered.
