# Requirements

## Supported platforms

| | |
|---|---|
| **Windows** | Windows 10/11 x64 — portable `.zip`, no installer, no admin rights |
| **Linux** | Linux x64 — AppImage inside a `.tar.gz` (FUSE optional, see [Install on Linux](install-linux.md)) |
| **macOS** | not packaged |

## Local backend (default)

| | |
|---|---|
| **GPU** | **dedicated** AMD or NVIDIA through **Vulkan**. Integrated GPUs are detected and excluded — there is no ROCm/HIP path and no CPU-only mode for the default model. |
| **VRAM** | **8 GB minimum** for the 9B default at 131k context with `q4_0` KV cache; **12–16 GB** comfortable. Less VRAM means a smaller context, a smaller quant, or experts on CPU for MoE models. |
| **Disk** | **~12 GB** for the local default: model ≈ 5.6 GB, projector ≈ 0.7 GB, whisper ≈ 1 GB, plus binaries and caches. |
| **Driver** | a Vulkan 1.2+ capable driver. On Linux, `vulkaninfo` (package `vulkan-tools`) improves detection but is not mandatory. |

The app never guesses from a GPU name: it reads the driver-reported type (integrated/discrete),
dedicated memory and shared-memory heuristics. If no usable dedicated GPU is found it offers a
remote API instead of quitting blindly.

!!! warning "Why Vulkan only"
    llama.cpp's Vulkan backend runs on AMD and NVIDIA from the same binary. Shipping one backend
    keeps the download small and the support surface honest; CUDA builds are not used by the app
    even if they sit in `bin/`.

## Remote backend

No GPU, no model download, no whisper: choosing an API skips all local checks.

| Backend | What you need |
|---|---|
| `openai` | any OpenAI-compatible `/v1/chat/completions` endpoint: base URL, API key, model name |
| `anthropic` | base URL and API key for `/v1/messages` |
| `ollama` | a running Ollama instance; the base URL (default `http://127.0.0.1:11434/v1`) and a model name |

Keys are stored in `dati/impostazioni.json` on your machine and are only sent to the endpoint you
configure.

## Development

Node.js **20+**, npm, and — for packaging — the usual Electron toolchain. Windows artifacts are
produced on Linux with wine. See [Build from source](build-from-source.md).
