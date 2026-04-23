# shorts-workshop

Filip's short-video production workspace.

Open a Claude Code session in this folder, then ask for what you need:

- "Start a new video about X"
- "Write the hook for the most recent video"
- "Generate captions for today's video"
- "Log that I posted today's video"
- "Push the changes"

## How this works

Every video is a folder under `videos/`. Every reusable procedure is a markdown file under `playbooks/`. Your voice, audience, platforms, and configuration live under `docs/`. The AI reads those files and does the work.

## Your raw clips live outside this repo

CapCut projects, raw clips, and exported videos live on your Windows drive at `E:\youtubeshorts`. This repo only holds text: briefs, scripts, captions, notes, logs. That keeps Git fast and lets you clone the workspace anywhere without dragging gigabytes with it.

## Git in one minute

This repo lives on GitHub, which makes your workspace portable across machines.

- Start on a new machine: `git clone git@github.com:fboev01/shorts-workshop.git`
- Sync to the latest version: `git pull`
- Save your work back: ask Claude Code to "push the changes"

If you're unsure, ask Claude Code. You do not need to learn more Git than this.
