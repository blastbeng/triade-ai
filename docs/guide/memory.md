# Memory

TriadeAI keeps a **local vector store** so that a new turn can recall what past sessions established
— without pasting old transcripts into the prompt.

## What is stored

| Entry | When |
|---|---|
| **Turn** | every agent turn of every chat |
| **Distilled facts** | a compact set of reusable facts, written when a chat is stopped or concluded |

Storage lives in `dati/memoria/`:

```
meta.json      texts, hashes, block positions, embedder tag
vectors.bin    one float32 vector per entry
```

Nothing leaves the machine unless you configure a remote embedding engine.

## Recall

When a turn needs context, the store embeds the query and returns the most similar entries by
**cosine similarity**. Recalled entries are injected as background facts — clearly separated from the
transcript — so an agent can use them without pretending they were said in this chat.

Only the vector memory is shared between chats; each chat keeps its own transcript and context
window. Past sessions are *recalled by similarity*, never pasted in.

## Embedding engines

*Settings → general → embeddings*:

| Engine | Model |
|---|---|
| `llama` (default) | local GGUF, `Qwen3-Embedding-0.6B-Q8_0.gguf` |
| `openai` | a remote embedding model name |
| `ollama` | a model served by your Ollama instance |

The **Test** button embeds a probe string and reports the exact error. If the configured engine is
not reachable, the app falls back to a built-in **hashed n-gram embedding** (`hash-768`): recall still
works, with lower quality. When the engine or dimension changes, existing entries are re-indexed from
their stored text on the next start.

## Deleting

- **Deleting a chat deletes the memory it produced** — both its turns and its distilled synthesis.
- Single entries can be deleted from the **memory panel**; the change is persisted immediately.
- Removing `dati/memoria/` resets memory completely. Sessions are unaffected.

## Privacy

The store contains conversation content in plain JSON. Treat `dati/` like the chat history itself:
back it up if you care about it, and delete it before handing the machine over.
