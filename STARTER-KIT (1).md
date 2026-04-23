# shorts-workshop starter kit

This file is a runbook for Claude Code. When pasted into a Claude Code session started inside a freshly cloned `github.com/fboev01/shorts-workshop` repo, it sets up a complete AI-assisted short-video production workspace for one creator. Read this file top to bottom, then execute each section in order.

The workspace follows the folder-as-workspace pattern taught in Van Clief's Implementation Playbooks (Lesson 1.5 on folder-structure-as-design-system, Lesson 3.2 on GitHub and folder structure): a short routing `CLAUDE.md`, folder-level `README.md` files, `docs/` for voice and configuration, `playbooks/` for reusable procedures, and a strict `.gitignore` that keeps video files out of Git.

## Instructions for Claude Code

You are Claude Code. Execute the sections below in order. Do not skip any. Do not improvise. If a pre-flight check fails, stop and print the exact message shown. Every file you write is already specified in this document; use the contents verbatim, substituting the questionnaire answers where marked.

## Section 1: Pre-flight checks

Run these in order. If any fails, print the stated message and stop.

### Check 1: current directory looks empty

The directory should contain nothing except `.git/` and, at most, a `README.md` or `.gitignore` auto-created by GitHub. Run:

```bash
ls -A | grep -v -E '^(\.git|README\.md|\.gitignore)$' | head -1
```

If that command prints anything, stop and say:

> This folder is not empty. The shorts-workshop kit must run in an empty repo. Either clear this folder, or clone a fresh copy with `git clone git@github.com:fboev01/shorts-workshop.git` into a different location and run me there.

### Check 2: directory is named `shorts-workshop`

```bash
basename "$PWD"
```

If the output is not exactly `shorts-workshop`, stop and say:

> This folder is not named `shorts-workshop`. Please clone the repo with `git clone git@github.com:fboev01/shorts-workshop.git` so the folder name matches the repo name, then run me inside it.

### Check 3: path contains `/fboev01/`

```bash
echo "$PWD" | grep -q '/fboev01/'
```

If the exit code is non-zero, stop and say:

> This folder is not under a `fboev01/` parent path. The kit expects the repo to live at a path like `~/projects/fboev01/shorts-workshop` or `/mnt/c/Users/<you>/fboev01/shorts-workshop` so your workspace mirrors `github.com/fboev01/shorts-workshop`. Please move the repo to such a path (or clone it fresh there) and run me again.

### Check 4: git remote points to `fboev01/shorts-workshop`

```bash
git remote -v 2>/dev/null | grep -q 'fboev01/shorts-workshop'
```

If the exit code is non-zero, stop and say:

> This folder is not a clone of `fboev01/shorts-workshop`. The kit uses GitHub as your portable workspace, so Git must be set up first. Please run `git clone git@github.com:fboev01/shorts-workshop.git` in your projects folder, then run me inside the cloned folder.

If all four checks pass, continue to Section 2.

## Section 2: Show the git primer to the user

Print the following message to the user verbatim:

```
You are about to set up your shorts-workshop. A few words about Git and GitHub before we start.

This repo lives on GitHub. That means your workspace is portable. You can open it on your laptop, your desktop, or any machine with Git and Claude Code, and it is the same workspace. Nothing you create here is ever stuck on one computer.

You will touch two Git commands yourself, ever:

1. `git clone git@github.com:fboev01/shorts-workshop.git` - one time, on a new machine, to pull the workspace down.
2. `git pull` - on a machine you've already cloned to, before you start working, to get the latest.

Everything else (saving your work back, making commits, pushing to GitHub) I will do for you. When you finish a session and want to save, just tell me "push the changes" and I will handle it.

Raw video clips and renders do NOT live in this repo. They live on your Windows drive. In the next questions I'll ask where, and the workspace will reference them by path.

Ready? I'm going to ask you some questions so the workspace matches how you work.
```

## Section 3: Onboarding questionnaire

Ask these questions using AskUserQuestion, one at a time, in the order listed. Store each answer in memory. You will reference these answers as placeholders in Section 4.

| # | Variable | Type | Question | Options |
|---|----------|------|----------|---------|
| 1 | `{DISPLAY_NAME}` | free text | What display name or brand name should the AI use when it refers to you? | free text |
| 2 | `{WINDOWS_ASSET_PATH}` | free text | What's the full Windows path to the folder where you keep your video clips, exports, and CapCut projects? Example: `D:\creator-assets`. | free text |
| 3 | `{PLATFORMS}` | multi-select | Which platforms do you post short videos to? | YT Shorts, TikTok, Instagram Reels, X, LinkedIn, Facebook Reels |
| 4 | `{HANDLE_PER_PLATFORM}` | free text per selected platform | What's your account handle on {platform}? | free text, asked once per selected platform |
| 5 | `{LANGUAGE}` | free text | What language do you write scripts and captions in? | free text |
| 6 | `{TYPICAL_LENGTH}` | single-select | How long is a typical video for you? | 15s, 30s, 60s, 90s, varies |
| 7 | `{POSTING_RHYTHM}` | free text | What's your posting rhythm? Example: "3 per week, any day" or "daily weekdays". | free text |
| 8 | `{VOICE_NOTES}` | free text (may be blank) | Anything about your voice or tone you want the AI to remember? Phrases you use, phrases you avoid, energy level, pacing. Leave blank if you'd rather add this later. | free text |
| 9 | `{STYLE_SENTENCE}` | free text | In one sentence, what kind of short videos do you make? | free text |

After you collect all answers, compute `{WSL_ASSET_PATH}` from `{WINDOWS_ASSET_PATH}` using this rule:

- Lowercase the drive letter.
- Replace `<letter>:\` with `/mnt/<letter>/`.
- Replace all `\` with `/`.
- Strip any trailing slash.

Examples:

- `D:\creator-assets` becomes `/mnt/d/creator-assets`
- `C:\Users\fboev\Videos\shorts` becomes `/mnt/c/Users/fboev/Videos/shorts`

Compute `{PLATFORMS_COMMA_SEPARATED}` by joining the platforms selected in Question 3 with `, ` (comma + space), using their display names (e.g., `YouTube Shorts, TikTok, Instagram Reels`).

## Section 4: Scaffold the workspace

Write each file below using the Write tool. Create directories as needed. Substitute every `{PLACEHOLDER}` with the corresponding questionnaire answer. For files that depend on which platforms were selected, follow the conditional rules stated in the file's section.

### File: `CLAUDE.md`

```markdown
# Identity

You are helping {DISPLAY_NAME} produce short-form video content for {PLATFORMS_COMMA_SEPARATED}. This repo is a portable workspace on GitHub. Every video lives in its own folder under `videos/`. Every reusable procedure lives in `playbooks/`. Raw clips, audio, and renders stay on the creator's local drive, never in this repo.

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
```

### File: `README.md`

```markdown
# shorts-workshop

{DISPLAY_NAME}'s short-video production workspace.

Open a Claude Code session in this folder, then ask for what you need:

- "Start a new video about X"
- "Write the hook for the most recent video"
- "Generate captions for today's video"
- "Log that I posted today's video"
- "Push the changes"

## How this works

Every video is a folder under `videos/`. Every reusable procedure is a markdown file under `playbooks/`. Your voice, audience, platforms, and configuration live under `docs/`. The AI reads those files and does the work.

## Your raw clips live outside this repo

CapCut projects, raw clips, and exported videos live on your Windows drive at `{WINDOWS_ASSET_PATH}`. This repo only holds text: briefs, scripts, captions, notes, logs. That keeps Git fast and lets you clone the workspace anywhere without dragging gigabytes with it.

## Git in one minute

This repo lives on GitHub, which makes your workspace portable across machines.

- Start on a new machine: `git clone git@github.com:fboev01/shorts-workshop.git`
- Sync to the latest version: `git pull`
- Save your work back: ask Claude Code to "push the changes"

If you're unsure, ask Claude Code. You do not need to learn more Git than this.
```

### File: `docs/config.md`

```markdown
# Configuration

Captured during onboarding. Edit freely as things change.

## Identity

- Display name: {DISPLAY_NAME}
- Language: {LANGUAGE}
- Typical video length: {TYPICAL_LENGTH}
- Posting rhythm: {POSTING_RHYTHM}
- Content style: {STYLE_SENTENCE}

## Asset storage

Raw clips, audio, CapCut project files, and rendered exports live outside this repo.

- Windows path: `{WINDOWS_ASSET_PATH}`
- WSL path: `{WSL_ASSET_PATH}`

Every `clip-notes.md` in a video folder references clips using these roots.

## Platforms and handles

{PLATFORMS_TABLE}
```

For `{PLATFORMS_TABLE}`, build a markdown table with two columns (`Platform`, `Handle`) and one row per selected platform, using the handles collected in Question 4. Example:

```markdown
| Platform | Handle |
|----------|--------|
| YouTube Shorts | @fboev |
| TikTok | @fboev |
```

### File: `docs/voice.md`

```markdown
# Voice

Voice notes captured during onboarding. Edit freely as your voice sharpens.

## Notes

{VOICE_NOTES_OR_PROMPT}

## Content style

{STYLE_SENTENCE}
```

If `{VOICE_NOTES}` is blank or only whitespace, substitute `{VOICE_NOTES_OR_PROMPT}` with:

> Not yet captured. Add notes here as you learn what works: phrases you use, phrases you avoid, tone, energy, pacing.

Otherwise, substitute `{VOICE_NOTES}` verbatim.

### File: `docs/audience.md`

```markdown
# Audience

Who you are talking to. Fill this in as you learn.

- Who they are:
- What they want:
- What they scroll past:
- What makes them stop:
- What makes them share:
```

### File: `docs/platforms.md`

Start with this header:

```markdown
# Platforms

Per-platform rules for the platforms {DISPLAY_NAME} posts to. The AI reads this when writing captions or packaging for upload.
```

Then append one section per platform selected in Question 3, drawing from the library below. Do not include sections for platforms the user did not select.

#### YouTube Shorts section

```markdown

## YouTube Shorts

- Aspect ratio: 9:16, up to 60 seconds (3 minutes supported, but shorter performs better).
- Title: up to 100 characters. Front-load the hook.
- Description: up to 5000 characters, but only the first ~100 are visible without expanding. Put the value statement first.
- Hashtags: 3-5 relevant, plus `#Shorts`. Place at the end of the description.
- Pinned comment: useful for CTAs, links, or clarifications the description can't hold.
- Cover: pick a custom thumbnail frame if possible. Defaults perform worse.
```

#### TikTok section

```markdown

## TikTok

- Aspect ratio: 9:16, 15 seconds to 3 minutes (60 to 90 seconds performs best for clip-compilation style).
- Caption: up to 2200 characters, but aim for under 150. TikTok caption voice is conversational and direct.
- Hashtags: 3-5 niche hashtags plus 1-2 broad. Do not hashtag-spam.
- Sound: original audio or trending sound. Note in `script.md` which you used.
- The first frame and first second matter more than on any other platform. Rewrite the hook if it needs a "wait for it" moment.
```

#### Instagram Reels section

```markdown

## Instagram Reels

- Aspect ratio: 9:16, up to 90 seconds.
- Caption: up to 2200 characters. Aim for one to three sentences.
- Hashtags: 3-5. Place at the end of the caption, or in the first comment.
- Alt text: write a short one if the visuals carry meaning.
- Cover frame: pick one manually. Default covers perform worse.
```

#### X section

```markdown

## X

- Video: up to 2 minutes 20 seconds for most accounts (longer for premium).
- Caption: 280 characters hard cap. Front-load the hook.
- Hashtags: 0-2, only if they add reach. X culture tolerates zero hashtags.
- If the context needs more than 280 characters, post a short thread under the video.
```

#### LinkedIn section

```markdown

## LinkedIn

- Video: up to 10 minutes in feed; under 60 seconds performs best for shorts-style content.
- Caption: up to 3000 characters. LinkedIn rewards longer captions with context. Lead with a hook line, then a paragraph of framing.
- Hashtags: 3-5. Industry-specific beats broad.
- Tone: more professional than TikTok, less corporate than a press release.
```

#### Facebook Reels section

```markdown

## Facebook Reels

- Aspect ratio: 9:16, up to 90 seconds.
- Caption: large limit, but aim for under 150 characters.
- Hashtags: 3-5.
- Facebook cross-posts from Instagram but reaches a different audience. Do not assume one copy fits both platforms.
```

### File: `videos/README.md`

```markdown
# videos/

One folder per video. Naming: `YYYY-MM-DD-<slug>/`.

Each video folder contains:

- `brief.md` - one-liner, goal, angle, target platforms for this video
- `script.md` - hook, body, CTA
- `clip-notes.md` - source clips with asset paths on the Windows drive
- `captions/` - one file per platform this video will post to

To start a new video, use the playbook at `playbooks/new-video.md`.
```

### File: `videos/_template/brief.md`

```markdown
# Brief

## One-liner


## Goal


## Angle


## Target platforms


## Length


## Notes
```

### File: `videos/_template/script.md`

```markdown
# Script

## Hook (first 3 seconds)


## Body


## CTA
```

### File: `videos/_template/clip-notes.md`

```markdown
# Clip notes

Source clips for this video. Paths use the asset root from `docs/config.md`.

Asset root (Windows): `{WINDOWS_ASSET_PATH}`
Asset root (WSL): `{WSL_ASSET_PATH}`

## Clip 1

- Description:
- Windows path: `{WINDOWS_ASSET_PATH}\<relative>`
- WSL path: `{WSL_ASSET_PATH}/<relative>`
- Timestamps:
- Why it's in this video:

## Clip 2

- Description:
- Windows path:
- WSL path:
- Timestamps:
- Why it's in this video:
```

### File(s): `videos/_template/captions/<platform>.md`

Create one file per platform selected in Question 3. Use the slug form below for the filename (lowercase, hyphens):

- YouTube Shorts -> `youtube-shorts.md`
- TikTok -> `tiktok.md`
- Instagram Reels -> `instagram-reels.md`
- X -> `x.md`
- LinkedIn -> `linkedin.md`
- Facebook Reels -> `facebook-reels.md`

Each file contains this template, with `{PLATFORM}` substituted:

```markdown
# {PLATFORM} caption

## Caption


## Hashtags


## Notes
```

### File: `playbooks/README.md`

```markdown
# playbooks/

Reusable procedures. Each one is a short, self-contained markdown file.

When you (Claude Code) are about to do one of these tasks, read the relevant playbook first. Do not skip.

- `new-video.md` - start a new video folder
- `write-hook.md` - draft the first 3 seconds
- `write-captions.md` - write per-platform captions
- `package-for-platforms.md` - final pre-upload checklist
- `log-post.md` - append to the posting log
```

### File: `playbooks/new-video.md`

```markdown
# Playbook: start a new video

When the creator says "start a new video about X" or similar:

1. Determine today's date in `YYYY-MM-DD` (creator's local time).
2. Derive a slug from the topic: lowercase, hyphens, no leading articles, no punctuation, 2-6 words max.
3. Create `videos/<date>-<slug>/` by copying `videos/_template/` recursively.
4. Fill `videos/<date>-<slug>/brief.md` by asking the creator for:
   - One-liner: short, concrete description of the video.
   - Goal: what the video is supposed to do (entertain, inform, convert).
   - Angle: the specific frame or idea.
   - Target platforms: default to all platforms in `docs/config.md` unless the creator narrows the list.
   - Length: default from `docs/config.md` unless the creator specifies.
5. Ask whether the creator has source clips to note now. If yes, fill `clip-notes.md` using the paths from `docs/config.md`.
6. If the creator wants a script immediately, load `playbooks/write-hook.md` and draft the hook in `script.md`.
7. Do not create caption files yet. Captions pull from the finished script.
8. When the creator wants to save, run: `git add -A && git commit -m "new video: <slug>" && git push`.
```

### File: `playbooks/write-hook.md`

```markdown
# Playbook: write the hook

The hook is the first 3 seconds. It decides whether anyone watches.

Read `docs/voice.md` and the video's `brief.md` before drafting.

## Hook formulas

- **Curiosity gap**: state the surprising thing, withhold the reason. "Most people do X. That's why they fail."
- **Pattern interrupt**: say the unexpected thing first. "Stop using [common tool]."
- **Promise**: name the outcome up front. "In 30 seconds you'll know how to X."
- **Callout**: name the exact person watching. "If you're a [role] struggling with [pain], watch this."
- **Question**: ask the thing the viewer is already thinking. "Ever wonder why X never works?"

## Rules

- One sentence. Max 12 words.
- No throat-clearing ("So I was thinking...", "Hey everyone...").
- No greeting. The viewer did not knock on your door.
- Say the hook out loud. If it's awkward to speak, it's wrong.

Offer 3 hook variants. Let the creator pick one, then write it into `script.md` under `## Hook (first 3 seconds)`.
```

### File: `playbooks/write-captions.md`

```markdown
# Playbook: write platform captions

Read the video's `brief.md` and `script.md`. Read `docs/platforms.md` for the rules of the platforms this video targets.

For each target platform in `brief.md`, write to `videos/<slug>/captions/<platform>.md`:

- **Caption**: the main text. Respect the platform's character limit.
- **Hashtags**: platform-appropriate count, from `docs/platforms.md`.
- **Notes**: anything platform-specific that matters on upload day (sound choice, pinned comment idea, cover frame note).

Platform rules live in `docs/platforms.md`. Do not duplicate them here.

If a caption file already exists, update it in place. Do not create duplicates.
```

### File: `playbooks/package-for-platforms.md`

```markdown
# Playbook: package for upload

Final checklist before the creator uploads.

For each target platform in the video's `brief.md`:

1. Verify the caption file exists at `videos/<slug>/captions/<platform>.md`.
2. Verify the caption fits the platform's character limit (see `docs/platforms.md`).
3. Verify the hook in `script.md` lands within the first 3 seconds when read aloud.
4. Verify the rendered export exists on the creator's asset drive. Ask the creator if unsure; do not assume.
5. Print a summary: for each platform, the caption and hashtags, ready to copy/paste into the upload page.

After upload, run `playbooks/log-post.md`.
```

### File: `playbooks/log-post.md`

```markdown
# Playbook: log a posted video

Append an entry to `log.md` in the repo root.

Header format (exact):

```
## [YYYY-MM-DD] <slug> | <platforms-comma-separated>
```

Under the header, record:

- Posted at (time, time zone).
- URLs per platform if the creator has them handy.
- Any immediate notes (hook variant used, timing choice, sound choice).

Leave a blank line before the next entry. The `## [` prefix is load-bearing; do not change it. Greps over the log depend on it.

When done, run: `git add log.md && git commit -m "log: <slug>" && git push`.
```

### File: `log.md`

```markdown
# Posting log

Append-only log of posted videos. Newest entries at the bottom.

The `## [YYYY-MM-DD]` prefix is load-bearing. Do not change it; `grep "^## \["` relies on it.
```

### File: `.gitignore`

```
# Video and audio files live on the asset drive, never here.
*.mp4
*.mov
*.mkv
*.avi
*.webm
*.m4v
*.mp3
*.wav
*.m4a

# Secrets
.env
.env.*
!.env.example

# OS and editor cruft
.DS_Store
Thumbs.db
desktop.ini
*.swp
*~

# Node (in case any tooling is ever added)
node_modules/
```

## Section 5: Commit and push

Run these commands:

```bash
git add -A
git commit -m "scaffold shorts-workshop"
git push
```

If the push fails because the upstream does not exist, run:

```bash
git push -u origin main
```

If `git push` prompts for credentials, stop and tell the creator to run `gh auth login` in another terminal, then resume by running `git push` again.

## Section 6: Tell the creator what's next

Print this to the creator verbatim:

```
Your shorts-workshop is set up and pushed to GitHub.

Here's what you do next:

1. Close this Claude Code session.
2. Open a fresh Claude Code session in the same folder.
3. Try: "Start a new video about <whatever you're working on>"

The AI will read your workspace (CLAUDE.md, docs/, playbooks/) and walk you through creating the video folder, drafting a hook, and packaging captions per platform. When you finish a session, just say "push the changes" and your work will sync to GitHub.

If you ever want to move to a new machine, install Claude Code there, then run:

    git clone git@github.com:fboev01/shorts-workshop.git

and your entire workspace is ready to go.

If something feels off, just tell me. Your workspace is yours to edit; the docs and playbooks are meant to grow with how you actually work.
```

Section 6 is the last step. After printing, stop.
