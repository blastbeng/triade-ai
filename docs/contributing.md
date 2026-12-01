# Contributing

TriadeAI is an Electron + React + TypeScript application. Contributions of any size are welcome;
small and focused is better than large and speculative.

## Setup

```bash
git clone https://github.com/blastbeng/triade-ai.git
cd triade-ai
npm install
npm run fetch:bin      # llama-server (Vulkan), ffmpeg, whisper.cpp, whisper model
npm run dev
```

Models are downloaded from the app on first run. See
[Build from source](getting-started/build-from-source.md) for packaging and CI details.

## Project layout

```
src/main/          Electron main process
├─ debate/         engine, turn scheduling, conclusions, tools, sessions
├─ llama/          server lifecycle, pool budget, tuning, GGUF parsing
├─ models/         catalogue, HuggingFace verification
├─ memory/         vector store, embeddings, distillation
├─ search/         provider chain (SearXNG, Brave, Tavily, Google CSE, Bing, Wikipedia, DDG)
├─ media/          attachments, ffmpeg, whisper
├─ gpu/            device detection and classification
└─ updater*.ts     update check, plan, supervisor scripts
src/renderer/      React UI (components, i18n provider, markdown)
src/shared/        types, default settings, personas, i18n catalogs
tests/             vitest suites
docs/              this documentation site (MkDocs Material)
```

## Checks before a pull request

```bash
npm run typecheck
npm test
npm run build
```

CI runs exactly these on every push to `main` and every pull request. A pull request that changes
behaviour without a test for it will be asked for one — the update supervisor, turn scheduling, i18n
and persona handling are all covered today.

## Conventions

- **Comments in Italian**, identifiers and UI strings in English; user-facing text goes through
  `src/shared/i18n.ts` for all five languages.
- **No telemetry, no network calls without a user action or a documented check.** Privacy is a
  feature, not an afterthought.
- **Every change bumps the version** (`npm run release:patch|minor|major`): version, tag and artifact
  names must always agree.
- **Commit messages**: conventional prefix plus a short Italian summary, e.g.
  `fix(chat): niente più bolle “[nessun contenuto]”`.
- **No secrets in the repository**: build-host details live in `.build.env` (git-ignored, see
  `.build.env.example`).

## Documentation

This site is built from `docs/` with MkDocs Material:

```bash
python -m venv .venv-docs && . .venv-docs/bin/activate
pip install -r requirements-docs.txt
mkdocs serve              # live preview
mkdocs build --strict     # what CI runs
```

If you change a setting, a screen or a behaviour, update the page that documents it — the site is
part of the change, not an afterthought.

## Releases

`promote` fast-forwards `release` to `main` only for minor and major bumps; `release` then builds,
signs and publishes the archives. Patch releases stay on `main` unless forced from
*Actions → promote → Run workflow*. The full picture is in
[Build from source](getting-started/build-from-source.md#branches-ci-and-releases).

## License

By contributing you agree that your contribution is released under the MIT license, like the rest of
the project.
