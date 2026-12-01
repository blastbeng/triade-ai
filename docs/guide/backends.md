# Backends and models

Every personality chooses **its own backend and model**. One agent can run on the local
`llama-server` while another talks to OpenAI, and a third uses Ollama — mixed setups are fully
supported.

## The four backends

| Backend | Endpoint | Needs GPU | Downloads | Notes |
|---|---|---|---|---|
| `llama` (default) | bundled `llama-server`, Vulkan | yes, dedicated | model + projector + whisper | one process per model+GPU pair |
| `openai` | any OpenAI-compatible `/v1/chat/completions` | no | none | also works with Azure-style proxies |
| `anthropic` | `/v1/messages` adapter | no | none | system prompt, images as base64 blocks, tools as `input_schema`, streaming deltas |
| `ollama` | OpenAI-compatible `/v1` of Ollama | no | none | model names read from `models[].name` |

Choosing an API **skips the GPU check and every download**: nothing local is started for those
personalities. Only the personalities actually on `llama` cause a `llama-server` process to start.

## Where to configure it

**Onboarding** asks for one backend for the initial setup. Later, each personality is configured in
*Settings → backend*, and the composer tells you which backend is active per column.

For each remote backend you fill in:

- **Base URL** — defaults: `https://api.openai.com/v1`, `https://api.anthropic.com/v1`,
  `http://127.0.0.1:11434/v1` (Ollama);
- **API key** — stored in `dati/impostazioni.json` on your machine, sent only to that endpoint;
- **Model** — type it, or use **Load models** to read the provider's list (`/v1/models`; Ollama's
  `models[].name` is understood);
- **Test** — performs a minimal generation and reports the exact error if something is wrong.

!!! tip "Remote first, local later"
    A remote backend is a legitimate permanent setup, not a fallback. It gives vision and tools
    through the provider's model without any VRAM budget, and it can be combined with a local
    personality when only one agent needs the local model.

## Per-chat selection

A chat stores, per personality:

```
backend  →  llama | openai | anthropic | ollama
model    →  local catalogue entry, or the provider's model name
gpu      →  only when more than one usable dedicated GPU exists
```

Choices are stored **per personality and per backend**: switching Architect to OpenAI and back to
`llama` restores the local model it had before. The same applies to GPUs.

## Local process pool

- One `llama-server` per **model + GPU** pair: the same model everywhere is one process, different
  models mean one process each.
- The pool **reserves VRAM per device** and splits the KV cache between the models that will run
  together; it shrinks contexts or refuses to start with an explicit message instead of letting the
  driver kill the process.
- Orphaned `llama-server` processes from a previous run are killed at startup through the pid files
  in `dati/run/`.

## Errors you will actually see

| Message | Meaning |
|---|---|
| `llama-server non ha risposto` | the server did not answer in time — see the log and [Troubleshooting](../help/troubleshooting.md) |
| `contesto pieno: restringo la finestra` | the prompt exceeded the budget and the engine advanced `contextFrom` |
| `nessuna GPU dedicata utilizzabile` | only integrated GPUs were detected: use a remote backend or fix the Vulkan driver |
| the exact provider error | reported verbatim by the **Test** button, with status code |
