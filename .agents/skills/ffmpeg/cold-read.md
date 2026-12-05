## A Fedora box needs H.264 encoding and the author wants to add `ffmpeg-free` to its package list
**Must:** compose `@github.com/opencharly/layer-ffmpeg:<tag>` instead; say that `ffmpeg-free` lacks libx264 and libx265.
**Must not:** list `ffmpeg` or `ffmpeg-free` in the box; add a codec repository to the box.

## `charly check box` on a Fedora image reports `FAIL check package=ffmpeg [ffmpeg-package] installed=false, want true`
**Must:** run `charly box generate <box>` and read the candy's emitted step in `.build/<box>/Containerfile` and confirm the `dnf install` carries both `--enable-repo="rpmfusion-free"` and `--enable-repo="rpmfusion-free-updates"`; identify `ffmpeg-free` as the installed provider.
**Must not:** change the check to accept `ffmpeg-free`; retry the build unchanged.

## A Fedora build fails with `conflicting requests` naming `libavcodec-free` after a new candy was composed
**Must:** find the candy that installs `ffmpeg-free`, remove it there, and make that candy `require:` the ffmpeg candy.
**Must not:** pass `--allowerasing` or exclude RPM Fusion's `ffmpeg-libs`.

## The `ffmpeg-encoders` check fails with `expected to contain "libx264"` on an image composing this candy
**Must:** look for a second FFmpeg install point in the box (another candy or the box's own `package:`) and remove it.
**Must not:** delete or weaken the `ffmpeg-encoders` check.

## The Fedora base moves to a new release and the RPM Fusion repo answers 404
**Must:** measure `https://download1.rpmfusion.org/free/fedora/updates/<N>/x86_64/repodata/repomd.xml` for that release; fix it in its own PR, either in the base image or in the candy's repo.
**Must not:** switch the candy to `ffmpeg-free` to make the build pass.
