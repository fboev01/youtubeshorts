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
