---
name: ffmpeg
description: |-
  Composing, building or troubleshooting the ffmpeg candy: FFmpeg with the libx264 and libx265
  encoders in an image, or an ffmpeg-free conflict on Fedora.
---

# ffmpeg — FFmpeg with its full encoder set in an image

## When to load

Before you compose the `ffmpeg` candy into a box, change its `charly.yml`, or debug an image
whose `ffmpeg` lacks an encoder or whose Fedora build reports a conflict with `ffmpeg-free`.

## Rules that never bend

1. **A box that needs FFmpeg composes this candy.** It never adds a codec repository or lists
   `ffmpeg` / `ffmpeg-free` itself, so every image has one FFmpeg install point.
2. **On Fedora the package is RPM Fusion free's `ffmpeg`, never Fedora's `ffmpeg-free`.**
   `ffmpeg-free` ships neither libx264 nor libx265, the encoders this candy exists for.
3. **The repositories are declared by base URL with a `gpgkey`.** The fedora arm names the RPM
   Fusion free release and updates repositories and the RPM Fusion free signing key, so dnf
   verifies every package it installs from them.
4. **The `ffmpeg-encoders` and `ffmpeg-package` checks are the proof.** Both fail when the
   image holds any FFmpeg other than the one this candy installs.

## The procedure

1. Compose the candy in the box body:

   ```yaml
   my-box:
     candy:
       base: fedora
       candy:
         - '@github.com/opencharly/layer-ffmpeg:<tag>'
   ```

2. Build the box and run the candy's checks:

   ```sh
   charly box build my-box
   charly check box my-box
   ```

   It worked when `ffmpeg-encoders` and `ffmpeg-package` report `PASS`.
3. On a Fedora box, confirm the provider in the image when a check fails: a check step running
   `rpm -qf /usr/bin/ffmpeg` names `ffmpeg-<version>.fc<N>` for RPM Fusion's build and
   `ffmpeg-free-<version>` for Fedora's.

## When it goes wrong

| Symptom | Cause | The ONE action |
|---|---|---|
| `ffmpeg-package` fails with `installed=false` on Fedora | dnf resolved `ffmpeg` to Fedora's `ffmpeg-free`: the RPM Fusion repositories were not enabled for the install | Read the candy's emitted step in `.build/<box>/Containerfile`; the `dnf install` line must carry `--enable-repo="rpmfusion-free"` and `--enable-repo="rpmfusion-free-updates"` |
| `ffmpeg-encoders` fails: `expected to contain "libx264"` | The image holds an FFmpeg build without the encoder (`ffmpeg-free`, or a second FFmpeg install point) | Remove the other FFmpeg source and compose only this candy |
| A Fedora build fails with `conflicting requests` naming `libavcodec-free` | Another candy installs `ffmpeg-free`; RPM Fusion's `ffmpeg-libs` declares `Conflicts:` on the `*-free` libraries | Drop `ffmpeg-free` from that candy and `require:` this one |
| The RPM Fusion repo returns 404 for the Fedora release | RPM Fusion serves no tree for that `$releasever` | Measure `https://download1.rpmfusion.org/free/fedora/updates/<N>/x86_64/repodata/repomd.xml` and fix the base image or the candy's repo in its own PR |

## References

This skill has no reference files. Its cold-reader tasks are in `cold-read.md`. Candy
authoring is `/charly-image:layer`; the check verbs are `/charly-check:check`.
