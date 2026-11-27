# Syncing this fork with upstream Pake

This repository is a fork of [tw93/Pake](https://github.com/tw93/Pake). Extra flags (such as `--hide-traffic-lights`) live on `main` as small, isolated commits so `git merge upstream/main` stays clean.

## Remotes

```bash
git remote add upstream https://github.com/tw93/Pake.git   # once
git remote -v
# origin    https://github.com/qydxyx/Pake.git
# upstream  https://github.com/tw93/Pake.git
```

## Pull official commits

```bash
git fetch upstream
git checkout main
git merge upstream/main
# if a conflict appears, prefer upstream for files you did not touch;
# keep this fork's hide_traffic_lights / hideTrafficLights hunks.
git push origin main
```

Rebase instead of merge if you want a linear history:

```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease origin main
```

Do not rewrite commits that already landed on `origin/main` unless you are the only consumer of the fork.

## After a sync

```bash
pnpm install
pnpm exec vitest run tests/unit/merge-window-options.test.ts
```
