# Agent Instructions

## Playback fork rules

This repo is the flat-file recording playback app. The UpLearn fork branch is `uplearn-media-file`,
based on upstream tag `v5.5.0`, rebased from upstream and tracking `fork/uplearn-media-file`
(`DragonL57/bbb-playback`).

- Read the playback rows in `bigbluebutton/docs/uplearn/upstream-patches.md` and the recording contract
  in `bigbluebutton/docs/uplearn/media-file-api.md` before changing the fork.
- Keep fork design notes in the bigbluebutton fork docs, not in this repo.
- Do not invent an upstream-file edit without a row in `upstream-patches.md`.
- Run `CI=true npx react-scripts test --watchAll=false` in `node:24-bookworm` before handing off.

## Home repo

The home repo is [DragonL57/uplearn-home](https://github.com/DragonL57/uplearn-home): the `uplearn-home` checkout that sits beside this repo's clones and worktrees in the same checkout root. `<root>` is that checkout root, any folder holding the UpLearn repos; the home scripts resolve it from their own location, or `CODING_DIR` when set.

When a change alters behaviour, a port, a path, a storage or retention rule, a command, or adds a doc, update the matching statement in `docs/system.md`, `docs/repos.md`, `docs/context.md`, `docs/release.md`, `docs/local-stacks.md`, `docs/decisions.md`, `docs/glossary.md`, `AGENTS.md`, or `README.md` in the home repo as part of the same task. One home task branch pairs with the task branch in each child repo the task's scope touches, sharing the numeric task code (`TASK-<n>` in the home repo, `UPL-<n>` in child repo commits). Run `bash <root>/uplearn-home/scripts/check.sh` after updating the home statement. A stale doc is a defect.
