# Chats and sessions

Every conversation is a **session** stored as a single JSON file in `dati/sessioni/`. Nothing is
ever lost by starting a new chat.

## The sidebar

Each row shows the title, the **state**, the turn count and the date. States:

| State | Meaning |
|---|---|
| `running` | the engine is producing turns |
| `paused` | generation aborted, the chat can be resumed from the exact turn |
| `stopped` | closed by you; facts distilled into memory |
| `concluded` | ended with a consensus or a declared impossibility |
| `error` | the last turn failed; the transcript is intact and the chat is resumable |

Click a row to open it. The chat becomes the **active session** of the engine: the previous one is
stopped and saved first, so a turn can never land in another conversation.

## Titles

- A **provisional title** is derived immediately from your first message (first sentence, cut at a
  word boundary, ~58 characters).
- The model then writes a real title — max six words, in the interface language — as soon as the
  server is available, and the row updates without interrupting the debate.
- Long titles wrap to two lines.

## Continuing and deleting

- Opening a past chat and sending a message always **continues** it from the stored turn index.
- A chat can be resumed after quitting the app: `running` is normalised to `paused` on load, so no
  session is left in a phantom state.
- **Deleting a chat deletes the memory it produced** (its turns and its distilled synthesis). The
  confirmation dialog says so — there is no separate "also delete memory" checkbox to forget.

## What is shared between chats

| Shared | Not shared |
|---|---|
| the vector memory (recalled by similarity) | the transcript |
| settings (context size, models, prompts) | the context window (`contextFrom`) |
| downloaded models and cache | turn rotation and conclusions |

This is deliberate: old conversations inform new ones through *facts*, never by being pasted into
the prompt.
