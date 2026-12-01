# Personalities

A "personality" is an agent with its own system prompt, its own backend, its own model and — when
several GPUs are available — its own GPU. TriadeAI can run **one, two or three** at the same time.

## The three presets

| Id | English | Italian | Role |
|---|---|---|---|
| `architetto` | Architect | Architetto | shapes the solution, proposes structure, drives to a plan |
| `avvocato` | Devil's Advocate | Avvocato del diavolo | attacks weak points, finds counter-examples, forces justification |
| `ricercatore` | Researcher | Ricercatore | brings facts, sources and checks claims |

The ids (`architetto`, `avvocato`, `ricercatore`) are **stable across languages**. Chat assignments
— which model and GPU a personality uses — are stored per id, so switching the interface language
or editing a prompt never loses them.

## What the count changes

| Personalities | Behaviour |
|---|---|
| **1** | **Assistant mode.** Single column, no rotation, no consensus, no debate prompts: a dedicated `MODALITÀ ASSISTENTE` system prompt is used, the loop answers once and goes back to idle. This is the plain ChatGPT/OpenWebUI-style chat. |
| **2** | Architect and Devil's advocate alternate turns. |
| **3** (default) | Architect, Devil's advocate and Researcher alternate turns. |

Change the count in *Settings → personalities*. Default prompts follow the interface language and
are regenerated only while they are still untouched: once you edit a prompt, your text is kept.

## Editing a prompt

*Settings → personalities* shows one editor per personality with the number of active personalities
on top. The prompt is the only place the agent's role is defined — the engine adds the mechanics
(turn rotation, mention syntax, conclusion markers) around it, not inside it.

Practical notes:

- keep the role short and specific: the debate rules already explain mentions and markers;
- asking the agent to answer in bullet points survives the whole debate, including the final
  conclusion;
- a personality that must not use tools can be told so in its prompt — tool availability is still
  governed by the backend's capabilities.

## Per-chat assignments

A chat remembers, per personality:

- the **backend** (`llama`, `openai`, `anthropic`, `ollama`);
- the **model** for that backend (local catalogue or the provider's list);
- the **GPU**, when more than one usable dedicated GPU exists.

Switching a personality to another backend and back restores its previous model, because choices
are stored per personality *and* per backend. The composer lets you pick who answers the next
message; the columns are never forced out of rotation.
