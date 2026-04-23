# Playbook: package for upload

Final checklist before the creator uploads.

For each target platform in the video's `brief.md`:

1. Verify the caption file exists at `videos/<slug>/captions/<platform>.md`.
2. Verify the caption fits the platform's character limit (see `docs/platforms.md`).
3. Verify the hook in `script.md` lands within the first 3 seconds when read aloud.
4. Verify the rendered export exists on the creator's asset drive. Ask the creator if unsure; do not assume.
5. Print a summary: for each platform, the caption and hashtags, ready to copy/paste into the upload page.

After upload, run `playbooks/log-post.md`.
