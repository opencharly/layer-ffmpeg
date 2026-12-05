# layer-ffmpeg

FFmpeg provides command-line audio/video transcoding and media inspection, in the full build that encodes H.264 with libx264 and HEVC with libx265.

## What it provides

- `ffmpeg` — a candy that installs `/usr/bin/ffmpeg` and `/usr/bin/ffprobe`: from `core`/`extra` on Arch, and on Fedora from the RPM Fusion free repositories, with every package verified against the RPM Fusion free signing key.

## Use it

```yaml
my-box:
  candy:
    base: fedora
    candy:
      - '@github.com/opencharly/layer-ffmpeg:<tag>'
```

Full reference: https://opencharly.ai/recipes/selkies/ffmpeg/

## OpenCharly

**The Agentic DevOps Factory for you and your agents.**

- Documentation: https://opencharly.ai
- Development happens in the [opencharly/opencharly](https://github.com/opencharly/opencharly) umbrella: its README is the development setup, its `AGENTS.md` is the rulebook.
- Issues: file them in this repository, through the org issue form.
