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
