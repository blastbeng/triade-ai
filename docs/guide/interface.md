# Interface

## Layout

- **Title bar** — app name, version badge and window controls.
- **Sidebar** — all chats with state, turn count and date; new chat button.
- **Conclusion banner** — above the columns: kind, answer, who proposed/validated, reason.
- **Columns** — one per personality (one single column in assistant mode), each with name, model
  and streaming text.
- **Composer** — topic, attachments, who answers next, send.
- **Context bar** — absolute token count of the session against the effective context.

## Live status

Each column carries a **status pill** with a spinner and the elapsed time for the current phase:

| Phase | Meaning |
|---|---|
| **prefill** | the server is ingesting the prompt |
| **thinking** | reasoning tokens are being produced (the block is hidden by default, expandable) |
| **writing** | the visible answer is streaming |
| **tool** | a tool call is running (`web_search`, `fetch_page`, …) |

When a turn is cut, the pill reports why: `stopped: repetition` (loop detector) or
`near the context limit`.

## Transcript details

- **Mention chips** — `→ Researcher` next to the paragraph that called another agent, with the
  sentence that motivated it. The called column shows `called by Architect`.
- **Hand-off markers** — `[[PASSA A: …]]` is removed from the text and the interruption is shown
  inline.
- **Tool cards** — collapsible blocks with the tool, its arguments and the result; the search engine
  that answered is part of the result.
- **Reasoning blocks** — hidden by default, expandable per turn.
- **Auto-scroll** — the view follows the newest text unless you scroll up; scrolling back to the
  bottom re-enables it.

## Settings tabs

| Tab | Content |
|---|---|
| **general** | context, compression threshold, tokens per turn, turn limit, temperature, GPU layers, flash attention, KV type, auto-tune, embeddings engine |
| **backend** | local/remote backends: base URL, API key, model picker, **Test** |
| **ui** | interface appearance (below) |
| **search** | provider, keys, max results, **Test** |
| **gpu** | detected devices, usable vs excluded, VRAM |
| **personalities** | count (1–3), prompt editors per personality |
| **models and downloads** | installed models, HuggingFace search, quant verdicts, delete files |

### UI tab

| Setting | Range |
|---|---|
| **language** | English, Italian, German, French, Spanish |
| **text size** | 0.85 – 1.6 |
| **font family** | system, sans, serif, mono |
| **density** | comfortable, compact |
| **line height** | 1.3 – 1.9 |
| **corner radius** | 0 – 16 px |
| **accent colour** | swatch picker |
| **timestamps** | on/off |
| **token counter** | on/off per bubble |
| **markdown** | on/off, with a live preview in the panel |

Changes preview live in the pane; *Save* persists them to `dati/impostazioni.json`.

## Accessibility and readability

Density, text size and line height are independent, so compact layout with large text is possible.
The markdown preview shows exactly how the transcript will render — including tables and code
blocks — before you commit the change.
