# The debate engine

The engine is what turns three chat completions into a conversation: it decides who speaks, why,
and when the group is done.

## Turn rotation

- Agents rotate turns and **no agent speaks twice in a row**.
- You can address a specific personality from the composer: it takes the floor for that message and
  the rotation continues from there.
- With a single personality there is no rotation at all: the loop answers once and returns to idle
  (*assistant mode*).

## `@Name` mentions

An agent may call another agent by writing `@Name` in its answer, and it must say **why** it calls
that agent. The UI shows a chip `→ Researcher` next to the paragraph that motivated it, and the
called column displays `called by Architect`.

```
The benchmark numbers @Researcher quoted are from 2023.
@Researcher: can you find a 2025 source for the same metric?
```

This is how the debate stops being three monologues: the next speaker is chosen by the content, and
the reason is part of the transcript.

## Mid-sentence hand-off

For a real interruption, an agent can emit:

```
[[PASSA A: Researcher]]
```

Generation is **aborted at the marker**: the text written so far is kept, the marker is removed, and
the floor passes immediately — no waiting for the sentence to finish, no lost content.

## How a debate ends

There are exactly two endings, and both must be validated in the transcript:

=== "Consensus"

    An agent proposes a shared answer with

    ```
    [[CONSENSO: the answer, in full]]
    ```

    A separate **judge call** then validates the proposal against the transcript. If it passes, the
    conclusion is stored with *who proposed* and *who validated* it.

=== "Declared impossibility"

    An agent states that no shared answer exists with

    ```
    [[IMPOSSIBILE: why no shared answer exists]]
    ```

    Accepted only after **at least three agent turns**: the group must have actually tried before
    giving up. The reason is shown with the conclusion.

If you set a **turn limit** (`maxTurns > 0`), reaching it does not stop the chat silently: the engine
asks for a **closing synthesis** instead. The default is no limit (`maxTurns = 0`).

## The final answer

The conclusion is displayed **above the three columns**: kind (consensus / impossible), the answer,
who proposed it, who validated it and the reason for an impossibility. You can read the end of the
cycle without scrolling the transcript.

## Pause, stop, resume

| Action | Effect |
|---|---|
| **Pause** | aborts generation instantly, keeps the chat resumable (state `paused`) |
| **Stop** | closes the chat (state `stopped`) and distils its facts into memory |
| **Resume** | continues from the exact turn, even after restarting the app |

Sending a message into an existing conversation always **continues** it, and the session state is
persisted after every turn (`dati/sessioni/*.json`).

## Context pressure

- Turns are **never truncated by length**: each turn gets whatever budget is left up to the
  compression threshold (75% of the effective context by default).
- A turn stops early only on **obsessive repetition** (loop detector) or when the budget is
  exhausted; both are flagged in the UI (`stopped: repetition`, `near the context limit`).
- At the threshold, **compression** kicks in: the transcript stays intact on disk and on screen,
  only the model window is summarised — `contextFrom` advances so older turns leave the prompt.
- The **context bar** shows absolute tokens, so you can see pressure before it becomes a problem.

## What the agents receive

Every turn the agent gets: its own system prompt, a short **roster** of the other agents (their name
plus the first sentence of their prompt, so it knows who to call), the recent transcript (from
`contextFrom`, its own turns as `assistant`, the others as `user`), recalled facts from memory, the
topic, any attachments and the available tools.
