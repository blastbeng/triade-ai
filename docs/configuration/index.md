# Configuration

Everything configurable lives in two places:

- **Settings** in the app (*Settings* button in the sidebar) — persisted to `dati/impostazioni.json`;
- **the `dati/` folder** next to the executable — models, sessions, memory, cache, binaries,
  settings and update files.

| Page | Content |
|---|---|
| [Settings reference](settings.md) | every field, its default, its range and what it actually changes |
| [Data folder](data-folder.md) | the complete layout and the resolution order of the data root |
| [GPU and VRAM](gpu.md) | how devices are detected, classified and budgeted |
| [Updates](updates.md) | in-place updates on Linux and Windows, rollback and manual updates |

!!! note "Nothing is hidden in the registry or in your home directory"
    There is no installer and no per-user configuration: the app writes next to itself. Moving the
    folder moves the installation; copying it clones it, models included.
