# Instructions for Claude

## Always use /work for changes

Whenever you are asked to do something that changes the project (fix a bug, add a feature,
edit the page, its data or docs, refactor, anything that would modify files), ALWAYS do it through the
`/work` skill (invoke the Skill tool with `skill: "work"`). That runs it in its own worktree off
the latest main, pushes a branch, merges into main and syncs the local checkout.

Do NOT edit files directly in this checkout.

The only exceptions:
- The user explicitly says not to use /work (e.g. "don't use /work", "just do it here", "edit it locally").
- Pure questions, reading or investigating code, or answering without changing any files.

## What this repo is

`index.html` is the whole site: a single-file React page (React from cdnjs, no build step) served by GitHub
Pages from `main` at https://supernerderic.github.io/wow-forever-fury-bis/. A push to `main` is a deploy.

The sim results are embedded in it as one JSON blob on the `const DATA=...;` line. The numbers come from
wowsims/forever runs and are not recomputed in the browser, so change a number only by re-running the sims,
never by hand.
