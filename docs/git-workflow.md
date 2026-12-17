# Git workflow for AMASA_PRO

The exact commands for this project, in the order the TA's session teaches them. Copy one block at a time into the VS Code terminal (**Terminal > New Terminal**), not the whole file at once.

Repository: <https://github.com/yasserashraf797-cell/AMASA_PRO>

> A note on the name: the steps deck shows the repository name `AMSA_PRO`. The repository that was actually created is `AMASA_PRO`. Always copy the URL from GitHub itself (the green **Code** button), never retype it.

---

## Part 1: first push, in order

### Step 0. Set your identity (once per machine)

```bash
git config --global user.name "Yasser Ashraf"
git config --global user.email "yasserashraf797-cell@users.noreply.github.com"
git config --global init.defaultBranch main
```

`user.email` here is your GitHub noreply address. It links commits to your account without publishing your personal email. If the course wants your university email on the commits, use that instead: `git config --global user.email "your.name@university.edu"`.

Check it took:

```bash
git config --global --list
```

### Step 1. Open the project folder in VS Code

**File > Open Folder** and pick the `AMASA_PRO` folder, the one that contains `README.md`. Then open the terminal: **Terminal > New Terminal**. The terminal must be inside that folder. Confirm with `ls` (macOS/Linux) or `dir` (Windows): you should see `README.md`, `data`, `dashboard`, `docs`.

### Step 2. Initialize the repository

```bash
git init
```

This creates a hidden `.git` folder. Nothing is uploaded yet; this only starts the local history.

### Step 3. Check what will be tracked

```bash
git status
```

You should see `README.md`, `.gitignore`, `data/`, `dashboard/` and `docs/` as untracked files, and **no** `~$` files. If you see a `~$Netflix_Titles_Excel.xlsx`, close the workbook in Excel: that is a lock file, and `.gitignore` already excludes it.

### Step 4. Stage everything

```bash
git add .
```

### Step 5. Ignore the LF/CRLF warning

You will probably see lines like this:

```
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
```

This is normal on Windows and **nothing failed**. Windows and Linux mark the end of a line differently; Git is telling you it will convert them. The files were staged successfully. Two things you can do:

- Do nothing. The warning is harmless and the commit will work.
- Or silence it once per machine, before committing:

```bash
git config --global core.autocrlf true
```

Do **not** run `git reset` or delete the files because of this warning.

### Step 6. Make the first commit

```bash
git commit -m "chore: initial project structure with dataset, workbook, dashboard and docs"
```

If this fails with **Author identity unknown**, go back to Step 0. That error means Git does not know who you are yet:

```
*** Please tell me who you are.
fatal: unable to auto-detect email address
```

Fix it, then run the `git commit` line again. The staged files are still staged; you do not need to repeat `git add`.

### Step 7. Rename the branch to main

```bash
git branch -M main
```

Older Git versions name the first branch `master`. The course and GitHub both expect `main`. `-M` renames it whether or not a branch called `main` already exists.

### Step 8. Connect the folder to GitHub

```bash
git remote add origin https://github.com/yasserashraf797-cell/AMASA_PRO.git
```

Check it:

```bash
git remote -v
```

You should see the URL twice, once for `fetch` and once for `push`. If you typed the URL wrong, remove and re-add it:

```bash
git remote remove origin
git remote add origin https://github.com/yasserashraf797-cell/AMASA_PRO.git
```

### Step 9. Push

```bash
git push -u origin main
```

`-u` remembers the pairing, so every later push is just `git push`.

If this fails with **src refspec main does not match any**, your local branch is still called `master`. Run `git branch -M main` (Step 7) and push again. If it fails with `remote origin already exists`, the remote is set: check it with `git remote -v` and push again.

A browser window may open asking you to sign in to GitHub. Sign in and approve; the terminal finishes on its own.

### Step 10. Confirm on GitHub

Open <https://github.com/yasserashraf797-cell/AMASA_PRO>. You should see the README rendered on the page, five items in the file list, and one commit. That is the end of the first push.

---

## Part 2: the daily loop, for every task after this

Never work directly on `main`. One task, one branch, one pull request.

### 1. Sync

```bash
git checkout main
git pull origin main
```

### 2. Branch

```bash
git checkout -b feature/clean-data-sheet
```

Name it after the task. Our branch names:

| Branch | Task |
| --- | --- |
| `feature/excel-cleaning` | Raw Data to Clean Data formulas |
| `feature/excel-functions` | Calculations and Functions sheets |
| `feature/pivot-summary` | Pivot Summary and PivotTable |
| `feature/dashboard` | The Power BI dashboard |
| `feature/readme-and-docs` | README, git-workflow, Teams messages |
| `chore/repo-setup` | `.gitignore`, repository settings |

### 3. Commit as you go

Small commits, each one a single logical change:

```bash
git status
git add data/Netflix_Titles_Excel.xlsx
git commit -m "feat: add TRIM and IF cleaning formulas to Clean Data"
```

Commit message format is `type: description`, imperative, e.g. `fix: strip runtime from rating column`, `docs: explain pivot refresh steps`, `style: widen columns on Clean Data`. A message that only says `update` will be rejected in review.

### 4. Push the branch

```bash
git push origin feature/clean-data-sheet
```

The first push of a new branch prints a link in the terminal. Click it.

### 5. Open the pull request

On GitHub: **Compare & pull request**, or **Pull requests > New pull request**, with `base: main` and `compare: feature/clean-data-sheet`. Write what changed and how to check it, then **Create pull request**.

### 6. Review and merge

Ask a teammate to review. They open **Files changed**, leave comments if needed, then **Review changes > Approve**, then **Merge pull request**. Delete the branch afterwards, and delete it locally too:

```bash
git checkout main
git pull origin main
git branch -d feature/clean-data-sheet
```

---

## Part 3: errors we hit, and what to do

| Message | What it means | What to do |
| --- | --- | --- |
| `Author identity unknown` / `Please tell me who you are` | No `user.name` or `user.email` set | Run the two `git config --global` lines from Step 0, then commit again |
| `warning: LF will be replaced by CRLF` | Line endings differ between Windows and Git. Not an error | Ignore it. Optionally `git config --global core.autocrlf true` |
| `src refspec main does not match any` | Local branch is `master`, you pushed `main` | `git branch -M main`, then `git push -u origin main` |
| `remote origin already exists` | The remote is already set | `git remote -v` to check the URL, or `git remote set-url origin <url>` |
| `failed to push some refs` / `Updates were rejected` | Someone pushed to `main` before you | `git pull origin main`, fix any conflicts, then push again. Never `git push --force` on `main` |
| `nothing to commit, working tree clean` | You forgot `git add`, or there is nothing new | `git status` first; then `git add .` and commit |
| `fatal: not a git repository` | The terminal is not inside the project folder | `cd` into `AMASA_PRO`, or reopen the folder in VS Code |
| `Permission denied (publickey)` or a 403 on push | Sign-in problem | Push again and sign in through the browser; do not paste a password, GitHub needs a browser sign-in or a token |

### Merge conflicts

If two people edit the same lines, the merge stops:

1. Open the conflicted file in VS Code. Look for `<<<<<<<`, `=======`, `>>>>>>>`.
2. Decide with your teammate which version is correct, keep it, and delete the marker lines.
3. `git add .`, then `git commit -m "fix: resolve conflict in README"`, then `git push`.

Never resolve a conflict by deleting the other person's work.
