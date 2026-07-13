# The Whole Loop: How Software Teams Actually Use Git — and How to Use It Well Alone

*Teaching content for an interactive explainer. Written for someone who already commits to main and pushes to origin, but wants a working command of branching, pull requests, CI, conflict resolution, and Docker Compose environments. Also serves GenerationAI as reusable learning content.*

---

## 0. Where you are, and where this takes you

You already do this:

```
git init / git clone
git add . && git commit -m "..."
git push origin main
```

That's a real workflow — it's just a workflow with no safety net. Every commit lands directly on the one branch everything depends on. If a change is half-finished, main is half-broken. If you work from two machines and both push, you get rejected pushes and mysterious "diverged" messages. If you want to experiment, you either risk main or you don't experiment.

Everything in this explainer exists to solve exactly those problems. The core idea is one sentence:

**Main is not where work happens. Main is where finished, verified work is collected.**

Once you internalize that, branches, PRs, and CI stop being ceremony and become obvious: branches are where work happens, PRs are the gate between work and main, and CI is the robot that checks the gate.

---

## 1. The mental model: a commit graph, not a timeline

Git doesn't store your project as a sequence of versions. It stores a **graph of snapshots**. Every commit is a full snapshot of the project plus a pointer to its parent commit(s). A branch is nothing but a movable label pointing at one commit. `main` is a label. `feature/login` is a label. That's it — creating a branch copies nothing and costs nothing.

Three consequences that unlock everything else:

1. **Branching is free.** You can make a branch for a 20-minute experiment and throw it away. Teams branch constantly because it costs nothing.
2. **Merging is graph surgery.** Merging combines two lines of history into one commit with two parents. Git automates it when the changes don't overlap.
3. **HEAD is just "where you're standing."** Checking out a branch moves your working directory to that label's snapshot. Nothing is lost when you switch — commits stay in the graph. But checking out a raw commit hash instead of a branch name — from `git log` output, a CI link, or `git checkout <hash>` — detaches HEAD from any branch; commits you make there are still real, but if you don't give them a branch (`git switch -c newbranch` or `git checkout -b newbranch`) before switching away, they become exactly the kind of "lost" commit `git reflog` exists to recover.

If you've ever been scared of "losing work" in git: commits are almost impossible to lose. `git reflog` records where HEAD has been — 90 days for entries still reachable, but only 30 days once they become unreachable (e.g. after a reset or amend), and it's that 30-day window that matters for recovering a "lost" commit. The dangerous operations are the ones that touch *uncommitted* work (`checkout -- file`, `reset --hard`) — Git 2.23+ split `checkout` into `git switch` (change branches) and `git restore` (discard/restore file changes) to remove that ambiguity; this doc uses `checkout` throughout, but `switch`/`restore` are the newer, less error-prone equivalents. Commit early, commit often, and git becomes very forgiving.

---

## 2. The team loop: GitHub Flow, step by step

This is the workflow most modern teams run. It's called GitHub Flow, and it's a loop you'll run dozens of times a week. Seven steps.

### Step 1 — Start from fresh main

```
git checkout main
git pull origin main
```

Always branch from up-to-date main. Branching from stale main is the #1 source of avoidable merge conflicts.

### Step 2 — Cut a branch named for the work

```
git checkout -b feature/password-reset
```

Naming conventions carry meaning: `feature/…` for new capability, `fix/…` for bug fixes, `chore/…` for maintenance (dependency bumps, config), `hotfix/…` for urgent production repairs. A ticket number helps too: `fix/1482-null-email-crash`. The branch should represent **one unit of reviewable work** — not "everything I did this week."

### Step 3 — Work in small commits

Commit whenever you complete a coherent step: "add reset-token model", "add email send", "wire up form". Small commits make review easier and give you fine-grained undo points. Write messages in the imperative: *what does this commit do when applied?* "Add rate limit to reset endpoint", not "fixed stuff".

### Step 4 — Push the branch and open a Pull Request

```
git push -u origin feature/password-reset
```

`-u` links your local branch to the remote one so future `git push`/`git pull` need no arguments.

Then, on GitHub/GitLab, open a **Pull Request**: a request to merge your branch into main. A PR is three things at once:

- **A diff** — exactly what would change in main, file by file, line by line.
- **A conversation** — reviewers comment on specific lines, ask questions, request changes. You push more commits to the same branch and the PR updates automatically.
- **A gate** — the repo can be configured (branch protection) so nothing reaches main except through a PR with passing checks and an approval.

### Step 5 — CI runs automatically

The moment you open the PR (and on every subsequent push to it), the CI system wakes up. More in section 5 — for now: a robot builds your code, runs the tests, and posts a green check or a red X on the PR. Red X means the conversation pauses until you fix it.

### Step 6 — Review, revise, approve

A teammate reads the diff. They might approve immediately, or leave comments: "this query will be slow on large tables", "missing test for the expired-token case". You push fixes; CI re-runs; they re-review. This step is where teams stop most bugs and where most knowledge transfer inside a team actually happens.

### Step 7 — Merge, delete the branch, deploy

With green CI and an approval, you press merge. The branch's work is now part of main. Delete the branch — it did its job. Many teams auto-deploy main to production or staging at this point (continuous deployment).

Then the loop restarts at step 1 for the next piece of work.

### Why the loop shape matters

Notice what this buys the team: main is **always releasable**, because nothing enters it unreviewed or untested. Ten people can work simultaneously without stepping on each other, because each works on an isolated branch. And every change has a paper trail — the PR records what changed, why, who reviewed it, and what the tests said.

---

## 3. Merging back: three ways history gets combined

When you press the merge button, there are actually three strategies. Teams pick one and stick with it.

**Merge commit** (`git merge`) — creates a commit with two parents, preserving the branch's full history. Honest but noisy: main's history shows every "wip" and "typo" commit.

**Squash and merge** — compresses the whole branch into a single commit on main. The PR becomes one clean unit in history: "Add password reset (#214)". The most common default, and a good one to reach for unless you have a specific reason to want per-commit history on main. Your messy 14 commits stay on the branch; main gets one tidy one.

**Rebase and merge** — replays your branch's commits one by one on top of main, producing a perfectly linear history with no merge commits. Elegant, but rebasing rewrites commit hashes, which is why the iron rule exists: **never rebase commits that others may have already pulled.** Rebase your own unpushed/unshared work freely; never rebase shared history.

### Keeping a long-lived branch current

If your branch lives for more than a day or two, main moves ahead underneath you. Two options to catch up:

```
git merge main          # pull main's changes into your branch; adds a merge commit
git rebase main         # replay your commits on top of new main; linear, cleaner
```

Either is fine on a branch only you work on. The point is: **sync with main regularly** so the final merge is small and boring instead of a week of divergence colliding at once.

---

## 4. Conflicts: what actually happens and what to do

A conflict is not an error and not a disaster. It's git saying: *two commits changed the same lines and I refuse to guess which version you want.*

Git auto-merges anything that doesn't overlap — different files, different regions of the same file. Only genuinely overlapping edits conflict. When they do, git stops mid-merge and writes both versions into the file with markers:

```
<<<<<<< HEAD
    max_retries = 5
=======
    max_retries = 3  # lowered per incident #88
>>>>>>> feature/retry-tuning
```

`HEAD` section = the branch you're on. Below the `=======` = the branch being merged in. Your job is to produce the correct final text — keep one side, keep both, or write something new that honors both intents (here, probably `max_retries = 3` with the comment, or a conversation with whoever set 5). Then:

```
git add config.py
git merge --continue        # or: git rebase --continue
```

A rebase can pause more than once — once per replayed commit that conflicts — so resolve, add, continue may repeat several times before it reports there's nothing left to rebase.

Rules of thumb:

- **Resolve toward intent, not toward text.** Read *why* each side changed the line. Sometimes the right resolution is neither version.
- **When it's someone else's code, talk to them.** A 2-minute conversation beats guessing. On teams, the branch author usually resolves conflicts, pulling in the other author when unsure.
- **If a merge or rebase goes sideways, abort and start over:** `git merge --abort` returns you to the pre-merge state; `git rebase --abort` similarly returns you to the pre-rebase state. Nothing is ruined.
- **Prevent rather than cure:** small PRs, frequent syncs with main, and not letting two people rewrite the same file in the same week.

The tooling helps more than people expect: VS Code and most editors render conflicts as side-by-side "Accept Current / Accept Incoming / Accept Both" choices, and `git status` always lists exactly which files still need resolution.

---

## 5. CI: the robot gatekeeper

**Continuous Integration** is a service (GitHub Actions, GitLab CI, CircleCI…) that runs your project's checks automatically on every push and every PR. The configuration lives in the repo itself — for GitHub Actions, a YAML file in `.github/workflows/`:

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: docker compose -f compose.yaml -f compose.ci.yaml up --exit-code-from tests
```

Read it top to bottom: *when* (on PRs and pushes to main) spin up a fresh Linux machine, check out the code, install dependencies, lint, test — and optionally run the whole docker compose stack and execute integration tests against it. `tests` here is a service defined in `compose.ci.yaml` (shown in section 8) — its exit code decides whether this step passes.

A typical pipeline is a ladder, cheapest checks first:

1. **Lint / format** — seconds. Catches style and obvious errors.
2. **Unit tests** — fast tests of individual functions.
3. **Build** — does it even compile / bundle?
4. **Integration tests** — spin up the compose stack (app + real database) and test the pieces together.
5. **(on merge to main) Build and push a deployable image**, maybe deploy to staging automatically. Automated deployment is **Continuous Delivery/Deployment** — CD, the second half of "CI/CD".

Why teams treat red CI as sacred: CI is the *only* check that never gets tired, never skims a diff, and runs the tests you'd skip when you're in a hurry. Combined with branch protection ("merging requires green checks"), it makes an entire class of accident — "I merged it, but I never ran the tests" — structurally impossible.

The fresh-machine detail matters more than it looks: CI proves your project builds from scratch *from what's committed*. If it only works on your machine because of a file you forgot to commit or a tool you installed years ago, CI catches that on day one instead of during an emergency.

---

## 6. Branching vs forking — two ways to propose changes

These get conflated. Same PR mechanism, different trust situation.

**Branch** — you have write access to the repo. You push branches to it directly and open PRs from branch → main *within the same repo*. This is how teams work internally.

**Fork** — you do *not* have write access. You copy the entire repo to your own account (the fork), push branches to your copy, then open a PR *from your fork to the original repo*. This is how open source works: thousands of strangers can propose changes without anyone granting them write access to the project. Maintainers review the PR exactly as they would a teammate's.

For your own projects and any team you're on, you'll use branches. Forking becomes relevant the day you want to fix a bug in an open-source library you use: fork it, branch, fix, PR to the maintainer.

The other flow difference: on a fork you keep two remotes — `origin` (your fork) and `upstream` (the original). You periodically `git fetch upstream && git merge upstream/main` to stay current with the project.

---

## 7. The other models: GitFlow and trunk-based (so you recognize them)

**GitFlow** (2010) adds long-lived structure: a permanent `develop` branch where features integrate, `release/x.y` branches for stabilizing versions, `hotfix/` branches cut from main for emergencies, and main reserved for tagged production releases. It suits software shipped as *versions* — installed apps, firmware, anything with "v2.3 and v3.0 supported simultaneously." For continuously deployed web software it's widely considered heavier than needed; even its author now recommends simpler flows for that case.

**Trunk-based development** goes the other direction: everyone merges to main at least daily, branches live hours not days, and unfinished features hide behind **feature flags** (code merged but switched off in production). It demands excellent tests and CI discipline; it's how Google and Meta scale to thousands of engineers on one repo.

The spectrum, roughly: GitFlow = maximum structure, slowest integration. GitHub Flow = the pragmatic middle. Trunk-based = minimum branch lifetime, maximum CI reliance. You now know GitHub Flow; you can read the other two on sight.

---

## 8. Docker Compose in this workflow: one stack, many environments

Compose defines your app's whole runtime — app container, database, cache — in a `compose.yaml`. The question is how one definition serves development, CI, and production. Answer: **override files**.

Compose merges multiple files, later files overriding/extending earlier ones:

```
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

**Base — `compose.yaml`** — what's true everywhere: which services exist, how they connect, the internal network.

```yaml
services:
  web:
    build: .
    depends_on: [db]
    environment:
      DATABASE_URL: postgres://app@db:5432/app
  db:
    image: postgres:16
    volumes: [dbdata:/var/lib/postgresql/data]
volumes:
  dbdata:
```

**Dev — `compose.override.yaml`** — loaded *automatically* by plain `docker compose up` (that's the magic of the name). Mounts your source into the container so edits appear instantly, exposes ports, enables debug:

```yaml
services:
  web:
    volumes: [.:/app]          # live code, no rebuild
    ports: ["8000:8000"]
    environment:
      DEBUG: "true"
    command: npm run dev        # hot-reload server
```

**Prod — `compose.prod.yaml`** — used explicitly, never automatically. No source mounts (the code is baked into a built image), restart policies, real secrets from the environment:

```yaml
services:
  web:
    image: registry.example.com/app:${TAG}
    restart: always
    environment:
      DEBUG: "false"
      SECRET_KEY: ${SECRET_KEY}    # injected, never committed
```

That `${SECRET_KEY}` is Compose's own variable interpolation — it resolves from the shell environment or from a `.env` file Compose auto-loads from the project root, a separate mechanism from any dotenv-loading your application does inside the container.

**CI — `compose.ci.yaml`** — like prod but with a `tests` service (the one section 5's `--exit-code-from tests` refers to), a throwaway database (no volume), everything exits when tests finish:

```yaml
services:
  tests:
    build: .
    depends_on: [db]
    environment:
      DATABASE_URL: postgres://app@db:5432/app
    command: npm run test:integration
  db:
    image: postgres:16   # no volume — thrown away after the run
```

### How this meshes with the git loop

The compose files are **code, in the repo, on your branch**. Change a service? That change rides your feature branch, shows up in the PR diff, gets reviewed like any code, and CI actually *runs* the new stack before it merges. Environment differences live in override files and env vars — never in edits you make locally and hope to remember. The whole point: `git clone` + `docker compose up` = a working dev environment on any machine, which is exactly what a multi-machine solo developer needs.

One habit: commit a `.env.example` with placeholder values; git-ignore the real `.env`. Secrets never enter history (they're nearly impossible to scrub out later). This applies to both the Compose-level `.env` and any app-level `.env` — same habit, two different files.

---

## 9. Working alone, from several machines: the adapted loop

You don't need every team ritual. You need the *protections*. Here's what to keep, drop, and change.

### Keep

- **Branch for anything non-trivial.** The 30-second cost buys you: main always works, experiments are free, and half-finished work never blocks an urgent fix. The moment you feel "I'll just be careful" — that's the moment to branch.
- **PRs — yes, to yourself.** Open a PR from your branch even with no reviewer. You get: CI runs before merge, a self-review pass of the diff (you will catch your own bugs — reading a diff is different from writing code), and a searchable record of every change with its reasoning. Six months from now, "why did I change this?" has an answer.
- **CI + branch protection.** Protect main: require PRs, require green checks. Now you *cannot* accidentally push broken code to main from either machine, even at 1 a.m. This is the single highest-value team practice for a solo dev — the robot is your teammate who never sleeps.
- **Compose override discipline.** Dev overrides per machine if needed (`compose.override.yaml` can be git-ignored and machine-specific, or committed if your machines match), prod file explicit.

### Drop

- Approval requirements (GitHub lets you require checks without requiring reviews).
- Heavy branch ceremony — no develop branch, no release branches. GitHub Flow, solo edition.
- Long-lived branches. Merge within a day or two; you're your only integrator, so divergence has no upside.

### Change: the multi-machine rhythm

The rejected-push pain you've felt comes from two machines each thinking they're the source of truth. The fix is a ritual, not a tool:

- **Origin is the source of truth. Machines are disposable caches.**
- **Arriving at any machine:** `git fetch origin` then `git status` — see where this machine stands before touching anything. Then `git pull` (or check out the branch you were on).
- **Leaving any machine:** commit (even "wip: half-done form validation") and push the branch. An unpushed commit is a commit that exists on one hard drive.
- Never leave uncommitted changes overnight on a machine you might not return to next.

**One caveat on the rebase iron rule.** Section 3 says never rewrite shared history. A branch you've pushed and then pulled onto a second machine counts as "shared" for this purpose — shared only with yourself, but shared all the same. If you `git rebase main` to sync it, every commit hash changes, and your next `git push` from *either* machine is rejected as non-fast-forward. In this one situation — you're certain no one but you has touched this branch, from any machine — it's safe to force-push, but use `git push --force-with-lease`, never plain `git push --force`. `--force-with-lease` refuses to overwrite the remote if it holds commits you haven't seen yet (say, a wip push from your other machine), which plain `--force` would silently clobber. It's fine to rewrite history you've shared only with yourself — just push it back with the tool that protects against clobbering unseen work.

Branches make this dramatically easier: pushing a `wip` commit to `feature/x` is always safe — it's your branch, nothing depends on it, and you can squash the mess away at merge time. That freedom is exactly what you don't have when everything happens on main.

### The solo loop, condensed

```
main (protected, always green)
  └─ git checkout -b feature/thing     # on any machine
       … commit, push, commit, push …  # machines stay in sync via origin
  └─ open PR → CI runs → self-review the diff
  └─ squash-merge → main deploys/tagged → delete branch
```

Same shape as the team loop. The only role you dropped is "other humans" — every structural protection stays.

---

## 10. Command reference for the whole loop

| Moment | Command |
|---|---|
| Start work | `git checkout main && git pull` |
| New branch | `git checkout -b feature/name` |
| Save progress | `git add -p && git commit -m "Do X"` |
| First push of branch | `git push -u origin feature/name` |
| Sync branch with main | `git merge main` (or `git rebase main` if unshared) |
| Push after rebasing a pushed branch | `git push --force-with-lease` |
| See what's going on | `git status`, `git log --oneline --graph --all` |
| Conflict: bail out | `git merge --abort` |
| Conflict: finish | fix files → `git add …` → `git merge --continue` |
| After merge, clean up | `git checkout main && git pull && git branch -d feature/name` |
| Find lost commits | `git reflog` |
| Dev stack | `docker compose up` (auto-loads override) |
| Prod stack | `docker compose -f compose.yaml -f compose.prod.yaml up -d` |

---

## 11. Glossary (precise, one line each)

- **origin** — the default name of the remote repo you cloned from; just a saved URL.
- **HEAD** — pointer to the commit/branch you currently have checked out.
- **branch** — a movable label on a commit; not a copy of anything.
- **remote-tracking branch** (`origin/main`) — your local record of where a branch was on the server at last fetch.
- **fetch vs pull** — fetch downloads new commits without touching your files; pull = fetch + merge into your current branch.
- **fast-forward** — a "merge" where main simply moves its label forward because nothing diverged.
- **PR (pull request)** — a reviewed, gated request to merge one branch into another. (GitLab calls it a merge request; same thing.)
- **branch protection** — server-side rules on a branch: require PRs, require passing checks, forbid force-push.
- **CI / CD** — continuous integration (auto-run checks on every change) / continuous delivery-deployment (auto-ship what passes).
- **feature flag** — a runtime switch letting merged code stay dormant in production.
- **fork** — your own server-side copy of someone else's repo, used to propose changes without write access.
- **upstream** — conventional name for the original repo a fork came from.
- **squash merge** — collapsing a branch's commits into one commit on the target branch.
- **rebase** — replaying commits onto a new base; rewrites history, so only for unshared work.
- **compose override file** — an additional YAML merged over the base compose file to specialize an environment.
