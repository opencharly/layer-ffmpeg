# ffmpeg

FFmpeg — command-line audio/video transcoding and media inspection.

The `ffmpeg` candy installs the `ffmpeg` package (from the RPM Fusion free
repositories on Fedora, `core`/`extra` on Arch). It ships the
`ffmpeg` transcoder and the `ffprobe` media inspector under `/usr/bin`, both of
which print a version banner to stdout — so their presence and basic operability
are directly verifiable.

This is the full build with the libx264 (H.264) and libx265 (HEVC) encoders, not
Fedora's own `ffmpeg-free`, which ships neither. All candies that need `ffmpeg`
declare it as a dependency rather than independently adding a codec repo, so there
is a single authoritative install point.

## What it provides

| Property | Value |
|---|---|
| Layer / candy | `ffmpeg` |
| Binaries | `/usr/bin/ffmpeg`, `/usr/bin/ffprobe` |
| Distro | `arch`, `fedora` |
| Repo | RPM Fusion free, release and updates (Fedora) |
| Service / port | none |

## How to use it

Compose the layer as an inline list in a box body:

```yaml
my-box:
  candy:
    base: fedora
    candy:
      - '@github.com/opencharly/layer-ffmpeg:v2026.239.1614'
```

Then, inside the built image:

```bash
ffmpeg -version     # ffmpeg version x.y
ffprobe -version    # ffprobe version x.y
```

## Layout

- `charly.yml` — the `ffmpeg:` candy entity (the per-distro package arm, the
  Fedora RPM Fusion free repos, the `check:` assertions) and the embedded
  `ffmpeg-skill:` skill entity.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — this user overview.

## Related

- Owning skill: `/charly-selkies:ffmpeg`
- Depends on it: `/charly-distros:cuda`, `/charly-tools:whisper`,
  `/charly-hermes:hermes-layer`, `/charly-immich:immich`
- [`opencharly/charly`](https://github.com/opencharly/charly) — the charly CLI and image builder
- [`opencharly/opencharly`](https://github.com/opencharly/opencharly) — the umbrella
