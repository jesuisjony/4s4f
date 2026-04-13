# 4s4f Task Board

Project: 4s4f (Asaf)
Album slug: experiment
Primary distributor: Ditto
Current phase: Suno-first production and release prep

## 1. Governance and Workflow

- [x] Add one project instruction file for music workflow and constraints
- [x] Add Suno skill playbook
- [x] Add Ditto skill playbook with automation target
- [ ] Keep instructions lean and update only when a real workflow change appears

## 2. Metadata and Naming

- [x] Create album metadata file
- [x] Create track metadata file for current 18 tracks
- [x] Create rename map (legacy filename -> clean filename)
- [ ] Confirm final album title in metadata/experiment/album.json
- [ ] Review and approve all canonical titles in metadata/experiment/tracks.json
- [ ] Decide normalization for style labels italian vs italiana
- [ ] Fill Suno task IDs for each track where available

## 3. Lyrics Pipeline

- [x] Create one lyrics file per track (placeholder)
- [ ] Pull lyrics from Suno metadata/export if available
- [ ] If unavailable, add lyrics manually from approved source texts
- [ ] Mark each lyrics file with final provenance (suno, audio_tag, manual)
- [ ] Update lyrics status in metadata/experiment/tracks.json

## 4. Artwork and Visual Assets

- [x] Album image present: assets/experiment/album.png
- [x] Album animation present: assets/experiment/album-animation.mp4
- [x] Profile image present: assets/profile.png
- [ ] Validate release dimensions and export settings
- [ ] Produce missing platform variants listed in releases/experiment/missing-assets.md
- [ ] Keep visuals non-figurative per project constraint

## 5. Ditto Release Preparation

- [x] Create release plan in releases/experiment/release-plan.md
- [x] Create Ditto checklist in releases/experiment/ditto-checklist.md
- [ ] Complete all preflight items in releases/experiment/ditto-checklist.md
- [ ] Build final upload packet once naming and metadata are frozen
- [ ] Upload through Ditto and save confirmation links/IDs

## 6. Platform Rollout

- [ ] Confirm target platforms (Spotify, Apple Music, YouTube Music)
- [ ] Prepare profile/banner assets per platform requirements
- [ ] Publish and verify artist profile alignment (name and branding)
- [ ] Track post-release analytics tasks

## 7. Near-Term Enhancements

- [ ] Add a metadata validation script (future Bun tooling)
- [ ] Add release report generation (json + md)
- [ ] Add optional Ditto automation layer when integration path is verified
