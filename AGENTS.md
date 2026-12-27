# layer-ffmpeg — agent rules

> The org rulebook is the umbrella `AGENTS.md` (opencharly/opencharly). It governs this repo.
> This file adds the rules only this repo has; read the org rulebook first.

## C0 for this repo

- `/charly-selkies:ffmpeg` — before composing, changing or debugging the `ffmpeg` candy.
- `/charly-image:layer` — before editing any field or plan step of `charly.yml`.
- `/charly-check:check` — before changing a `check:` step or running the candy's checks.

## One FFmpeg install point, proven on every distro arm

*Enforces: C4, C8.* **When:** a change touches the candy's packages, repositories or checks.
**Do:** keep `ffmpeg` the single place an image gets FFmpeg — on Fedora RPM Fusion free's
`ffmpeg`, never `ffmpeg-free` — and prove the `ffmpeg-encoders` and `ffmpeg-package` checks on
one box per distro arm the candy declares (`arch`, `fedora`). **Done when:** each arm's
`charly check box` passes both checks with the candy served from the branch.
*Detail:* `/charly-selkies:ffmpeg`.

## The skill node and the skill file agree

*Enforces: C4, C3.* **When:** a change touches the `ffmpeg-skill:` node or the skill's prose.
**Do:** keep the node's `description:` (D-KIND-3) identical to the `description:` in the
frontmatter of `.agents/skills/ffmpeg/SKILL.md`, beside `name`, `family`, `owner` and
`triggers`, and write the skill's body only in that file. **Done when:** the two descriptions
are the same text. *Detail:* `/charly-internals:guidance`.

## The gate

| Change class | Command |
|---|---|
| candy (`charly.yml`) | `charly check box <box>` on a box per distro arm composing the candy (`CHARLY_REPO_OVERRIDE=github.com/opencharly/layer-ffmpeg=<worktree>`), then `charly check run` on a bed whose image stacks it |
| guidance (`*.md`) | the documentation row of the gate matrix in `/charly-internals:git-workflow`: a cold read of the changed page, and a sweep of every claim the change retires |

## Where things are documented

- `charly.yml` — the `ffmpeg:` candy and the `ffmpeg-skill:` routing node.
- `.agents/skills/ffmpeg/SKILL.md` — the skill; `cold-read.md` beside it holds its cold-reader tasks.
- `README.md` — what the candy provides and how to compose it.
