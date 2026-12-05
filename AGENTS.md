# AGENTS.md — layer-ffmpeg

Standalone candy repo for the `ffmpeg` layer — the full FFmpeg build (libx264 and
libx265 encoders) with `ffmpeg` and `ffprobe`. The candy lives in `charly.yml` at
the repo root: the per-distro package arm, the Fedora RPM Fusion free repos,
the `check:` assertions, and the embedded `skill:` entity projected into the
marketplace corpus as `/charly-selkies:ffmpeg`.

Canonical files:

- `charly.yml` — the `ffmpeg:` candy entity and the `ffmpeg-skill:` skill entity.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-selkies:ffmpeg` — the owning skill. The Fedora repo choice, the
  codec set, and the downstream consumers. Load before editing or troubleshooting
  the layer.
- `/charly-image:layer` — the candy authoring reference (`charly.yml` schema,
  `plan:` step verbs incl. `check:`, per-distro `distro:` arms, package/repo
  blocks). Load before editing any entity field or plan step.

## Build / validate / test

- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no
  per-repo candy gate** and ships only `.github/workflows/tag-on-merge.yml`.
- The candy's `plan:` `check:` steps are the functional evidence: the
  `/usr/bin/ffmpeg` and `/usr/bin/ffprobe` binaries plus their version banners
  (`ffmpeg version` / `ffprobe version`), the libx264/libx265 encoder check, and
  the package-installed check. They must stay valid on the `arch`/`fedora` arms
  they run on.
- On Fedora the package comes from RPM Fusion free, deliberately not Fedora's own
  `ffmpeg-free` (no libx264/libx265); the encoder and package checks fail when dnf
  resolves `ffmpeg` to `ffmpeg-free`.

## Modify this repo

- Edit the `ffmpeg:` candy entity AND the `ffmpeg-skill:` skill entity in
  `charly.yml` together. The skill is the projected usage source, so a package,
  repo, or behaviour change not mirrored in the skill leaves the corpus stale.
- Keep `ffmpeg` as the single authoritative install point: downstream candies
  declare `require: ffmpeg` rather than adding a Fedora codec repo themselves.
- New behaviour claims belong in the `plan:` as an observable `check:` step, and
  in the skill body.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
