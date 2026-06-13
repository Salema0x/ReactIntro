# Module 3 — Git & Version Control

> Git is non-negotiable. Every pipeline, every IaC repo, every deploy starts with Git. Interviewers assume fluency. This module makes you fluent and gives you the mental model, not just memorized commands.

Topics: Git fundamentals · Branching · Merging · Rebasing · Pull Requests · Git Workflows · GitHub · GitLab.

---

## 3.1 Git Fundamentals

**What it is.** A **distributed version control system**: every clone is a full copy of the history. Tracks changes (commits) to files, enables collaboration, branching, and rollback.

**The mental model — three areas + remote:**
```
Working Directory → (git add) → Staging Area (Index) → (git commit) → Local Repo → (git push) → Remote
                                                                       (git pull) ←
```
- **Working directory** — your actual files.
- **Staging area (index)** — changes marked for the next commit.
- **Local repository** — committed history (`.git/`).
- **Remote** — shared server (GitHub/GitLab).

A **commit** = a snapshot (not a diff) of the whole tree, identified by a SHA hash, with a parent pointer. A **branch** is just a movable pointer to a commit. `HEAD` points to your current branch/commit.

**Daily commands:**
```bash
git init                      # new repo
git clone <url>               # copy a remote repo
git status                    # what's changed/staged
git add file / git add .      # stage
git add -p                    # stage hunks interactively (great habit)
git commit -m "message"       # commit staged changes
git commit -am "msg"          # stage tracked + commit
git log --oneline --graph --all   # history visualization
git diff                      # unstaged changes
git diff --staged             # staged changes
git show <sha>                # a specific commit
git pull                      # fetch + merge from remote
git push                      # send commits to remote
git remote -v                 # list remotes
git fetch                     # download remote changes (no merge)
```
**Undoing things (interview favorites):**
```bash
git restore file              # discard working changes (new syntax)
git restore --staged file     # unstage
git checkout -- file          # (old) discard changes
git reset --soft HEAD~1       # undo last commit, keep changes staged
git reset --mixed HEAD~1      # undo commit, keep changes unstaged (default)
git reset --hard HEAD~1       # undo commit AND changes (DANGEROUS)
git revert <sha>              # new commit that undoes <sha> (safe for shared history)
git commit --amend            # edit the last commit
git stash / git stash pop     # shelve changes temporarily
git reflog                    # recover "lost" commits (lifesaver)
```

> 💡 **`reset` vs `revert`**: `reset` rewrites history (use only on local/unpushed commits); `revert` creates a *new* commit undoing the change (safe on shared/main branches). Top interview question.

**`.gitignore`** — patterns for files Git should ignore (`node_modules/`, `.env`, `*.tfstate`, `*.pem`). **Never commit secrets.**

**🎯 Interview questions.** "Working dir vs staging vs commit?" · "git fetch vs pull?" (fetch downloads only; pull = fetch + merge) · "reset vs revert?" · "How do you undo the last commit?" · "What is HEAD?" · "How do you recover a deleted commit?" (`git reflog`) · "What does a commit SHA represent?".

**🛠️ Exercises.** Init a repo, make 3 commits, view the graph. Practice `reset --soft/mixed/hard` and observe differences. Accidentally "lose" a commit and recover it with `reflog`.

---

## 3.2 Branching

**What it is.** Branches let you work on features/fixes in isolation without touching `main`. Cheap and instant in Git (just a pointer).

```bash
git branch                       # list
git branch feature/login         # create
git switch feature/login         # switch (new syntax)
git checkout -b feature/login    # create + switch (classic)
git switch -c feature/login      # create + switch (new)
git branch -d feature/login      # delete (merged)
git branch -D feature/login      # force delete
git push -u origin feature/login # push + set upstream
```
**Naming conventions:** `feature/...`, `bugfix/...`, `hotfix/...`, `release/...`, often with ticket IDs (`feature/JIRA-123-add-login`).

**🎯 Interview questions.** "Why use branches?" · "How is a Git branch implemented?" (a pointer to a commit) · "What's a detached HEAD?" (HEAD points to a commit, not a branch).

**🛠️ Exercise.** Create a feature branch, commit, switch back to main, see the changes aren't there, then bring them in.

---

## 3.3 Merging

**What it is.** Combining branches. Two kinds:
- **Fast-forward** — if main hasn't diverged, the pointer just moves forward. Linear history.
- **3-way merge** — branches diverged; Git creates a **merge commit** with two parents.

```bash
git switch main
git merge feature/login          # merge feature into main
git merge --no-ff feature/login  # always create a merge commit (preserves branch context)
git merge --abort                # bail out of a conflicted merge
```
**Merge conflicts** happen when the same lines changed in both branches. Git marks them:
```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature/login
```
Resolve by editing to the desired result, removing the markers, then `git add` + `git commit`.

**🎯 Interview questions.** "What's a fast-forward merge?" · "How do you resolve a merge conflict?" · "`--no-ff` — why?" (keeps a record of the feature branch) · "Merge vs rebase?".

**🛠️ Exercise.** Deliberately create a conflict (edit the same line on two branches) and resolve it.

---

## 3.4 Rebasing

**What it is.** Re-applies your commits on top of another branch's tip, producing a **linear history** (no merge commits). Rewrites commit history.

```bash
git switch feature
git rebase main                  # replay feature commits onto latest main
git rebase -i HEAD~3             # interactive: squash/reword/reorder/drop commits
git rebase --continue / --abort  # during conflicts
```
**Interactive rebase** is how you clean up messy commits before a PR (squash 5 WIP commits into 1 meaningful one).

> ⚠️ **The Golden Rule of Rebasing:** never rebase commits that have been pushed and that others may have based work on (i.e., don't rebase shared/public branches). It rewrites SHAs and breaks others' history. Rebase *local* work only.

**Merge vs Rebase (guaranteed interview question):**
| | Merge | Rebase |
|---|-------|--------|
| History | Preserves true history (merge commits) | Linear, clean |
| Safety | Safe on shared branches | Only on local/private branches |
| Use | Integrating finished features | Updating a feature branch / cleanup before PR |

**🎯 Interview questions.** "Merge vs rebase?" · "What's the golden rule of rebasing?" · "What does `git rebase -i` let you do?" (squash/reword/reorder) · "How do you squash commits?" · "How do you update a feature branch with latest main without a merge commit?" (`git rebase main`).

**🛠️ Exercise.** Make 4 small commits on a branch, then `rebase -i` to squash them into 1 and reword the message. Rebase a feature branch onto an updated main.

---

## 3.5 Pull Requests / Merge Requests

**What it is.** A request to merge your branch into another (usually `main`), with **code review**, **discussion**, and **CI checks** before merge. "Pull Request" (GitHub) = "Merge Request" (GitLab).

**The PR workflow:**
1. Branch off main → commit work → push branch.
2. Open a PR with a clear title/description (what + why + how to test).
3. CI runs automatically (tests, lint, build, security scans).
4. Reviewers comment/approve.
5. Address feedback (more commits or amend).
6. Merge (squash / rebase / merge commit) once approved + green.
7. Delete the branch.

**Merge strategies:** *Squash and merge* (one clean commit per PR — most common), *Rebase and merge* (linear, all commits), *Merge commit* (preserves branch).

**Why it matters.** PRs are where code quality, knowledge sharing, and CI gates happen. As a DevOps engineer you'll *configure* the required checks (branch protection rules).

**🎯 Interview questions.** "What's a PR and why?" · "What makes a good PR?" (small, focused, clear description, passing CI) · "Squash vs merge vs rebase merge?" · "What are branch protection rules?" (require reviews/CI before merging to main).

**🛠️ Exercise.** Fork a repo on GitHub, branch, make a change, open a PR, and request review. Set up a branch protection rule requiring a passing check.

---

## 3.6 Git Workflows

**What it is.** Team conventions for using branches. Know these by name:

- **GitHub Flow** (simple, most common today): `main` is always deployable; branch → PR → review → merge → deploy. Pairs with CI/CD.
- **Git Flow** (heavier): long-lived `main` + `develop`, plus `feature/*`, `release/*`, `hotfix/*`. Good for versioned/release software, overkill for continuous deployment.
- **GitLab Flow**: GitHub Flow + environment branches (`production`, `staging`) or release branches.
- **Trunk-Based Development**: everyone commits to `main`/trunk frequently behind **feature flags**; very short-lived branches. Favored by high-performing/DORA-elite teams for continuous delivery.

**Why it matters.** Different orgs use different flows; you'll be expected to follow and sometimes recommend one.

**🎯 Interview questions.** "Explain Git Flow vs GitHub Flow vs trunk-based." · "Which workflow for continuous deployment?" (trunk-based / GitHub Flow) · "What are feature flags and why pair them with trunk-based dev?" · "What problem do long-lived branches cause?" (merge hell, drift).

---

## 3.7 GitHub

**What it is.** The dominant Git hosting platform + collaboration suite. Key features for DevOps:
- **Repos, PRs, Issues, Projects** (boards).
- **GitHub Actions** — built-in CI/CD ([04-cicd.md](./04-cicd.md)).
- **Branch protection rules**, required reviews & checks, CODEOWNERS.
- **Secrets** (repo/org/environment) for pipelines.
- **Releases & tags**, **Packages** (container/artifact registry — GHCR).
- **Dependabot** (dependency security updates), code scanning.

**🎯 Interview questions.** "How do you protect the main branch?" · "What is CODEOWNERS?" (auto-request reviews from owners of changed paths) · "Where do you store CI secrets in GitHub?" (encrypted Actions secrets).

---

## 3.8 GitLab

**What it is.** A full DevOps platform (self-hostable): Git hosting + **GitLab CI/CD** (very popular, `.gitlab-ci.yml`) + container registry + issues + security scanning, all in one. Common in enterprises that want self-hosting.

**GitHub vs GitLab (interview):** Both do Git + CI/CD + registries. GitLab markets itself as a single integrated DevOps platform and is easy to self-host; GitHub has the largest community and GitHub Actions ecosystem. Terminology: PR (GitHub) vs MR (GitLab).

**🎯 Interview questions.** "GitHub vs GitLab?" · "What's a GitLab Runner?" (the agent that executes CI jobs) · "MR vs PR?" (same concept).

---

## Module 3 hands-on capstone
1. Create a repo, set up `.gitignore`, make a clean commit history.
2. Practice the full feature-branch → PR → review → squash-merge loop on GitHub.
3. Resolve a real merge conflict.
4. Use `rebase -i` to squash and clean commits.
5. Recover a "lost" commit with `reflog`.
6. Set branch protection requiring a passing CI check.

## Common Git interview questions (quick-fire)
- `git fetch` vs `git pull`?
- `git merge` vs `git rebase`? When each?
- `git reset` vs `git revert`?
- How do you undo the last commit (3 ways: soft/mixed/hard)?
- How do you resolve a merge conflict?
- What's the golden rule of rebasing?
- What is `HEAD`, a detached HEAD?
- How do you squash commits?
- What does `git stash` do?
- Difference between `git checkout`, `git switch`, `git restore`?
- How do you recover deleted commits? (`reflog`)
- What is cherry-pick? (`git cherry-pick <sha>` — apply one commit elsewhere)
- Explain GitHub Flow vs Git Flow vs trunk-based.

## Module 3 checklist
- [ ] Explain the working dir / staging / commit / remote model.
- [ ] Branch, merge, and resolve conflicts confidently.
- [ ] Rebase and interactive-rebase (squash) safely.
- [ ] Run a full PR workflow with reviews + CI gates.
- [ ] Compare merge vs rebase, reset vs revert in an interview.
- [ ] Recover lost work with reflog.

Next → [04-cicd.md](./04-cicd.md)
