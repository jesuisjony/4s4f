# Lyrics Sync Report - Experiment

## Scope

- Album slug: experiment
- Validation target: `lyrics/experiment/srt/*.srt`
- Total files: 18

## What Was Checked

- Canonical naming and ordering (`01-...` through `18-...`)
- Cue index presence
- Timestamp parsing (`HH:MM:SS,mmm --> HH:MM:SS,mmm`)
- Non-positive cue duration
- Out-of-order starts
- Overlap between consecutive cues

## Result

- Structural sync status: pass
- Files passing structural checks: 18/18
- Structural errors found: 0

## Metadata Sync

- `metadata/experiment/tracks.json` contains `lyrics_srt_file` and `lyrics_status` per track
- Expected entries confirmed: 36 (18 `lyrics_srt_file` + 18 `lyrics_status`)
- Track markdown files in `lyrics/experiment/*.md` marked as `lyrics_status: srt-imported` and `lyrics_provenance: srt`

## Per-File Stats

Format: `file | cue_blocks | first_cue_ms | last_cue_ms | structural_errors`

- `01-1-john-1-1-4-hebrew.srt | 40 | 80 | 211754 | 0`
- `02-1-john-1-1-4-english.srt | 58 | 1197 | 184947 | 0`
- `03-1-reyes-18-16-46-spanish.srt | 228 | 7948 | 399934 | 0`
- `04-2-timothy-4-1-8-english.srt | 56 | 0 | 137313 | 0`
- `05-apocalipsis-1-spanish.srt | 176 | 368 | 314521 | 0`
- `06-apocalipsis-13-spanish.srt | 78 | 129 | 260266 | 0`
- `07-apocalipsis-22-spanish.srt | 90 | 798 | 400610 | 0`
- `08-jeremias-14-spanish.srt | 97 | 0 | 310851 | 0`
- `09-jeremias-3-spanish.srt | 119 | 0 | 371754 | 0`
- `10-juan-15-spanish.srt | 70 | 21911 | 239760 | 0`
- `11-lamentations-1-hebrew.srt | 134 | 16596 | 283439 | 0`
- `12-lamentations-1-english.srt | 166 | 319 | 266029 | 0`
- `13-mateo-23-8-39-spanish.srt | 116 | 2044 | 381942 | 0`
- `14-mateo-24-part-1-spanish.srt | 51 | 14490 | 254081 | 0`
- `15-mateo-24-part-2-spanish.srt | 139 | 13005 | 431250 | 0`
- `16-psalm-23-hebrew.srt | 13 | 14441 | 98855 | 0`
- `17-salmo-137-spanish.srt | 55 | 9814 | 187818 | 0`
- `18-salmo-23-spanish.srt | 30 | 19786 | 160770 | 0`

## Important Limitation

This validation confirms subtitle file structure and internal timing consistency only.
It does not prove semantic/audio alignment (for example, exact word-to-audio placement).

## Manual QA Recommended

- Spot-check each track at intro, mid-song, and ending
- Verify language/scripture lines match the intended source text
- Check for early/late caption perception on sustained notes and fast phrases
- Confirm no missing refrains or repeated lines were collapsed incorrectly
