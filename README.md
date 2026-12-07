# transcribe

Not written yet. A command-line tool that turns a YouTube video or audio file
into a transcript with named speakers (markdown, SRT or VTT), using a
speech-to-text model you choose (MAI-Transcribe-2.5 via OpenRouter by
default, or local whisper.cpp), a list of technical terms the model should
expect, and descriptions of the speakers. A second model listens to the
recording and reports passages that are probably wrong.

See [the design](docs/superpowers/specs/2026-12-06-transcribe-design.md).
