# Experiment Release Plan

## Scope

- Album slug: experiment
- Artist/project: 4s4f
- Distributor target: Ditto
- Primary track source: Suno exports in WAV

## Inputs

- Audio: songs/experiment
- Cover art: assets/experiment/album.png
- Cover animation: assets/experiment/album-animation.mp4
- Profile image: assets/profile.png
- Album metadata: metadata/experiment/album.json
- Track metadata: metadata/experiment/tracks.json

## Current State

- 18 track files are present in songs/experiment.
- Legacy filenames still contain style tags.
- Rename map is prepared in metadata/experiment/rename-map.csv.
- Lyrics files are scaffolded and marked missing until populated.

## Release Gate

All must be true before upload:

- Metadata complete for every track
- Canonical track names approved
- Lyrics status at least partial for every track
- Cover art validated for dimensions/profile
- Missing assets log has no critical blockers

## Open Items

- Confirm final album title
- Fill Suno task IDs where available
- Extract or enter lyrics per track
- Decide if style values italian vs italiana should be normalized
- Decide final rename timing (pre-release recommended)
