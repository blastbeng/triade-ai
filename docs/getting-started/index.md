# Start here

This section takes you from an empty machine to a working debate in four steps. Nothing is
installed system-wide: TriadeAI ships as a portable archive, and everything it creates lives in a
`dati/` folder next to the executable.

1. **[Requirements](requirements.md)** — operating system, GPU, VRAM, disk and what you need for a
   remote-only setup.
2. **Install** — [Linux AppImage](install-linux.md) or [Windows portable](install-windows.md).
3. **[First run](first-run.md)** — language, backend, number of personalities, model.
4. **[The debate engine](../guide/debate.md)** — how turns, `@mentions` and conclusions work, so the
   transcript reads the way it was designed.

Prefer to build it yourself? [Build from source](build-from-source.md) covers the toolchain, the
binary fetch step and the packaging commands.

!!! info "Two ways to run inference"
    **Local** is the default: the app brings its own `llama-server` built against Vulkan and
    downloads a model on first run. **Remote** needs no GPU at all: point a personality at OpenAI,
    Anthropic or Ollama with base URL, API key and model name. Mixed setups are supported, and
    you can start remote and switch to local later without losing chats.
