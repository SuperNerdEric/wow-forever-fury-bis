---
description: Do a task in its own worktree off the latest main, push it to a branch, merge it into main (conflicts resolved automatically), and sync the local checkout; GitHub Pages redeploys from main
argument-hint: <what you want done>
---

# /work

The task: **$ARGUMENTS**

If the task above is empty, ask what to work on and stop. Otherwise go through every step below without stopping for approval. **Never ask the user how to resolve a merge conflict**: resolve it, merge, and report what you did.

## Ground rules

- **Don't touch the main checkout** during steps 1–5. It may have uncommitted work and another session may be using it. Don't edit, stash, reset, check out, pull or commit anything there. Use only `git -C <worktree>` or `cd <worktree>`. The one exception is step 6, which fast-forwards it to the new `origin/main`, exactly as written there.
- **Never move the local `main` branch ref except by the fast-forward in step 6.** You merge into `origin/main` only.
- Other `/work` sessions may be running at the same time, so every name you create (branch, folder) must be unique.
- Never force-push to `main`, and never use `--no-verify`.
- `main` is the live site: GitHub Pages serves it. Don't push anything to `main` that you haven't checked as step 2 says.

## 1. Get the latest main and create a worktree

`REPO` is the main checkout, wherever it is cloned (the first entry of `git worktree list`), so this works from the main checkout or from another worktree.

```bash
REPO=$(git worktree list --porcelain | head -1 | sed 's/^worktree //')
git -C "$REPO" fetch origin --prune
SLUG=<short-kebab-summary-of-task>-$(date +%Y%m%d-%H%M%S)
BRANCH=work/$SLUG
WT=${REPO}-worktrees/$SLUG
git -C "$REPO" worktree add -b "$BRANCH" "$WT" origin/main
cd "$WT"
```

From now on, every file read, edit and git command runs inside `$WT`. Use absolute paths under `$WT` with the Read, Edit and Write tools, not paths under the main checkout.

## 2. Do the work

Do the task as you normally would, following the repo's conventions and your memory/feedback rules. **Keep it quick and fit the checks to what changed**: a small change should be done in a few minutes.

- **Page changes** (layout, styles, labels, table logic in `index.html`): there is no build. Check that the script still parses and the page still renders, for example by loading `index.html` in a browser or a headless DOM and confirming the slot tables appear with no console errors. Try each toggle the change touches.
- **Data changes** (the `const DATA=...;` blob): the numbers come from wowsims/forever runs. Replace the blob with freshly generated output; never edit individual numbers by hand. After replacing it, check that it is valid JSON and that every slot still has rows.
- **Docs, notes, `.claude/`**: no check needed.

Commit in logical commits with clear messages (and the attribution trailer the session tells you to use). If you can't verify something, say so in the final report. Don't hide it.

## 3. Push the branch

```bash
git -C "$WT" push -u origin "$BRANCH"
```

## 4. Merge into main

Do the merge in the worktree on a detached HEAD at the newest `origin/main`, so the merge commit on main records the work branch coming in:

```bash
git -C "$WT" fetch origin
git -C "$WT" checkout --detach origin/main
git -C "$WT" merge --no-ff "$BRANCH" -m "Merge $BRANCH: <one-line summary>"
```

Keep `Co-Authored-By` out of the merge message.

### If there are conflicts, resolve them all yourself

In this merge, `ours`/HEAD is `main` and `theirs` is the work branch, which is the newer change being merged in.

For each conflicted file (`git diff --name-only --diff-filter=U`):

1. Read both sides and find out **why** each one changed. Use `git log -p origin/main --not "$BRANCH" -- <file>` for main's side and `git log -p "$BRANCH" --not origin/main -- <file>` for yours.
2. **Keep the goal of both sides.** Combine them so both behaviors survive: keep both additions, apply both fixes, rename consistently, and so on. This is the default.
3. **Only when the two truly can't coexist**, prefer the work branch (`theirs`), the more recent change being merged in. Write down what main's side lost.
4. **The `DATA` blob** is generated: don't merge it piece by piece. Take whichever side has the newer sim run whole (`theirs` if this task regenerated it, otherwise main's), and keep both sides' changes to the code around it.
5. Make sure no conflict markers remain (`git grep -nE '^(<<<<<<<|=======|>>>>>>>)'` on the touched files), then `git add` the files.

After resolving, run the step 2 checks that fit the merged files on the merged result. If they fail because of the merge, fix the problem on this merge (amend the merge commit, or add a follow-up commit on the detached HEAD). Then finish with `git commit --no-edit` (or `git merge --continue`).

Note each conflict for the report: the file, what each side wanted, how you resolved it, and whether it's **risky**. A conflict is risky when one side's behavior was dropped or changed, when logic was combined in a non-obvious way, or when you couldn't check the result.

### Push to main

```bash
git -C "$WT" push origin HEAD:main
```

If the push is rejected because `main` moved in the meantime, redo the merge: run `git fetch origin`, then `git checkout --detach origin/main`, then `git merge --no-ff "$BRANCH"` again with the same conflict rules and the same message. Don't rebase. Retry until the push lands. Never force.

Then update the remote work branch so it contains the merge: `git -C "$WT" push origin HEAD:"$BRANCH"`. This only fast-forwards, so it's safe.

## 5. Clean up

```bash
git -C "$REPO" worktree remove "$WT"
```

Keep the branch on origin. If removal fails because of leftover untracked files, use `--force`, but only after confirming everything you meant to keep is committed and pushed.

## 6. Sync the main checkout

Bring the main checkout's `main` up to the new `origin/main` and keep any uncommitted local work. Git here may be old (2.20): no `git switch`, `branch --show-current` or `merge --autostash`, so use `symbolic-ref` and a manual stash.

```bash
git -C "$REPO" fetch origin
[ "$(git -C "$REPO" symbolic-ref --short -q HEAD)" = main ] || echo "STOP: main checkout is not on main"
STASHED=0
if [ -n "$(git -C "$REPO" status --porcelain --untracked-files=no)" ]; then
  git -C "$REPO" stash push -m "work-sync $SLUG" && STASHED=1
fi
git -C "$REPO" merge --ff-only origin/main
[ $STASHED = 1 ] && git -C "$REPO" stash pop
```

- **Not on `main`**: skip the merge, and tell the user.
- **`--ff-only` fails** (local `main` has commits that aren't on origin): don't merge, rebase or reset. Pop the stash if you made one and tell the user their local `main` has diverged.
- **`stash pop` conflicts**: the stash is kept (git drops it only on a clean pop). Leave the conflict markers for the user, and report the files and the stash name. Never `stash drop`, `reset` or `checkout --` to get rid of them.

## 7. Report

Tell the user, briefly:

- what was done, plus the branch name and the merge commit SHA now on `origin/main`
- **site**: that GitHub Pages redeploys from `main` within a minute or two, at https://supernerderic.github.io/wow-forever-fury-bis/
- what was verified and what wasn't
- **merge conflicts**: "none", or one line per file with how it was resolved. Put any **risky** resolution first and explain clearly what could break and what to check.
- **local sync**: whether the main checkout was fast-forwarded, whether their uncommitted work was stashed and restored cleanly, and any problem from step 6 (diverged `main`, pop conflicts with the stash name).
