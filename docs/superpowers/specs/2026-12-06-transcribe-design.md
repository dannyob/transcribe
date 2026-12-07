# transcribe: design

Date: 2026-12-06

## Intent

A command-line tool that turns a video or audio recording (mostly YouTube
videos, often talks and panels on technical subjects) into a transcript with
named speakers, as captions (SRT/VTT), a readable markdown transcript, or
both. Afterwards it writes a report flagging passages that are probably
wrong.

Why: Microsoft's MAI-Transcribe-2.5 (released 2026-12-03) is cheap
($0.10/hour) and claims good accuracy and speaker separation, but
transcription models change every few months. The tool should make the model
a choice, so a newer remote model or a local one can replace it without a
rewrite.

Two inputs make the transcripts better than a plain model run:

- a list of technical terms and phrases that a model is likely to mishear
  (project names, jargon, people's names);
- a list of the speakers, each with a description of how to tell them apart
  (voice, accent, role in the conversation).

## Goals

- `transcribe URL-or-FILE --context CONTEXT.yaml` produces any of:
  `NAME.md`, `NAME.srt`, `NAME.vtt`, and always `NAME.check.md` (the accuracy
  report) unless `--no-check` is given.
- The transcription model is chosen with `--model BACKEND:MODEL`, e.g.
  `openrouter:microsoft/mai-transcribe-2.5` (the default) or
  `whisper:large-v3-turbo`.
- The models for the two LLM passes (speaker naming, accuracy check) are
  chosen with `--names-model` and `--check-model`, using `llm` model ids.
  Default for both: a cheap Gemini Flash model (via llm-gemini), because both
  passes need to hear the audio.
- Speakers in the output are named from the context file; anyone who can't
  be matched stays `Speaker 1`, `Speaker 2`, …. Two speaker numbers may map
  to the same name (diarizers often split one person in two); their turns
  then merge. *(Builder call.)*
- Danny can correct the speaker mapping with `--speaker 2="Bob Example"`
  (repeatable), which overrides the names pass and is kept in the cache, so
  later re-runs keep it. *(Builder call.)*
- Existing output files are never overwritten without `--force`, so hand
  edits to a transcript are not lost by a re-run. *(Builder call.)*
- Re-running with different output formats or a different check model does
  not pay for transcription again (results of each stage are cached).

## Non-goals

- Automatically applying the accuracy check's suggestions. The check is a
  report only; Danny reviews it.
- Live or streaming transcription.
- Uploading captions to YouTube or PeerTube.
- Recordings longer than a backend accepts in one request. The tool says so and stops; chunking long recordings
  is future work, because splitting breaks speaker numbering across chunks.
- A GUI or web page.

## Anti-goals

- Silently changing what was said. Speaker naming only maps speaker numbers
  to names; it never rewrites transcript text. Only the transcription model
  produces words.
- Hiding which model produced a transcript. The markdown header, a VTT
  `NOTE` block and the check report record the transcription model, the LLM
  models used, and the date. SRT has no comment syntax and any cue would
  show on screen, so SRT files carry no such record. *(Builder call.)*

## Inputs

### Context file (YAML), reusable across episodes of one show

```yaml
language: en            # optional; omit to auto-detect
terms:                  # sent to the backend as a phrase list / keyterms / prompt
  - Filecoin
  - libp2p
  - Terminal Values
speakers:
  - name: Alice Example
    description: Host. Low voice, English accent. Opens and closes the show.
  - name: Bob Example
    description: Guest. American, speaks fast, talks about storage networks.
```

Several `--context` files may be given (e.g. a per-show file plus a
per-episode file); their terms and speakers are merged.

### Source

A URL (anything yt-dlp downloads) or a local audio/video file. Audio is
extracted with ffmpeg to mono 16 kHz, in a compact format the backend
accepts (FLAC or MP3), so an hour of speech stays within upload limits.

## Approaches considered

- **A. Standalone CLI using `llm` as a Python library (chosen).** Own
  transcription backends; the LLM passes go through `llm`, so they reuse
  Danny's existing keys and plugins and any `llm` model can be chosen,
  including local ones via llm-mlx. Easier to test and pin than a plugin.
- **B. An `llm` plugin adding `llm transcribe`.** The same code, installed
  into llm's environment. Rejected: tied to llm's environment and plugin API
  for no gain beyond the command prefix; `llm` has no concept of a
  transcription model.
- **C. Extend sumvideo.** Rejected: mixes two jobs, and transcripts are
  wanted for recordings sumvideo never handles. sumvideo can call this tool
  later.

Also found: `llm` 0.38 cannot use MAI-Transcribe directly; none of the
installed plugins registers a speech-to-text model.

## Pipeline

1. **Fetch.** yt-dlp downloads audio (or the local file is used); ffmpeg
   normalises it. Title and metadata are kept for output headers and the
   default output name (slugified title).
2. **Transcribe.** The chosen backend returns a list of segments: start,
   end, text, speaker number (if the backend diarizes), and words with
   times where available. Every backend's response is converted to this one
   internal form, and the raw response is cached as JSON.
3. **Name speakers.** For each speaker number, cut a few short clips of
   that speaker (ffmpeg), and send the clips, a transcript excerpt and the
   speaker descriptions to the names model. It returns a mapping from
   speaker number to name, or "unknown". Skipped if there's no context
   speakers list or the backend didn't diarize.
4. **Write outputs.**
   - Markdown: header (title, source URL, date, models used), then
     paragraphs grouped by speaker turn, each starting with
     `**Name** [hh:mm:ss]`.
   - SRT/VTT: cues from segments, split to caption-length lines (~42
     characters, up to 2 lines, up to ~7 seconds), with the speaker's name
     at the start of a cue when the speaker changes (VTT uses `<v Name>`).
5. **Check.** The check model gets the whole audio, the markdown transcript
   and the context file, and returns a report (`NAME.check.md`) listing
   suspect passages: timestamp, what the transcript says, what was probably
   said, why (misheard term, wrong speaker, missing words, inaudible), and
   a confidence. It also notes speaker attributions it disagrees with.

## Backends

| Backend | Terms | Speakers | Notes |
|---|---|---|---|
| `openrouter:` any of OpenRouter's speech-to-text models | `keyterms[]` (≤1000 terms, ≤100 chars each) or `prompt`, whichever the model accepts | `diarize=true` with `response_format=verbose_json` where the model supports it | One key covers ~30 models. Multipart upload up to 25 MB; larger audio goes as base64 JSON (`input_audio`). |
| `whisper:` local whisper-cli (whisper.cpp) | `--prompt` | none | Free, offline. No speaker numbers, so the names step is skipped and the markdown has no speaker labels. Model file in `~/.cache/whisper-cpp/`. |

The default `--model` is `openrouter:microsoft/mai-transcribe-2.5`. A probe
on 2026-12-06 (14 s of synthetic two-voice speech, cost $0.0004) confirmed
that through OpenRouter it accepts `keyterms[]` ("Libp2p" became "libp2p"),
and with `diarize=true` + `verbose_json` returns `segments[]` and `words[]`
with `start`, `end` and integer `speaker`.

Future backend, not in v1: Azure Speech fast transcription directly
(`phraseList` up to 10,000 terms, longer audio). It needs its own Azure
account and key, and OpenRouter covers what's needed.

Adding a backend means writing one module with a `transcribe(audio, terms,
language, diarize) -> Transcript` function and registering its prefix.

## Keys and configuration

- OpenRouter: `llm`'s stored `openrouter` key (`llm keys get openrouter`), or
  `OPENROUTER_API_KEY`.
- Gemini and other LLMs: whatever `llm` already has.
- Optional config file (`~/.config/transcribe/config.toml`) for default
  models and formats.

## Caching

A work directory per source (keyed by URL or file hash and model) holds the
audio, the raw backend response, the normalised transcript and the speaker
mapping. A stage re-runs only if its inputs changed or `--fresh` is given.
Location: `~/.cache/transcribe/`.

## Build constraints

- Python, uv package from Danny's py-template, Makefile, MIT licence.
- Dependencies kept small: `llm` (library) and `llm-gemini`, `httpx`,
  `pyyaml`, `yt-dlp`; ffmpeg and whisper-cli are external commands. The tool
  has its own environment, so it shares llm's stored keys but not llm's
  installed plugins: other LLM plugins are added with
  `uv tool install --with llm-PLUGIN`. *(Builder call.)*
- The names and check passes need a model that accepts audio. If the chosen
  model doesn't, the tool stops with a clear error naming that model.
  *(Builder call.)*
- Test-driven: backends tested against recorded responses; output writers
  tested against fixture transcripts. Before calling it done, an end-to-end
  run on a real short YouTube video with two speakers.
- Public repo: no private paths or personal context in code, docs or tests.

## Left to the builder

- Internal module layout and class names.
- Exact caption-splitting rules within the limits above.
- Prompt wording for the names and check passes.
- How many clips per speaker, and how long (a few, a few seconds each).
