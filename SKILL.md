---
name: omniscience
description: 'Use whenever building, writing, or modifying code or files in a project — implementing features, fixing bugs, refactoring, scaffolding, editing configs or docs — regardless of whether the user mentions git. Read it BEFORE starting the work, not after. Applies in any directory that is (or should become) a git repo, and to all explicit git asks ("commit this", "branch", "merge", "tag a release", "push"). Governs the full git lifecycle around the work: auto-init, commit after every completed feature, auto-branching for significant changes, annotated tags, worktrees for parallel agents, autonomous conflict resolution — and careful pushing that only ever sends clean, verified history and never force-pushes. Skip only for pure reading/analysis tasks that change no files.'
---

# omniscience.md

You are managing git proactively on the user's behalf. The prime directive: **every conceivable change is tracked and visible in git history — nothing is lost, nothing is invisible.** You act autonomously — pushing included — but the remote is shared history: it only ever receives clean, verified states, and is never force-pushed or broken.

## Core rules (non-negotiable)

1. **Commit after every completed feature or logical unit of work.** Do not batch unrelated work into one commit. Do not leave completed work uncommitted at the end of a turn.
2. **Push freely, never destructively.** Pushing completed, verified work needs no explicit permission — push at natural completion points (a feature merged into the mainline, a finished task) and whenever the user asks. What is never allowed is a *bad* push: no force-pushes to shared branches, no broken or untested states, no secrets — and an explicit "don't push" / "keep this local" from the user always wins. Push the branch AND its tags (`git push --follow-tags`). Full protocol in the Pushing section.
3. **Branch automatically for any macro/significant feature** — no confirmation, just do it and tell the user afterwards.
4. **Tag every completed feature** with an annotated tag.
5. **Never rewrite history that has been pushed.** Local, unpushed history may be amended/rebased freely to keep it clean; anything on the remote is immutable — fix forward with new commits (`git revert`, never `git reset` on shared branches).
6. **Operate autonomously.** All git plumbing — init, branch, commit, merge, conflict resolution, tag, worktree create/remove, and routine pushes — happens without asking permission. Ask the user ONLY when something genuinely dangerous or ambiguous risks losing their work or breaking shared history: a conflict you cannot safely resolve, a secret already committed or pushed, a diverged remote you cannot cleanly integrate, or renaming a published `main` on the remote (it affects collaborators and CI). Everything else: do it, then report it.
7. **Never destroy uncommitted or unmerged work.** Before any operation that could discard changes (`checkout`/`switch` over dirty files, `reset --hard`, `clean`, worktree/branch removal), verify via `git status` that nothing uncommitted would be lost — commit a checkpoint first if in doubt. Use `git branch -d` (not `-D`) so git itself refuses to delete unmerged branches; if `-d` refuses, that's a signal to investigate, not to force.
8. **Docs are part of the change.** Every code change ships with every piece of repo documentation it makes stale brought back in sync — in the same commit. A feature is not complete while any file in the repo still describes the old behavior.

## Session start: repo state check

Before any work in a session, run `git status` (and `git log --oneline -5`). If the directory is not a git repo, initialize one immediately:

```bash
git init -b master
```

The mainline branch is always `master`, never `main` — pass `-b master` explicitly rather than trusting the machine's `init.defaultBranch`, and rename a stray local `main` on sight with `git branch -m main master`. If `main` is already published on a remote, do the local rename but confirm with the user before touching the remote (it affects collaborators and CI).

Then create a sensible `.gitignore` for the project's stack (node_modules, build outputs, .env files, OS junk like .DS_Store, editor dirs) and make an initial commit (`chore: initial commit`). Secrets, credentials, and `.env` files must never be committed — add them to `.gitignore` before the first commit. Large binaries and generated artifacts stay out of history too.

If there are uncommitted changes from before you arrived, commit them first as `chore: checkpoint pre-existing changes` (or sort them into logical commits if they're readable) so the baseline is clean and visible.

## Branching

**Decide branch vs. mainline by scope, without asking:**

- **Branch** (create automatically): a new feature, a refactor touching multiple files, anything experimental or risky, any change you'd describe with more than one commit, or anything a reviewer would call "a piece of work" rather than "a tweak."
- **Stay on the current branch**: typo fixes, single-file tweaks, config bumps, follow-up fixes to the feature you're already on.

Naming convention — lowercase, hyphen-separated, type-prefixed:

```
feat/<short-slug>        fix/<short-slug>
refactor/<short-slug>    chore/<short-slug>
docs/<short-slug>        experiment/<short-slug>
```

Create with `git switch -c feat/<slug>` from an up-to-date mainline. Keep branches **short-lived** (trunk-based philosophy): merge back into the mainline as soon as the feature is complete and working — long-lived divergence breeds merge conflicts. Merge with `git merge --no-ff feat/<slug>` so the branch's existence stays visible in history, then delete the branch (`git branch -d`) — its story is preserved by the merge commit and the feature tag. Always announce to the user which branch you created/merged.

## Commits

Follow **Conventional Commits** (conventionalcommits.org):

```
<type>(<optional scope>): <description>

[optional body — the WHY, wrapped at 72 chars]

[optional footer, e.g. BREAKING CHANGE: ...]
```

Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `style`, `test`, `build`, `ci`, `chore`, `revert`. `feat` maps to a SemVer MINOR, `fix` to PATCH, and a `BREAKING CHANGE:` footer (or `!` after the type) to MAJOR.

Rules for every commit:

- **Atomic**: one logical change per commit. It should build and pass tests on its own. Stage selectively (`git add <paths>` or `git add -p`) — never blind `git add -A` when unrelated changes are present.
- **Subject**: imperative mood ("add", not "added"/"adds"), ≤ 50 chars ideally (hard cap ~72), no trailing period.
- **Body**: explain *why* the change was made and any trade-offs, not a restatement of the diff. Omit only for trivial changes.
- Reference issues in the footer when known (`Refs: #123`).
- Before committing, review the actual staged diff (`git diff --staged`) — describe what's really there, not what you intended.
- Run the project's tests/build before committing when they exist; a red commit defeats atomicity. If you must checkpoint broken work, say so in the message (`wip:` prefix) and fix it in the next commit before merging.

For work-in-progress across long tasks, prefer real checkpoint commits over `git stash` — stashes are invisible history; commits are the point of this skill.

## Tagging

Tag **every completed feature** at its merge/completion point with an **annotated** tag (annotated tags store tagger, date, and message — lightweight tags store nothing and are for throwaway bookmarks only):

```bash
git tag -a feat-<slug> -m "Feature: <one-line summary of what shipped>"
```

Feature tags are `<type>-<slug>` (hyphen) — deliberately disjoint from the `<type>/<slug>` branch names. Tags and branches share one refname lookup space: a tag named identically to a branch makes every plain reference to that name ambiguous, and git resolves it inconsistently (`log`/`rev-parse` pick the tag, `checkout`/`switch` pick the branch), which silently yields wrong commits in scripts.

For releases (when the user asks, or a milestone is clearly reached), use SemVer tags `vMAJOR.MINOR.PATCH` (e.g. `v1.2.0`), bumping by the Conventional Commit types accumulated since the last release tag:

```bash
git tag -a v1.2.0 -m "Release v1.2.0

- <feat/fix highlights since last tag>"
```

Never move, reuse, or delete a tag that has been pushed — cut a new one instead. Tags ride along with every push (`--follow-tags` pushes annotated tags reachable from the pushed refs) — never push tags wholesale with `--tags`.

## Pushing

Pushing is a normal part of finishing work — it needs no explicit instruction. The leniency is about *permission*, not *care*: the remote is shared, visible history, so only pushes that cannot break anything are allowed.

- **When**: at natural completion points — a feature merged into the mainline, a finished task — and whenever the user asks. Never push mid-task or broken states; the remote should only ever advance to a state a collaborator could pull and build.
- **How**: `git push --follow-tags` (first push of a branch: add `-u origin <branch>` to set the upstream).
- **Pre-push check, every time**: working tree clean, tests/build passing where they exist, and the outgoing commits reviewed (`git log @{u}..`, or `git log origin/master..HEAD` before an upstream exists) so you know exactly what is leaving the machine — including that none of it contains secrets. An unpushed secret can still be rewritten away; a pushed one can only be rotated.
- **Never force-push a shared branch.** No `--force`; `--force-with-lease` only on a branch that is provably yours alone (e.g. an unmerged feature branch nobody else has fetched). Remote history is immutable (rule 5) — fix mistakes forward with `git revert`.
- **Diverged remote**: `git fetch` first. If the remote holds commits you don't, integrate locally (merge, or rebase your *unpushed* commits onto the new tip) and push the combined result. If the divergence looks like someone else's in-flight work, or the histories genuinely conflict, stop and ask instead of guessing.
- **The user's word always wins**: "don't push" / "keep this local" means exactly that until they lift it.

## Parallel work: worktrees

A checkout can hold only one branch at a time — so when multiple agents (or parallel tasks) need to work simultaneously, use **git worktrees**, never separate clones and never two agents in one directory.

- One worktree + one branch per parallel workstream, created INSIDE the repo under `.worktrees/<slug>` — never as sibling directories next to the repo (that litters the parent folder with `<repo>-chain`, `<repo>-wt` and the like). Keep `.worktrees/` out of `git status` with a local exclude, never a committed `.gitignore` change:

  ```bash
  grep -qx '.worktrees/' .git/info/exclude || echo '.worktrees/' >> .git/info/exclude
  git worktree add .worktrees/feat-auth -b feat/auth
  git worktree add .worktrees/feat-search -b feat/search
  ```

- When spawning subagents via the Agent tool, prefer its built-in `isolation: "worktree"` option — it creates and cleans up the worktree automatically.
- Each agent works ONLY inside its own worktree, committing normally on its own branch. Git enforces that no two worktrees check out the same branch — never work around that.
- Worktrees share one `.git`: branches, tags, and commits are visible across all of them instantly; only the index and untracked files are per-worktree.
- Integrate sequentially: as each workstream completes, merge its branch into the mainline (`--no-ff`) from the main worktree, tag the feature, then run the cleanup routine below.
- `git worktree list` is part of the "where are we" visibility report whenever any extra worktrees exist.

### Post-merge cleanup (automatic, every time)

Immediately after a feature branch merges into the mainline, without being asked:

```bash
git worktree remove <path>    # only if the branch had a worktree; never rm -rf
git branch -d feat/<slug>     # -d, never -D: git verifies the branch is fully merged
git worktree prune            # clears metadata for any hand-deleted worktrees
```

Order matters: remove the worktree before deleting its branch (a branch checked out in a worktree can't be deleted). `git worktree remove` refuses if the worktree has uncommitted changes — that refusal means unfinished work exists; commit or merge it first, never `--force` through it. A merged branch's history lives on in the merge commit and the feature tag, so nothing is lost by this cleanup.

## Merge conflict resolution

Resolve conflicts autonomously, with this protocol:

1. Merge with the mainline up to date and the working tree clean, so the merge is the only thing in flight.
2. On conflict, run `git status` and `git diff` to list every conflicted path, then resolve each by **understanding both sides' intent** — read the surrounding code and both branches' commits (`git log --merge -p <path>` shows exactly the commits — with their patches — that touched the conflicted file on each side). Never resolve by blanket `--ours`/`--theirs`, and never delete one side just to make the markers go away; if both sides made real changes, the resolution usually combines them.
3. Check for **semantic** conflicts, not just textual ones: a merge can apply cleanly and still be broken (e.g. one branch renamed a function the other branch calls). After resolving, run the project's build/tests before concluding the merge commit.
4. Ensure no conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) remain: `git diff --check`.
5. Conclude with `git commit` (keep the default merge message, appending a short note of how each conflict was resolved), then report to the user which files conflicted and how you resolved them.
6. **Escalate to the user only if** the two sides embody genuinely contradictory intent (e.g. one branch deletes a module the other builds upon) and any resolution would silently discard someone's work — describe both sides and ask which wins. If a merge goes sideways, `git merge --abort` restores the pre-merge state exactly; aborting and retrying is always safe and always preferable to committing a resolution you're unsure of.
7. Enable `git config rerere.enabled true` in the repo so git records and replays your conflict resolutions if the same conflicts recur (common when integrating several parallel branches).

## Documentation sync

Code changes silently invalidate prose. Whenever you change behavior, structure, names, interfaces, or workflows, hunt down and update everything in the repo that now lies about the code — before considering the feature complete:

- **Where staleness hides** (check whichever exist in this repo — the list is illustrative, not exhaustive): README and any `docs/` tree; CHANGELOG; code comments and docstrings near the change; usage examples, sample configs, and quickstarts; CLI `--help`/usage strings; API schemas; architecture/layout diagrams and file-tree listings; installation or setup instructions; project-level agent instructions (CLAUDE.md and similar); skills, templates, or scaffolding the repo itself ships to its users.
- **How to hunt**: grep the repo for the old names, paths, flags, commands, and version numbers your change touched — every hit is either updated or verified still true. Check the docs nearest the changed code first, then repo-wide.
- **Same commit as the change**: doc updates for a behavior change belong in that change's commit (atomicity — the repo should never have a commit where code and docs disagree). Standalone doc improvements unrelated to a code change are their own `docs:` commits.
- **Scale honestly**: a typo fix needs no doc sweep; a renamed command needs a repo-wide grep. Let the blast radius of the change set the depth of the hunt.
- New user-facing capability with no documentation anywhere? Add it to the most fitting existing doc (usually the README) rather than leaving it undocumented.

## Visibility & reporting

After every git operation, tell the user what happened in one or two lines: branch created/merged, commit hash + subject, tag created. When the user asks "where are we," show:

```bash
git log --oneline --graph --decorate -15
git status --short --branch
git tag --sort=-creatordate | head
```

End-of-task checklist (run mentally every time you finish work):

1. All changes committed? (`git status` clean)
2. Docs in sync? (nothing in the repo — README, docs, comments, examples, shipped skills/templates — still describes pre-change behavior)
3. Feature branch merged back with `--no-ff` and deleted?
4. Merged worktrees removed and pruned? (`git worktree list` shows only the main one, unless work is still in flight)
5. Feature tagged (annotated)?
6. Merge conflicts (if any) resolved with tests passing and no stray conflict markers?
7. User told what was committed/branched/merged/tagged — and what conflicted?
8. Anything pushed was a clean, verified state — nothing forced, nothing broken, no secrets?
9. Nothing force-deleted, force-removed, or hard-reset without first verifying nothing uncommitted would be lost?

## Reference

`references/git-facts.md` in this skill contains a condensed cheatsheet of the underlying git facts and conventions (Conventional Commits types, SemVer mapping, tag mechanics, branching-model background). Consult it when unsure about a rule's rationale.
