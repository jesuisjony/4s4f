# Lyrics - Experiment Album

This folder uses one file per song.

Rules:

- Do not auto-generate lyrics in this repository by default.
- Pull lyrics from Suno metadata/export when available.
- If unavailable, enter manually from approved source text.
- Track provenance in each file: suno, audio_tag, or manual.

SRT workflow:

- Store subtitle imports in `lyrics/experiment/srt/`.
- Use canonical names aligned with track order (`01-...` to `18-...`).
- Keep `lyrics_status` and `lyrics_provenance` updated in each track markdown file.
- Mirror SRT path in `metadata/experiment/tracks.json` under `lyrics_srt_file`.

Expected files are listed in metadata/experiment/tracks.json.
