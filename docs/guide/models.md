# Models and downloads

## The default model

| | |
|---|---|
| **Name** | Ornith 1.5 9B uncensored, `i1-Q4_K_M` (imatrix) |
| **Files** | `Ornith-1.5-9B-uncensored.i1-Q4_K_M.gguf` + `Ornith-1.5-9B-uncensored.mmproj-Q8_0.gguf` |
| **Repos** | imatrix from `mradermacher/Ornith-1.5-9B-uncensored-i1-GGUF`, projector from the **base** `mradermacher/Ornith-1.5-9B-uncensored-GGUF` |
| **Architecture** | `qwen35`, 32 layers of which 8 with full attention, 262144 native context, vision tower (`qwen3vl_merger`) |

Imatrix repositories do not contain the vision projector, which is why the app fetches it from the
parent repository. Without a projector the model cannot see images and is not offered at all.

## Adding another model

Search HuggingFace from the onboarding or from *Settings → models and downloads*. A candidate is
verified **before** it is shown as usable:

1. **vision projector present** — files named `mmproj*` or `projector*`; for imatrix repos
   (`-i1-GGUF`) the projector is searched in the parent repo (`-GGUF`, base name, `<base>-GGUF`);
2. **best quant that fits** — every quant is labelled *all in GPU (ctx N)*, *experts on CPU (ctx N)*
   or *does not fit*;
3. **MoE support** — mixture-of-experts models can run with experts in RAM and a recommended
   context;
4. **concurrent VRAM budget** — the budget is divided by the number of distinct models that will
   run at the same time (active personalities + the new one). One personality and three
   personalities therefore give different verdicts, by design.

Text-only models are excluded: the app uses images and video, so a vision projector is mandatory.

## Download behaviour

- Files go to `dati/modelli/`; partial downloads are kept as `.part` and **resume**.
- Every file is fetched in **64 MB verified blocks**: the size must match the byte and the SHA-256
  must match HuggingFace's; otherwise the file is deleted and retried.
- Downloads never block the UI. A long download can run while you chat with a remote personality.

## Context and its real maximum

The context setting (default **131072** tokens) is shared by all chats, but the effective value is
always

```
min(your setting, model maximum from the GGUF header)
```

The same rule applies to server start, pool planning, prompt compression and the HuggingFace
compatibility estimate. Changing the model in a chat with a smaller window lowers the usable context
immediately; the title bar and context bar show the true numbers.

## Auto-tuning

With **auto-tune** enabled (default), the planner derives from the GGUF header and the real VRAM:

- context size and KV cache type (`f16 → q8_0 → q4_0` as memory tightens);
- ubatch size, flash attention, projector placement (GPU or CPU);
- offload: the number of layers is left to llama.cpp's `fit` (`-ngl auto`), which knows the free
  VRAM at that moment.

Disable auto-tune in *Settings → general* if you want to pin context, layers and KV type yourself;
the fields are in the [Settings reference](../configuration/settings.md).
