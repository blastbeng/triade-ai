# Images, video and audio

Attach files from the composer or drag and drop them onto the chat. Everything is ingested **once**,
cached in `dati/cache/`, and reused on later turns.

## What each type becomes

| Type | Extensions | How it reaches the model |
|---|---|---|
| **Image** | `png`, `jpg`, `jpeg`, `webp`, `gif`, `bmp` | `image_url` content block through the `mmproj` projector (the Anthropic adapter converts it to a base64 block) |
| **Video** | `mp4`, `mkv`, `webm`, `mov`, `avi` | **6 frames** sampled with ffmpeg, sent as images + the audio track transcribed with whisper.cpp |
| **Audio** | `mp3`, `wav`, `ogg`, `m4a`, `flac`, `opus` | transcribed locally with whisper.cpp |
| **Document** | text files, `pdf`, `docx`, `odt` | text extracted and capped at 120 000 characters |

The default Ornith model has **no audio encoder**: audio always becomes text before it reaches the
model. A video therefore arrives as a few images plus a transcript — good for "what happens in this
clip", not for frame-accurate analysis.

## Requirements for media

- **vision projector** — models without an `mmproj` are not offered by the model picker, because
  images would be silently ignored;
- **ffmpeg** — bundled in the package and fetched by `npm run fetch:bin` in a source checkout;
- **whisper.cpp** — bundled, Vulkan build; the `ggml-base.bin` model ships with the binaries.

With a **remote backend**, images depend on the provider's model (OpenAI and Anthropic accept
images; the Anthropic adapter is type-checked but has not been exercised against a live key yet).
Video and audio are still pre-processed locally, so ffmpeg and whisper must be present.

## Good practices

- **Prefer a few good frames**: a screenshot of an error is worth more than a 10-minute recording.
- **Name files meaningfully**: the name travels with the extracted text and helps the agents refer
  to the right attachment.
- **Documents are capped**: long PDFs are truncated at 120 000 characters, and the truncation is not
  announced to the model — split a big document instead of attaching it whole.
- **Cached, not re-analysed**: re-attaching the same file does not resample or re-transcribe it.
