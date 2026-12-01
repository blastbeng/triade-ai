# Build from source

TriadeAI is an Electron + React + TypeScript application. The only unusual build step is fetching
the native binaries the app carries with it: `llama-server` (Vulkan), ffmpeg and whisper.cpp.

## Toolchain

- **Node.js 20+** and npm
- **git**
- for packaging on Linux: `zip`, `tar`; for Windows artifacts built on Linux: **wine**

## 1. Install dependencies

```bash
git clone https://github.com/blastbeng/triade-ai.git
cd triade-ai
npm install
```

## 2. Fetch the native binaries

```bash
npm run fetch:bin            # llama-server Vulkan + ffmpeg + whisper.cpp + whisper model
npm run fetch:bin -- --force # re-download even if the files are already there
```

They land in `bin/` and are copied into the package by the `stage:*` scripts. Downloads are cached:
re-running the command is cheap.

## 3. Run in development

```bash
npm run dev        # electron-vite dev, hot reload for the renderer
npm run build      # main + preload + renderer bundles into out/
npm start          # preview the built app
```

Models are downloaded from inside the app on first run, exactly as in a packaged build.

## 4. Verify

```bash
npm run typecheck  # tsc for main/preload and renderer
npm test           # vitest: update logic, scheduling, i18n, personalities
```

The Windows update supervisor (`src/main/update-script.ts`) is exercised for real by
`tests/update-script.test.ts`: swap, rollback and `swap-failed` run the generated PowerShell on a
`windows-latest` runner, and are skipped elsewhere.

Useful switches while developing the UI:

| Variable | Effect |
|---|---|
| `TRIADE_SMOKE=1…6` | headless self-checks of the main process |
| `TRIADE_SHOT=1` | capture a screenshot of the interface |
| `TRIADE_SHOT_TEST=onboarding\|install\|search` | drive a specific screen before capturing |
| `TRIADE_DEBUG_SEARCH=1` | verbose search-chain diagnostics |
| `TRIADE_SKIP_GPU_CHECK=1` | **UI work only** on a machine without a dedicated GPU — never for real use |

## 5. Package

```bash
npm run dist:linux   # build + stage + electron-builder --linux + release archives
npm run dist:win     # same for Windows (wine on a Linux host)
```

Artifacts appear in `dist/`, plus the release-ready archives produced by `package-release.mjs`:

```
TriadeAI-<version>-windows-x64-portable.zip
TriadeAI-<version>-linux-x64-appimage.tar.gz
SHA256SUMS.txt
```

Inside the archives the executables keep fixed names (`TriadeAI.exe`, `TriadeAI.AppImage`); the
version lives in the archive name. For the complete chain (Linux + Windows + signing + checksums)
use `npm run release:artifacts`.

### Build host configuration

The remote build machine is described by `.build.env` (git-ignored; see `.build.env.example`). No
IPs, hostnames or credentials are committed. If your Windows payload must be code-signed, provide
`CSC_LINK` and `CSC_KEY_PASSWORD` in the environment; signing is best-effort and never blocks a
build.

## Branches, CI and releases

| Branch | What runs | Result |
|---|---|---|
| `main` | `ci`: typecheck, tests, build, package on Linux + Windows | artifacts only, **no release** |
| `release` | `release`: verifies `release` equals `main`, builds, signs, packages | **GitHub Release** `v<version>` |

`promote` runs on every push to `main` and decides whether the change is *big*: it compares the
version in `package.json` with the last `v*` tag — a minor or major bump (or the very first tag)
counts. If it is big, it fast-forwards `release` to `main`, which triggers the release. A patch-only
push stays on `main` and publishes nothing; to force a release use *Actions → promote → Run
workflow → force*.

Every change bumps the version: `npm run release:patch|minor|major` (`scripts/bump.mjs`).

### Repository settings the workflows need

1. Push access to `.github/workflows/**` requires a token with the **`workflow`** scope (classic
   PAT) or *Workflows: Read and write* (fine-grained).
2. *Settings → Actions → General → Workflow permissions* → **Read and write** (the release job
   creates tags and releases with `GITHUB_TOKEN`).
3. If `release` is protected, allow the GitHub Actions bot to push to it, or leave it unprotected:
   it is only written by `promote`.

The documentation site is built by `.github/workflows/pages.yml` from `docs/` + `mkdocs.yml` on
every push to `main` that touches them. To build it locally:

```bash
python -m venv .venv-docs && . .venv-docs/bin/activate
pip install -r requirements-docs.txt
mkdocs serve     # http://127.0.0.1:8000
mkdocs build --strict
```
