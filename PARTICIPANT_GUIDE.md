 <div align="center">

# Git & GitHub Workshop


**Computer Science Undergraduate Society**

December 1, 2026 · 6:30–8:00 PM

</div>

---

## Workshop navigation

| Getting started | Hands-on activities | Reference |
| --- | --- | --- |
| [0. Setup](#0-before-the-workshop) | [4. Branch & commit](#4-make-your-own-branch-and-first-commit-everyone) | [8. Git commands](#8-quick-command-reference) |
| [1. Git vs. GitHub](#1-git-vs-github) | [5. Push changes](#5-push-your-branch-everyone) | [9. Troubleshooting](#9-troubleshooting) |
| [2. Team repository](#2-create-your-team-repository-team-leader-only) | [6. Pull requests](#6-open-review-and-merge-pull-requests-everyone) | [10. Next steps](#10-after-the-workshop) |
| [3. Clone repository](#3-clone-the-repository-everyone) | [7. Merge conflicts](#7-team-challenge-intentionally-create-a-merge-conflict) | [11. Advanced CI/CD](#11-optional-advanced-topic-cicd-with-github-actions) |

---

By the end, you will have cloned a real repository, committed your own changes, opened and reviewed a pull request, and resolved a merge conflict with a teammate. No programming experience is required for the Markdown exercises.

## 0. Before the workshop

- Create a [GitHub account](https://github.com/signup) and sign in to GitHub in your browser.
- Install [Git](https://git-scm.com/downloads) and [VS Code](https://code.visualstudio.com/download). Reopen VS Code after installation.
- Bring your laptop and charger. On Windows use PowerShell or Git Bash; on macOS/Linux use Terminal. In VS Code, select **Terminal → New Terminal**.

Run these commands individually in your terminal. Replace `Your Name` and `YOUR_EMAIL` with your own name and a GitHub-verified email (or your GitHub no-reply email from Settings → Emails). Keep the quotation marks.

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
git config --global user.name
git config --global user.email
```

> [!IMPORTANT]
> **Check:** a Git version and your configured name/email appear.

> [!NOTE]
> Git identity is separate from GitHub authentication. For HTTPS pushes, sign in through the browser credential prompt if available. GitHub account passwords are not accepted for Git operations. Ask a helper if authentication fails; never share a token or password.

## 1. Git vs. GitHub

Git records versions of files on your computer. GitHub hosts repositories online so teams can share work. A repository contains files and Git history. A commit records a snapshot of staged changes. A branch is a separate line of development; `main` is the shared version of our project.

```mermaid
flowchart TD
    A["Working Directory"] -->|git add| B["Staging Area"]
    B -->|git commit| C["Local Repository"]
    C -->|git push| D["GitHub Repository"]
    D -->|git pull| A

    style A fill:#64748b,color:#fff
    style B fill:#bf8700,color:#fff
    style C fill:#238636,color:#fff
    style D fill:#0969da,color:#fff
```

## 2. Create your team repository (team leader only)

1. Form a group of 2–3 (ideally pairs) and choose one leader. Assign each group a team number.
2. Open the instructor's public starter template link. If you are reading this guide in the starter template on GitHub, you are already there.
3. Click **Use this template → Create a new repository**. Choose your personal account as owner, name the repository `student-survival-guide-team-01` (replace `01` with your team number), select **Private**, leave Include all branches unchecked, and create it.
![Use this template button location](screenshots/image.png)
4. Open the NEW team repository (not the instructor's template). Go to **Settings → Collaborators → Add people** (labels may vary). Search each teammate's exact GitHub username and send invitations.
![add collaborators button](screenshots/image-2.png)
5. Teammates accept the invitation from GitHub/email. The leader opens **Code → HTTPS → Copy URL** and shares this URL with the group. Everyone must clone the same team repository. Do not fork or download the ZIP.

> [!IMPORTANT]
> **Check:** all teammates can open the private team repository while signed in. The files `README.md`, `meetup.md`, `.gitignore` and this guide should appear.

## 3. Clone the repository (everyone)

Open a terminal in your usual projects folder (not inside another Git repository). The commands below use a fictional team leader, `TEAM_LEADER`, and team 01.

> [!IMPORTANT]
> **Replace `TEAM_LEADER` and `01` with your team's actual values, or paste the copied HTTPS URL after `git clone`.**

Run one command per line. The `cd` folder must match the actual repository name.

```bash
git clone https://github.com/TEAM_LEADER/student-survival-guide-team-01.git
cd student-survival-guide-team-01
git status
git remote -v
git log --oneline -5
```

Open the cloned folder in VS Code: `code .` if available, otherwise File → Open Folder and choose the cloned folder. Use the VS Code terminal in that folder for the rest of the workshop.

> [!IMPORTANT]
> **Check:** `git status` shows branch `main` and a clean working tree. `origin` in `git remote -v` points to your TEAM repository, not the instructor's template.

## 4. Make your own branch and first commit (everyone)

Choose a unique lowercase identifier (e.g. your first name plus initial). The example below uses `alex` and a study topic. Replace `alex` consistently in your branch and filename with your identifier.

> [!IMPORTANT]
> Each teammate must use a different branch and file. Leave `meetup.md` unchanged for now.

```bash
git switch main
git pull --ff-only
git switch -c add-alex-tips
git status
```

In the VS Code Explorer, click New File inside the cloned folder. Name it `tips-alex.md` (use your identifier). Write 2–3 student tips in Markdown, such as:

```markdown
# Study tips
- Find a quiet study space before exams.
- Bring a charger to the library.
```

Save the file (Ctrl+S on Windows/Linux, Cmd+S on macOS). Then run:

```bash
git status
git add tips-alex.md
git diff --staged
git commit -m "Add student tips"
git status
git log --oneline -5
```

> [!IMPORTANT]
> **Check:** before `git add`, your new file is untracked. After adding it, it is staged. After committing, you have a clean working tree and a new commit on your branch.

> [!TIP]
> `git diff` shows unstaged edits to tracked files; it does not show the contents of brand-new untracked files. `git diff --staged` shows what you are about to commit. Press `q` if Git opens a pager.

## 5. Push your branch (everyone)

```bash
git push -u origin add-alex-tips
```

Use your own exact branch name.

> [!TIP]
> `-u` sets the upstream; later pushes on that branch can be simply `git push`.

> [!IMPORTANT]
> **Check:** refresh the team repo on GitHub; your branch should be listed.

> [!TIP]
> If you see an authentication or permission error, verify the correct GitHub account and accepted invitation before trying again.

## 6. Open, review and merge pull requests (everyone)

### Author
1. Open your team repository on GitHub. Click **Compare & pull request** if shown, or **Pull requests → New pull request**.
![pull request button location](screenshots/image-1.png)
2. Base: `main` (destination). Compare: `add-alex-tips` (your branch).
3. Title: `Add student tips`. Description: what you added and how you checked it.
4. Click **Create pull request** and send the PR link to a teammate.

### Reviewer (not the author)
1. Open your teammate's PR. Click **Files changed** and check that their file contains useful tips and no sensitive data.
2. Choose **Review changes**; leave a specific comment or approve, then submit the review. Example: “The tips are clear. The filename is unique.” You cannot approve your own PR.
3. Once reviewed, an authorized teammate or the owner clicks **Merge pull request → Confirm merge**. Use a merge commit if available. Repeat until all contributions are merged. Do not delete branches that still have unmerged work.

### Everyone: update your own local main

```bash
git switch main
git pull --ff-only
git status
git log --oneline -5
```

> [!IMPORTANT]
> **Check:** the team repository's `main` and your local folder contain each student's unique `tips-*.md` file. The first commit, branch, push and PR together count as your contribution; there is no need to create a second tips branch.

## 7. Team challenge: intentionally create a merge conflict

A conflict happens when Git cannot automatically combine competing edits to the same part of a file. Pick two teammates, A and B. A third teammate can review and help. Both must start from the same updated `main` with exactly `Meetup: TBD` in `meetup.md`.

> [!WARNING]
> **Do not merge either conflict PR until BOTH branches are created, edited, committed and pushed.**

### A: make your change

```bash
git switch main
git pull --ff-only
git switch -c conflict-a
```

Open `meetup.md` in VS Code. Replace the entire line with `Meetup: Taylor Library`, then save.

```bash
git add meetup.md
git commit -m "Set meetup to Taylor Library"
git push -u origin conflict-a
```

### B: make a different change (before A merges)

```bash
git switch main
git pull --ff-only
git switch -c conflict-b
```

Open `meetup.md`. Replace the entire line with `Meetup: Weldon Library`, then save.

```bash
git add meetup.md
git commit -m "Set meetup to Weldon Library"
git push -u origin conflict-b
```

### Both: open PRs

Create two PRs into `main`, one from `conflict-a` and one from `conflict-b`. Once both exist, review and merge **A's PR only**. B's PR should now report a conflict. If it doesn't, check that both people edited the same original line before A merged.

### B: resolve locally

Stay in your own clone. Start with a clean working tree on `conflict-b`.

```bash
git switch conflict-b
git status
git fetch origin
git merge origin/main
git status
```

The merge reports a conflict in `meetup.md`. Open the file. You may see markers like these (labels can vary):

```text
<<<<<<< HEAD
Meetup: Weldon Library
=======
Meetup: Taylor Library
>>>>>>> origin/main
```

The team agrees on one final version. For example, replace the whole block with just `Meetup: Weldon Library`. Remove ALL markers and the unwanted line. Save, then run:

```bash
git add meetup.md
git diff --staged
git commit -m "Resolve meetup conflict"
git push
git status
```

> [!NOTE]
> If `git diff --staged` is empty because your chosen text matches your branch, the merge still needs a commit. Check `git status` for “all conflicts fixed but you are still merging”.

> [!WARNING]
> If you get stuck before committing, `git merge --abort` cancels the in-progress merge (start clean). Ask a helper rather than force pushing or resetting.

Refresh B's PR, review the resolved file, and merge it. Everyone syncs:

```bash
git switch main
git pull --ff-only
git status
```

> [!IMPORTANT]
> **Final check:** all tips files exist, `meetup.md` has one agreed line with no markers, and everyone's working tree is clean.

## 8. Quick command reference

| Command | What it does |
| --- | --- |
| `git init` | Creates a Git repository in the current folder (not needed for a clone). |
| `git clone URL` | Copies a remote repo and its history into a new folder. |
| `git status` | Shows current branch and file state. Use it often. |
| `git remote -v` | Shows remote URLs. |
| `git diff` | Shows unstaged changes to tracked files. |
| `git add FILE` | Stages a file's current content. |
| `git diff --staged` | Shows staged changes. |
| `git commit -m "MESSAGE"` | Records the staged snapshot locally. |
| `git log --oneline -5` | Shows up to five recent commits. |
| `git branch` | Lists local branches; `*` marks the current branch. |
| `git switch -c NAME` | Creates and switches to a branch. |
| `git switch main` | Switches to the existing main branch. |
| `git push -u origin NAME` | Publishes a branch and sets its upstream. |
| `git push` | Uploads commits to the tracked remote branch. |
| `git pull --ff-only` | Updates the current branch only when fast-forward is possible. |
| `git fetch origin` | Downloads remote history without merging. |
| `git merge origin/main` | Integrates the fetched remote main into your current branch. |
| `git restore --staged FILE` | Unstages a file without discarding edits. |
| `git merge --abort` | Cancels an in-progress merge before committing. |

## 9. Troubleshooting

| Symptom | What to do |
| --- | --- |
| `git` not recognized | Install Git and reopen your terminal; run `git --version`. |
| `not a git repository` | Run `pwd` or `Get-Location`; `cd` into the cloned project. |
| Repository not found / permission denied | Verify the URL, correct account and accepted collaborator invitation. |
| `Author identity unknown` | Configure `user.name` and `user.email` as in step 0. |
| Nothing to commit | Save the file, run `git status`, stage the intended file. |
| Wrong branch | Check `git status` and `git branch`. Preserve uncommitted work before switching. |
| No upstream | `git push -u origin YOUR_BRANCH` (substitute your branch). |
| Push rejected / non-fast-forward | Fetch, inspect and ask a helper if histories diverge. Do not force push. |
| `main` will not fast-forward | Stop and ask a helper; you may have committed directly to main. |
| Staged wrong file | `git restore --staged FILE` keeps your working edits. |
| Conflict markers | Edit affected file, remove markers, stage, commit, push. |
| Secret accidentally committed | Stop, notify the repo owner, rotate/revoke it. `.gitignore` does not erase history. |

## 10. After the workshop

- Make small, meaningful commits: `Add study tips`, not `stuff`.
- Pull main before branching; avoid direct commits to shared main. Review teammates' PRs.
- `.gitignore` prevents matching untracked files from being added accidentally (e.g. `.env`, `node_modules/`). It does not untrack already committed files. Never commit secrets.
- CI (continuous integration) runs automated checks such as tests; CD (continuous delivery/deployment) automates release or deployment when configured. GitHub Actions can run checks on PRs.

Continue practising: [Pro Git](https://git-scm.com/book/en/v2), [GitHub Skills](https://skills.github.com/), [Learn Git Branching](https://learngitbranching.js.org/), [GitHub PR documentation](https://docs.github.com/en/pull-requests), [GitHub Actions](https://docs.github.com/en/actions).


## 11. Optional Advanced Topic: CI/CD with GitHub Actions

**For those who finish early or want to learn more.**

### What is CI/CD, and why does it matter?

So far, we've used Git and GitHub to share code and review pull requests. But imagine working on a larger project: how do you know that a teammate's change hasn't broken something?

- **CI (Continuous Integration):** Automatically runs checks whenever developers push changes or open pull requests. These checks can include automated tests, code formatting, and building the project.
- **CD (Continuous Delivery):** Automates the process of preparing tested code for release, typically with a manual approval before deployment.
- **CD (Continuous Deployment):** Automatically deploys changes that pass all required checks without manual approval.

> [!NOTE]
> GitHub does not automatically test every repository. Developers must configure the checks they want to run.

### How CI/CD fits into our Git workflow

```mermaid
flowchart TD
    A[Create a branch] --> B[Make changes and commit]
    B --> C[Push to GitHub]
    C --> D[Open a pull request]
    D --> E[GitHub Actions runs checks]
    E --> F{Checks passed?}
    F -->|Yes| G[Code review]
    F -->|No| H[Fix issues]
    H --> B
    G --> I[Merge into main]
    I --> J[Optional deployment]

    style G fill:#238636,color:#fff
    style H fill:#da3633,color:#fff
    style I fill:#238636,color:#fff
    style E fill:#0969da,color:#fff
```

In professional development, teams can configure GitHub to require certain automated checks to pass before a pull request can be merged.

### Key GitHub Actions concepts

| Concept | Explanation |
| --- | --- |
| Workflow | An automated process defined in a YAML file inside `.github/workflows/`. |
| Trigger | An event that starts a workflow, such as a push or pull request. |
| Job | A collection of steps executed together. |
| Runner | The machine that executes the job, such as a GitHub-hosted Linux environment. |
| Step | An individual command or action within a job. |
| Action | A reusable component that performs a specific task. |
| Status check | The result displayed on a commit or pull request indicating whether the automated checks passed. |

### Example: Adding CI to our Student Survival Guide

We could configure GitHub to automatically check our workshop repository whenever someone submits a pull request.

To do this, we would create a file called:

`.github/workflows/ci.yml`

With the following content:

```yaml
name: Check Student Survival Guide

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  check-guide:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository
        uses: actions/checkout@v6

      - name: Verify required files
        run: |
          test -f README.md
          test -f meetup.md

      - name: Check for merge conflict markers
        run: |
          if grep -Eq '^(<<<<<<< |=======|>>>>>>> )' meetup.md; then
            echo "Unresolved merge conflict markers found"
            exit 1
          fi
          echo "Guide checks passed"
```

**What happens when someone opens a pull request?**

1. GitHub detects the pull request targeting `main`.
2. GitHub Actions starts the workflow on a Linux runner.
3. The workflow downloads the repository files using `actions/checkout`.
4. It checks that `README.md` and `meetup.md` exist.
5. It checks that `meetup.md` does not contain unresolved Git merge conflict markers.
6. GitHub displays whether the checks passed or failed on the pull request.

If a check fails, developers can inspect the logs under the **Checks** tab of the pull request or the repository's **Actions** tab.

This example is intentionally simple. It does not catch every possible mistake, but it demonstrates how automated checks can support the collaboration workflow we just learned.

### What does CI look like in real software development?

In a larger software project, GitHub Actions can do much more than check whether files exist.

**Python projects:**
- Install Python and project dependencies.
- Run code formatters and linters.
- Execute automated unit tests using `pytest`.
- Check that the application builds successfully.
- Report failures directly on pull requests.

**JavaScript/TypeScript projects:**
- Install dependencies using `npm ci`.
- Run automated tests using `npm test`.
- Check code quality using ESLint.
- Build the application using `npm run build`.
- Optionally deploy the application after successful checks.

**Example Python CI workflow:**

```yaml
name: Python Tests

on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6

      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: |
          python -m pip install pytest

      - name: Run tests
        run: |
          python -m pytest
```

> [!NOTE]
> This assumes the repository contains tests that `pytest` can discover and that no additional project dependencies are required.

Every time someone opens or updates a pull request targeting `main`, GitHub Actions runs the test workflow and reports the results.

### Advanced concepts worth knowing

**Branch Protection and Rulesets**

GitHub can enforce rules that prevent developers from merging changes until required checks pass or another developer approves the pull request.

**Matrix Testing**

A single workflow can run tests across multiple operating systems or programming language versions to verify compatibility.

**Artifacts and Caching**

Workflows can save build outputs as artifacts and cache dependencies to reduce repeated installation time.

**Secrets and Permissions**

Workflows sometimes need credentials to interact with external services. GitHub provides secret-management features for this purpose. Workflows should use only the permissions they need, and credentials should never be committed to the repository.

**Automated Deployment**

Once a project passes its checks, a configured CD workflow can automatically deploy an application to a hosting platform.

### Does passing CI mean the code is correct?

Not necessarily.

Automated checks can catch problems that developers have specifically configured them to detect, but they cannot guarantee that the software is bug-free, secure, or meets every requirement.

This is why professional development workflows often combine:

- Automated testing
- Code reviews
- Branch protection
- Manual testing
- Continuous integration


### Further Reading

- [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Actions Quickstart](https://docs.github.com/en/actions/get-started/quickstart)
