# Tools and web search

Agents can call four tools during a turn. Native tool calling is used when the backend supports it;
otherwise a deterministic marker-based fallback does the same job.

| Tool | What it does |
|---|---|
| `web_search` | searches the web through the configured provider and fallback chain |
| `fetch_page` | downloads a page and extracts its readable text |
| `image_search` | finds images and makes them **visible to the model**: they are attached to the next turn |
| `find_media` | finds video or audio, downloads a direct media file (max 25 MB), samples its frames and transcribes its audio |

Results are rendered as **collapsible cards** in the transcript, so a turn that used three sources
stays readable. Truncated tool-call JSON is discarded instead of crashing the server.

## The search chain

`web_search` tries, in order:

1. the **configured provider** — SearXNG, Brave, Tavily or Google CSE;
2. **Bing HTML** (with `/ck/a` redirect decoding);
3. **Wikipedia**;
4. **DuckDuckGo instant answers**.

The engine that actually answered is written into the tool result, so the agents — and you — can see
whether a fact came from a paid API, a public instance or an encyclopedia entry.

## Configuring a provider

*Settings → search*:

| Provider | Fields |
|---|---|
| **SearXNG** | instance URL (`https://searx.example.org`) |
| **Brave Search** | API key |
| **Tavily** | API key |
| **Google CSE** | API key + search engine id (`cx`) |

Plus **max results** per query and a **Test** button that runs a real query and shows which engine
answered.

!!! warning "Public SearXNG instances"
    They usually answer with a captcha, which the app cannot solve: the search silently degrades to
    the fallback chain. For serious use, point the setting at **your own** SearXNG instance.

## Fetching pages

`fetch_page` performs readability extraction: navigation and menus are dropped, the article text is
returned. Pages that require JavaScript or a login will come back almost empty — in that case the
agent is told to retry with a direct URL or another source.

## Media discovery

`find_media` searches for video or audio and, when it finds a **direct** media URL, downloads it into
`dati/cache/media/`, samples frames and transcribes the audio — the model then reasons on the same
material a manual attachment would produce. It is the tool behind "watch this clip" requests.

URLs supplied by the model are validated before fetching: `localhost`, link-local and private
ranges are refused, so a tool call cannot be used to probe your network. Streaming platforms and
DRM-protected URLs fail with an explicit message instead of an empty result.

## Debugging tool calls

Set `TRIADE_DEBUG_SEARCH=1` before starting the app to get verbose search-chain diagnostics in the
main-process log: which provider was tried, the HTTP status, and why the chain moved on.
