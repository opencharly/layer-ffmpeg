---
name: ffmpeg
description: 'FFmpeg multimedia framework (the full build with libx264/libx265;
  RPM Fusion free on Fedora).

  Use when working with the ffmpeg candy.'
---

# ffmpeg -- FFmpeg multimedia

## Candy Properties

| Property | Value |
|----------|-------|
| Install files | `charly.yml` (packages only) |
| Depends | none |
| Repo | RPM Fusion free, release and updates (Fedora); `core`/`extra` (Arch) |

## Packages

RPM: `ffmpeg` from RPM Fusion free — the full build with the libx264 (H.264) and libx265 (HEVC) encoders. The candy declares the RPM Fusion free release and updates repositories by base URL, with the RPM Fusion free signing key, so dnf verifies every package it installs from them.

**Note:** This is NOT Fedora's own `ffmpeg-free`, which ships neither encoder. The candy's `ffmpeg-encoders` and `ffmpeg-package` checks fail if dnf resolves `ffmpeg` to `ffmpeg-free`.

Pac: `ffmpeg` from Arch `core`/`extra`, which carries both encoders.

## Usage

```yaml
# a box composing this candy — the candy list is inline
my-box:
  candy:
    base: fedora
    candy: [ffmpeg]
```

All candies that need ffmpeg should declare it as a dependency rather than independently adding a codec repo. This ensures a single authoritative install point.

## Used In Boxes

- `hermes` (via `hermes` candy `require: ffmpeg`)
- `hermes-playwright` (via `hermes` candy `require: ffmpeg`)
- `immich` (via `immich` candy `require: ffmpeg`)
- `immich-ml` (via `immich` candy `require: ffmpeg`)
- CUDA-based boxes (via `cuda` candy `require: ffmpeg`)
- Whisper-based boxes (via `whisper` candy `require: ffmpeg`)

## Related Candies
- `/charly-distros:cuda` — Depends on ffmpeg for GPU video processing
- `/charly-tools:whisper` — Depends on ffmpeg for audio transcoding
- `/charly-hermes:hermes-layer` — Depends on ffmpeg for media tooling
- `/charly-immich:immich` — Depends on ffmpeg for photo/video transcoding

## Related Commands
- `/charly-build:build` — Builds the ffmpeg package into the box
- `/charly-core:shell` — Interactive shell to run `ffmpeg` for media processing

## When to Use This Skill

Use when the user asks about:
- FFmpeg in containers
- Multimedia processing tools
- The `ffmpeg` candy

## Related

- `/charly-image:layer` — candy authoring reference (`charly.yml` schema, `run:`/`check:` step verbs, service declarations)
- `/charly-check:check` — declarative testing (`check:` block, `charly check box`, `charly check live`)
