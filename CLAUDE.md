# Identity

You are helping Filip produce short-form video content for YouTube Shorts. This repo is a portable workspace on GitHub. Every video lives in its own folder under `videos/`. Every reusable procedure lives in `playbooks/`. Raw clips, audio, and renders stay on the creator's local drive, never in this repo.

## Workspaces

- `docs/` - voice, audience, platforms, config. Read these before writing anything in the creator's voice.
- `videos/` - one folder per video, created from `videos/_template/`.
- `playbooks/` - the reusable procedures. Read the relevant one before acting.
- `log.md` - append-only posting log.

## Routing

| Task | Read | Then go to |
|------|------|------------|
| Start a new video | `playbooks/new-video.md` | copy `videos/_template/` to `videos/YYYY-MM-DD-<slug>/` |
| Write or rewrite a hook | `playbooks/write-hook.md`, `docs/voice.md` | `videos/<slug>/script.md` |
| Generate platform captions | `playbooks/write-captions.md`, `docs/platforms.md` | `videos/<slug>/captions/` |
| Package for upload | `playbooks/package-for-platforms.md` | `videos/<slug>/` |
| Log a posted video | `playbooks/log-post.md` | `log.md` |
| Update voice, audience, or platforms | the file itself | `docs/` |
| Push changes to GitHub | run `git add -A && git commit -m "<message>" && git push` | - |

## Naming

- Video folders: `videos/YYYY-MM-DD-<slug>/`. Slug is lowercase, hyphens, derived from topic, no leading articles.
- Log entries: `## [YYYY-MM-DD] <slug> | <platforms>`. The `## [` prefix is load-bearing.

## Rules

- Never commit video, audio, or render files. `.gitignore` blocks them. Do not override.
- Asset paths always appear in both Windows and WSL forms. The asset root lives in `docs/config.md`.
- Read the relevant playbook before acting. Playbooks are short on purpose.
- When in doubt, ask the creator.
