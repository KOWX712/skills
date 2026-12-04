---
name: git-rebase
description: Use when rebasing a branch onto another branch or upstream ref, syncing local commits with the latest upstream, cherry-picking specific commit hashes, or resolving conflicts during a rebase. Also use when the user asks to rebase or cherry-pick without GPG signing (no gpg sign, unsigned commits, --no-gpg-sign). Make sure to use this whenever you need to replay a patch stack on top of newer upstream code and verify the project still builds after conflicts, even if the user just says "update my branch", "sync with upstream", or "apply these commits".
---

# Git Rebase Skill

Replay local commits onto a target ref (e.g. `origin/main`, `upstream/main`) using plain `git`, resolve conflicts safely, and verify the project still builds before continuing. Works on any project, any OS.

## Core philosophy

- **Upstream is the base; adapt your patch to it.** A conflict means upstream changed the same code your commit touches. Read what upstream changed, understand why, then re-express your change on top of the new code. Never force your old version over upstream's.
- **Understand, don't just merge.** Textual conflict markers are the symptom; the semantic overlap is the cause. Resolve by intent.
- **Never continue on broken code.** After each conflict resolution, verify the project builds/tests before `git rebase --continue`.
- **Don't create churn.** Don't run formatters/linters across the repo as a default rebase step; they enlarge the diff. Run them only if the user asks or you need them to diagnose a failure.
- **Be non-destructive.** Create a temporary backup branch before rebasing (and clean it up only after verification passes), never push unless asked, never force-push without explicit consent.

## Choosing base and target

- **Base branch**: the branch whose commits get replayed. If the user names one, check `git branch --show-current` and `git switch <base>` if needed. If none is named, use the current branch. Refuse to rebase on a detached HEAD (create or switch to a branch first).
- **Target**: the ref to replay onto. If the user doesn't say, detect it: the branch's upstream (`git rev-parse --abbrev-ref @{upstream}`), otherwise the repo's default branch (`git symbolic-ref refs/remotes/origin/HEAD`). If still ambiguous, ask.

## Preflight

```bash
git branch --show-current
git status --porcelain            # must be empty
git rev-parse --abbrev-ref @{upstream}
git log --oneline -20
```

- Dirty tree: commit, or `git stash push -u`, before starting (and `git stash pop` after).
- Already mid-rebase (`.git/rebase-merge` or `.git/rebase-apply` exists)? Use `--continue`/`--abort`, don't start a new one.
- If the base is a shared branch like `main`/`master`, don't invent a history rewrite of already-published commits; only replay local, unpushed commits onto upstream.

## Workflow

1. **Back up and fetch**

```bash
git branch backup/<base>-$(date +%Y%m%d-%H%M%S)   # temporary safety net
git fetch <remote>                                 # if target is a remote ref
```

2. **Rebase**

```bash
git rebase <target>
# unsigned commits, only if the user asked (see "GPG signing"):
git rebase --no-gpg-sign <target>
```

If the base has merge commits you want to keep, add `--rebase-merges`. If the user wants to restrict to commits after a point: `git rebase --onto <target> <old-base> <branch>`.

3. **If it stops on a conflict**, follow "Resolving conflicts" below, then:

```bash
git rebase --continue
```

4. **Repeat** until the rebase completes, then run the completion checks and clean up the temporary backup branch.

## Resolving conflicts

### 1. Record the conflict cause

For every conflict, capture a short record before continuing so the final report explains *why*, not just *where*.

```bash
git status                                         # which files conflict
base=<base-branch>; target=<target-ref>
merge_base=$(git merge-base "$base" "$target")

# upstream commits since the old merge base that touched the path
git log --format='%h %s' "${merge_base}..${target}" -- <conflicted-path>

# the local commit currently being replayed
git show --format=fuller REBASE_HEAD -- <conflicted-path>
```

Record:

- conflicted path and the local commit being replayed;
- upstream commit (short SHA + subject) that changed the same code;
- why the changes overlap semantically;
- the resolution: which upstream behavior was kept, which local behavior was reapplied.

If no upstream commit directly touches the path (e.g. a rename or move), inspect the relevant range and state that the cause is *inferred*. Never invent a commit ID.

### 2. Resolve

- Open the conflicted files, understand both sides, and edit to a coherent result with no leftover `<<<<<<<` / `=======` / `>>>>>>>` markers.
- Heuristics:
  - **Upstream refactored structure, you changed values**: adopt the new structure and reapply your values through it, instead of reintroducing the old hardcoded form.
  - **Both sides edited config/constants**: keep a single source of truth; make sure every consumer (build files, runtime defaults, docs) stays consistent.
  - **Upstream renamed/moved code you modified**: apply your change at the new location (`git log --follow`, `git diff -M`).
  - **Upstream deleted code you modified**: decide whether your change is still needed; if so, port it to the replacement, otherwise drop it and note that in the report.
  - **Lockfiles / generated files**: don't hand-merge. Take upstream's version, then regenerate with the project's tool (`npm install`, `cargo update -p ...`, `poetry lock`, etc.).
  - **Binary files**: choose one side explicitly (`git checkout --ours/--theirs`; note that during a rebase "ours" = upstream/target and "theirs" = your commit being replayed).
- Stage the result:

```bash
git add <resolved-files>      # prefer explicit paths over `git add .`
```

### 3. Verify before continuing

Run whatever the project uses to prove it still compiles. Detect it from the repo; examples:

| Ecosystem | Quick check |
|---|---|
| Node/TS | `npm run build` or `npx tsc --noEmit` |
| Python | `python -m compileall .` or `pytest -x -q` |
| Rust | `cargo check` |
| Go | `go build ./...` |
| JVM (Gradle/Maven) | `./gradlew compileJava` / `mvn -q compile` |
| C/C++ | `make` / `cmake --build build` |
| .NET | `dotnet build` |

Prefer the fastest check that catches type errors and missing imports; run tests too if they're quick or if the conflict was in logic. If the project documents its own verify command (README, CONTRIBUTING, Makefile, CI config), use that.

**If it fails, fix and re-verify. Only continue the rebase once the check passes.**

```bash
git rebase --continue
```

## GPG signing (`--no-gpg-sign`)

If the repo has `commit.gpgsign=true`, each replayed commit is re-signed, and git may block on a pinentry passphrase prompt.

### If the user asks for unsigned commits

When they mention "no gpg sign", "without signing", "don't sign the commits", or the flag itself, pass `--no-gpg-sign`. This is the only case where you drop signatures on your own:

```bash
git rebase --no-gpg-sign <target>
git cherry-pick --no-gpg-sign <commit>
```

`git rebase --continue` does not accept `--no-gpg-sign`; to keep commits unsigned across a continue, run it as:

```bash
git -c commit.gpgsign=false rebase --continue
```

### If signing fails unexpectedly

If the user did **not** ask for unsigned commits and git reports `gpg failed to sign the data` (or the passphrase prompt times out):

- Do not retry in a loop and never commit unsigned on your own.
- Use the ask tool to let the user choose:
  1. **Retry and enter password**: re-run the same command and tell them to type their passphrase at the pinentry prompt.
  2. **Continue without GPG signing**: re-run with `--no-gpg-sign` (or `-c commit.gpgsign=false`).
- If the signing agent seems dead: `gpgconf --kill gpg-agent`, and check `export GPG_TTY=$(tty)` in terminal sessions.

## Manual cherry-pick (specific commits)

Use `git cherry-pick` directly when the user names specific commit hashes (e.g. "cherry-pick `abc1234` into main", "apply these commits").

### Setup

1. Preflight as above: clean tree, know the current branch.
2. Switch to the branch the picks belong on (the user's named branch, otherwise the current one).
3. Make sure each hash is reachable; `git fetch <remote>` first if it may be un-fetched. Confirm with `git cat-file -t <hash>`.

### Run

Apply **oldest first**:

```bash
git cherry-pick <hash>                    # one commit
git cherry-pick <hash1> <hash2> <hash3>   # several, in the given order
git cherry-pick <start>^..<end>           # contiguous range
git cherry-pick -x <hash>                 # append "(cherry picked from ...)" to the message
git cherry-pick --no-gpg-sign <hash>      # only if the user asked for unsigned
git cherry-pick --continue                # after resolving a conflict
git cherry-pick --abort                   # bail out cleanly
```

Merge commits need `-m <parent-number>`.

### Same rules apply

- A conflict means the checked-out branch already changed the same code: **keep the existing branch code as the base and adapt the picked patch to it.**
- Record the conflict cause exactly as in "Record the conflict cause" (use `CHERRY_PICK_HEAD` in place of `REBASE_HEAD`).
- Resolve, `git add`, **verify the build**, then `git cherry-pick --continue`.
- Verify again after each finished pick before starting the next.
- If git reports the pick is empty (`The previous cherry-pick is now empty`), the changes are already in the branch. Confirm with `git show <hash>` against `git log`, then `git cherry-pick --skip`, and note the hash as "already applied" in the report. Don't retry it in a loop.

## Completion checks and report

After the rebase or picks finish, verify the result:

```bash
git status --porcelain                          # should be empty
git merge-base --is-ancestor <target> <base> && echo "up to date with target"
git diff --check                                # no whitespace errors / leftover markers
git range-diff <target>...backup/<name> <base>  # optional: compare old vs new patch stack
git log --oneline <target>..<base>              # the replayed commits
```

Run the project's build/test check one last time on the final tip.

### Clean up temporary branches

Once all completion checks (including `git range-diff`, if used) and the final build/test check pass, delete the temporary backup branch (and any other temporary branches created for the rebase) unless the user asked to keep it:

```bash
git branch -D backup/<name>
```

Do **not** delete the backup branch if any check fails, if the rebase is unresolved, or if the user asked to keep it. Even after deletion, the pre-rebase tip remains recoverable via `git reflog`.

Report every recorded conflict in this concise format:

```text
Conflict: <path> while replaying <local commit subject>
Upstream cause: <upstream short SHA> <subject>; <what changed>
Why it conflicted: <semantic overlap>
Resolution: <upstream behavior retained and local behavior reapplied>
```

State explicitly when no conflicts occurred. Also report the final base-branch tip, whether the worktree is clean, and confirm the temporary backup branch was cleaned up (or name it if kept). **Do not push unless the user explicitly asks.** If they do ask to push a rebased branch that was already published, use `git push --force-with-lease`, never plain `--force`.

## Troubleshooting

- **Wrong turn mid-rebase**: `git rebase --abort` returns to the pre-rebase state (then delete `backup/<name>` with `git branch -D backup/<name>` once back on the original tip).
- **Finished rebase but it's wrong**: `git reset --hard backup/<name>` if the backup branch is still present, or find the pre-rebase tip in `git reflog` and `git reset --hard <old-sha>`.
- **`--continue` says unresolved conflicts**: `git status` / `git diff --name-only --diff-filter=U`; stage every resolved file.
- **`--continue` says nothing to commit**: your change is already upstream; `git rebase --skip`.
- **Same conflict repeating on every commit**: consider `git config rerere.enabled true` so git reuses recorded resolutions, or squash the local stack first (`git rebase -i`) to resolve once.
- **Stale rebase state** (`.git/rebase-merge`, `.git/rebase-apply`) with no active rebase: confirm with `git status`, run `git rebase --abort`, and only as a last resort remove the directory by hand.
- **Detached HEAD**: `git switch -c <name>` before rebasing, or `git switch <branch>`.
