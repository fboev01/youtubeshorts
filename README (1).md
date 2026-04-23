# shorts-workshop-kit

Source for the `shorts-workshop` starter kit Zoran sends to `fboev01`.

The artifact is `STARTER-KIT.md`. The friend pastes its contents into a Claude Code session inside a freshly cloned `github.com/fboev01/shorts-workshop` repo, and Claude Code scaffolds the full workspace.

## How to give it to him

1. On GitHub, have him create an empty repo named exactly `shorts-workshop` under his account. He should tick "Add a README" and pick MIT or leave license blank; either is fine.
2. Tell him to pick a parent folder whose name is `fboev01` (e.g., `C:\Users\<him>\fboev01\` or `~/projects/fboev01/`). That folder should exist before he clones.
3. In that parent folder, he runs: `git clone git@github.com:fboev01/shorts-workshop.git`. If SSH isn't set up, `git clone https://github.com/fboev01/shorts-workshop.git` works too.
4. He `cd`s into `shorts-workshop/`, runs `claude`, and pastes the full contents of `STARTER-KIT.md` as his first message.
5. Claude Code runs the pre-flight checks, asks the onboarding questions, scaffolds every file, commits, and pushes.

The whole setup should take him under 10 minutes.

## How to update the kit

The kit is a single markdown file. When the courses publish new lessons or Zoran wants to add a playbook (e.g. analytics feedback loop later), edit `STARTER-KIT.md` directly and re-send. Nothing is cached anywhere.

If the friend's workspace gets out of sync with a newer version of the kit, the safest move is not to re-run the kit. Instead, diff the kit against his workspace and edit only the affected files.

## What the kit deliberately leaves out

- No `.wiki/` three-layer source/digested/wiki split. That's Zoran's addition on top of Van Clief, not course material.
- No PAS framework, no skills beyond the workspace's own playbooks. Self-contained.
- No install walkthroughs. The friend already has Claude Code, Git, Node, and VS Code installed.
- No analytics/feedback loop. That's a Phase-C upgrade for later, after he's posting consistently.

## Source material

The kit's structure follows Van Clief's Implementation Playbooks:

- `/home/zoran/projects/no-code/productivity/Van Clief/.wiki/raw/playbooks/lesson-1-5-claude-design-folder-structure.md`
- `/home/zoran/projects/no-code/productivity/Van Clief/.wiki/raw/playbooks/lesson-3-2-github-and-folder-structure.md`
