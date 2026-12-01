# GPU and VRAM

## Only Vulkan

The app ships a single `llama-server` build, compiled for **Vulkan**, which covers AMD and NVIDIA
with one binary. There is **no ROCm/HIP support** and no CUDA path: a CUDA build sitting in `bin/`
is ignored, and CUDA device entries are filtered out of the usable list.

## Detection is dynamic

There is no GPU name hardcoded anywhere. Devices are enumerated by `llama-server --list-devices`;
classification then uses, in order:

1. **Vulkan driver declaration** — `vulkaninfo --summary` reports `integrated` or `discrete` for the
   adapter (Linux; requires `vulkan-tools`, not mandatory);
2. **dedicated memory reported by the OS** — on Windows, `Win32_VideoController.AdapterRAM`; less
   than 1 GB of dedicated memory marks an integrated adapter;
3. **shared-memory heuristic** — with several adapters, one that exposes more than 40% of system
   RAM as "device local" memory is an iGPU.

Integrated GPUs are listed in *Settings → GPU* as **excluded**, with the reason. If no dedicated GPU
is found, the app does not exit blindly: it offers a remote backend first and only quits if you
decline.

On Windows, if `llama-server` cannot enumerate devices (Vulkan DLL next to the exe, path, permissions)
the adapters are recovered from WMI and marked as *estimated* — a dedicated GPU is still offered.

## VRAM budget

- The planner derives context size, KV cache type, ubatch, flash attention and projector placement
  from the **real free VRAM** at that moment.
- The **pool reserves VRAM per device** and splits the KV cache between the models that will run
  together; it shrinks contexts or refuses to start with an explicit message rather than risking an
  OOM.
- Offload layers are left to llama.cpp's `fit` (`-ngl auto`), which knows what fits right then.
- The HuggingFace compatibility verdicts divide the budget by the number of **distinct models that
  will run concurrently** — active personalities plus the candidate.

The practical outcome: the same GPU gives different recommended contexts for 1 and 3 personalities.
That is intentional, not a bug.

## Multiple GPUs

- Every chat can use a different GPU when more than one usable dedicated GPU exists
  (e.g. a 3060 and a 7800 XT, both through Vulkan).
- With a single usable GPU the selector is disabled.
- One `llama-server` per **model + GPU pair**: the same model everywhere is one process; different
  models mean one process each.

## Settings that affect the server

| Setting | Effect |
|---|---|
| context | `-c` of every server, capped by the model |
| GPU layers | `-ngl`; `999` = automatic (`fit`) |
| KV cache type | `q8_0` saves VRAM, `f16` is more precise |
| flash attention | on by default |
| auto-tune | when off, the values above are used verbatim |

Changing any of them restarts the active servers.
