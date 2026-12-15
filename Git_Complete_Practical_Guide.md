# Git Simple Guide (Easy Words)

How to read this guide:

- Every command has a `#` comment. The comment tells you **what happens** in simple words.
- Lines starting with `#` are only notes. Git does not run them.
- Read top to bottom the first time. Later, use **Section 23 (Quick Finder)** to find a command fast.

---

## 0. First understand the 4 places

Think of Git like sending a parcel:

| Place | Real-life picture |
|---|---|
| **Working area** | Your desk. You edit files here. |
| **Staging area** | The parcel box. You put in only the things you want to send. |
| **Local repo** | Your outbox. Parcels are sealed and saved on your computer. |
| **Remote repo** | The post office (GitHub / GitLab). Your team can see it. |

```
WORKING AREA --git add--> STAGING AREA --git commit--> LOCAL REPO --git push--> REMOTE REPO
 (edit here)              (pick what to save)          (saved on your PC)      (GitHub, shared)
```

### What each command does (very short)

| Command | Simple meaning |
|---|---|
| `git add` | Put my changes into the parcel box |
| `git commit` | Seal the box and save it on my computer |
| `git push` | Send the saved box to GitHub |
| `git fetch` | Look at what is new on GitHub. **My files do not change.** |
| `git pull` | Download from GitHub **and** update my files |
| `git clone` | Download the whole project the first time |
| `git restore file` | Throw away my edits in that file |
| `git restore --staged file` | Take the file out of the parcel box (edits stay) |
| `git stash` | Hide my unfinished work in a drawer |
| `git stash pop` | Take the hidden work out of the drawer |
| `git switch branch` | Move to another branch. My files change to match it. |

**Why do we need the Staging area?**
You changed 10 files, but only 3 are for this task. Add those 3, commit them. The other 7 stay on your desk, untouched.

### Words you will see

| Word | Simple meaning |
|---|---|
| Repo | The project folder + all its history |
| Commit | One save point. It has an ID (like `3f9a2c1`), a message and an author. |
| Branch | A separate line of work. Like a copy to try things safely. |
| HEAD | "You are here" marker |
| origin | The nickname of your GitHub repo |
| Upstream | The GitHub branch your local branch is connected to |
| Tracked file | A file Git already knows |
| Untracked file | A new file Git does not know yet |

### Best daily habit

```bash
git status   # 1. see what changed
git diff     # 2. read the exact changes
git add      # 3. choose files for the next save
git diff --staged   # 4. check what you chose
git commit   # 5. save on my computer
git push     # 6. upload to GitHub
```

---

## 1. Setup: init, clone, config

### `git init` - start Git in a new folder

```bash
mkdir payment-api   # make a new folder
cd payment-api      # go inside the folder
git init            # start Git here. A hidden .git folder is created. That is your Local repo.
```

### `git clone` - download an existing project

```bash
git clone https://github.com/company/payment-api.git                 # download the full project with all history
git clone https://github.com/company/payment-api.git my-folder       # download, but put it in a folder with my own name
git clone -b development https://github.com/company/payment-api.git # download and start on the development branch
git clone --depth 1 https://github.com/company/payment-api.git       # download only the latest version, no old history. Fast. Good for CI.
```

> Joining a project that already exists? Use `clone`. Do **not** run `git init` inside a cloned project.

### `git config` - tell Git who you are (do this once)

```bash
git config --global user.name "Srihari"               # my name, shown on every commit (all my projects)
git config --global user.email "srihari@company.com"  # my email, shown on every commit (all my projects)
git config user.email "srihari@company.com"           # no --global = only for THIS project. Useful for a work email in a work project.
git config --system core.editor vim                   # for ALL users of this computer (needs sudo)
git config --global init.defaultBranch main           # new projects will start with a branch named main
git config --list                                     # show all my settings
git config --get user.email                           # show only my email
git config user.name                                  # show only my name
git config --list --show-origin                       # show each setting AND which file it comes from. Use this when Git uses the wrong email.
```

| Level | Flag | Works for | Stored in |
|---|---|---|---|
| Local | (none) | Only this project | `.git/config` |
| Global | `--global` | All projects of my user | `~/.gitconfig` |
| System | `--system` | Everyone on this computer | `/etc/gitconfig` |

Rule: **Local wins over Global, Global wins over System.**

### Connect a local project to GitHub

```bash
git remote add origin https://github.com/company/payment-api.git  # save the GitHub address with the nickname "origin"
git branch -M main                                                # rename my current branch to main
git push -u origin main                                           # first upload. -u connects my main to origin/main.
```

---

## 2. Check where you are

### `git status` - the command you will use the most

```bash
git status      # show my branch and which files are changed, staged, or new
git status -s   # same, but short
```

What the short symbols mean:

```text
 M Dockerfile       # M in the RIGHT column = edited, NOT added yet (still on my desk)
M  Dockerfile       # M in the LEFT column  = edited AND added (in the parcel box)
A  deployment.yaml  # new file, already added
?? test.txt         # new file, Git does not know it yet
 D old.yaml         # file deleted, deletion not added yet
D  old.yaml         # file deleted, deletion already added
```

### Small info commands

```bash
git branch --show-current       # print only the name of my current branch
git rev-parse --show-toplevel   # print the main folder of this project
git rev-parse HEAD              # print the full ID of the current commit
git rev-parse --short HEAD      # print the short ID of the current commit
```

> Run `git status` before you switch branch, commit, pull, or delete files.

---

## 3. Add, restore, remove, move files

### `git add` - Working area to Staging area

```bash
git add Dockerfile                  # add one file to the parcel box
git add Dockerfile deployment.yaml  # add two files
git add .                           # add ALL changes in this folder and below (new, edited, deleted)
git add -A                          # add ALL changes in the whole project
git add -u                          # add only files Git already knows. New files are skipped.
git add '*.yaml'                    # add all .yaml files (keep the quotes)
git add -p                          # add piece by piece. Git asks y (yes) or n (no) for each piece.
```

| Command | New files | Edited files | Deleted files |
|---|---|---|---|
| `git add .` | yes | yes | yes (this folder and below) |
| `git add -A` | yes | yes | yes (whole project) |
| `git add -u` | no | yes | yes |
| `git add file` | that file | that file | that file |

**Example:** you changed `Dockerfile`, `deployment.yaml`, `notes.txt`. Your task is only the Docker image.

```bash
git status            # see all changed files
git add Dockerfile    # add only the Dockerfile
git diff --staged     # check: only Dockerfile is in the parcel box
```

### `git restore` - undo file edits

```bash
git restore Dockerfile                   # throw away my edits. File goes back to the last commit. NO UNDO!
git restore .                            # same, for all files in this folder and below
git restore --staged Dockerfile          # take the file OUT of the parcel box. My edits stay in the file.
git restore --source=HEAD~1 Dockerfile   # bring back the Dockerfile as it was one commit ago
git restore --source=a1b2c3d Dockerfile  # bring back the Dockerfile from one specific commit
```

- `git restore file` = **throw away** my edits.
- `git restore --staged file` = **unstage**, but **keep** my edits.

### `git rm` - delete files

```bash
git rm old-deployment.yaml   # delete the file from my folder AND add the deletion
git rm -r old-manifests/     # delete a whole folder AND add the deletion
git rm --cached .env         # Git forgets the file, but the file stays on my computer
```

> If a real password was committed, `git rm --cached` is **not enough**. The password is still in old commits. **Change the password.**

### `git mv` - rename or move files

```bash
git mv old-name.yaml new-name.yaml          # rename the file and add the change
git mv deployment.yaml k8s/deployment.yaml  # move the file into the k8s folder and add the change
```

---

## 4. `git diff` - see exactly what changed

How to read the result: a line starting with `-` was **removed**. A line starting with `+` was **added**.

```bash
git diff                          # my edits that are NOT added yet
git diff --staged                 # what my NEXT commit will contain
git diff --cached                 # same as --staged
git diff HEAD                     # ALL uncommitted changes (added + not added)

git diff HEAD~1 HEAD              # what the LAST commit changed
git diff a1b2c3d e4f5a6b          # compare any two commits
git diff a1b2c3d                  # what changed since that old commit
git diff a1b2c3d -- Dockerfile    # same, but only for one file

git diff main development         # what development has that main does not
git diff origin/main              # my branch vs main on GitHub (run git fetch first)

git diff -- Dockerfile            # not-added changes of one file only
git diff --stat                   # short summary: which files and how many lines
git diff --name-only              # only the NAMES of changed files
git diff --staged --name-only     # only the NAMES of added files
git diff --check                  # find extra spaces at line ends before committing
```

**Example:** you changed 5 files but want to commit only 2.

```bash
git status                                    # see all changed files
git diff                                      # read my edits
git add Dockerfile deployment.yaml            # add only these 2
git diff --staged                             # read exactly what will be saved
git commit -m "Update container deployment"   # save only those 2 files
```

---

## 5. `git commit` - Staging area to Local repo

```bash
git commit -m "Update payment API Dockerfile"   # save the added files as one commit, with a message
git commit                                      # opens an editor so I can write a longer message
git commit -am "Update application config"      # -a = add all KNOWN edited files first, then commit. New files are NOT included.
git commit --allow-empty -m "Trigger CI"        # commit with no file changes. Used to run the pipeline again.
```

> `git commit` does **not** upload. It only saves on your computer. Use `git push` to upload.

**Good message:** says what and why, short. Example: `Update Dockerfile base image to node:20`.
**Bad message:** `changes`, `fix`, `asdf`.

### `git commit --amend` - fix the LAST commit (only if NOT pushed)

```bash
# Case 1: the message is wrong
git commit -m "update"                                  # bad message
git commit --amend -m "Update payment API deployment"   # replace the message of the last commit. It gets a new ID.

# Case 2: I forgot a file
git add deployment.yaml          # add the forgotten file
git commit --amend --no-edit     # put it INTO the last commit. --no-edit = keep the same message.
git show --name-only HEAD        # check: both files are now in the last commit
```

- `--amend` = do not make a new commit, change the last one.
- `--no-edit` = do not ask me for a new message.
- The commit gets a **new ID**. Never amend a commit that is already pushed and shared.

---

## 6. Read history: log, show, shortlog

### `git log` - see the list of commits

```bash
git log                                        # full history, newest first
git log --oneline                              # one line per commit
git log --oneline -5                           # only the last 5 commits
git log --oneline --graph --all                # all branches drawn as a text tree
git log --all --decorate --oneline --graph     # same, and also shows branch and tag names
git log --author="Srihari"                     # only commits by this person
git log --since="2 weeks ago"                  # only recent commits
git log -- Dockerfile                          # commits that changed this file
git log --follow -- Dockerfile                 # history of this file, even if it was renamed
git log -p -- Dockerfile                       # history of this file + the exact line changes
git log --stat                                 # history + which files changed in each commit
git log -S"proxy_timeout" --oneline            # commits that added or removed this exact text
git log main..feature/login --oneline          # commits on feature/login that main does not have
git log --date=short --pretty=format:"%h %ad %an %s"   # custom view: id, date, author, message
```

### `git show` - open one commit

```bash
git show                      # the latest commit and what it changed
git show a1b2c3d              # one commit (take the ID from git log)
git show --stat a1b2c3d       # summary of files changed in that commit
git show --name-only a1b2c3d  # only the file names
git show a1b2c3d:Dockerfile   # the Dockerfile exactly as it was in that commit
git show HEAD~2               # the commit 2 steps before the latest
git show v1.0.0               # the commit behind this tag
```

### `git shortlog`

```bash
git shortlog -sn   # how many commits each person made, highest first
```

---

## 7. Branches: branch, switch, checkout

**Rule:** never work directly on `main`. Make a branch for every task.
When you switch branch, the files on your desk change to match that branch.

### `git branch` - list, create, rename, delete

```bash
git branch                                        # list my branches. * = the one I am on
git branch -r                                     # list branches on GitHub
git branch -a                                     # list both
git branch -v                                     # list branches with their last commit
git branch feature/login                          # create a branch, but stay where I am
git branch feature/login a1b2c3d                  # create a branch that starts at an old commit
git branch -m new-name                            # rename the branch I am on
git branch -m feature/login feature/user-login    # rename a specific branch
git branch -M main                                # force-rename my current branch to main
git branch -d feature/login                       # delete. SAFE: refuses if there is unmerged work.
git branch -D feature/login                       # FORCE delete. No safety check. You can lose work!
git branch --merged                               # branches already merged (safe to delete)
git branch --no-merged                            # branches with work not merged yet
```

### `git switch` - move between branches (modern way)

```bash
git switch development                    # move to this branch
git switch -c feature/payment-api         # create the branch AND move onto it
git switch -c hotfix/login-error main     # create the branch starting from main
git switch -                              # go back to the previous branch
git switch --detach a1b2c3d               # look at an old commit (detached HEAD)
```

### `git checkout` - the old way (you will still see it)

```bash
git checkout development         # same as: git switch development
git checkout -b feature/login    # same as: git switch -c feature/login
git checkout -- Dockerfile       # same as: git restore Dockerfile
git checkout a1b2c3d             # go to an old commit (detached HEAD)
```

> Use `switch` for branches and `restore` for files. It is less confusing.

### Detached HEAD (not scary)

It only means: "I am looking at an old commit, not at a branch."

```bash
git switch --detach a1b2c3d   # my files now look exactly like that old commit. I can look and test.
git switch -                  # done looking. Go back to my branch.
git switch -c rescue-branch   # I made commits here and want to keep them? Make a branch.
```

---

## 8. Remote: link to GitHub / GitLab

```bash
git remote                                                          # list remote names
git remote -v                                                       # show names and URLs
git remote add origin https://github.com/company/payment-api.git    # connect my project to this URL with the nickname origin
git remote set-url origin git@github.com:company/payment-api.git    # change the URL (for example from HTTPS to SSH)
git remote remove origin                                            # remove the link. Nothing is deleted on GitHub.
git remote show origin                                              # details: branches and which local branch matches which
git ls-remote origin                                                # list branches and tags on GitHub without downloading
git ls-remote --heads origin                                        # list only branches
```

`origin` is just a nickname. You can use any name.

---

## 9. Get updates: fetch and pull

### `git fetch` - only look (my files do NOT change)

```bash
git fetch origin                # download new info from GitHub. My files stay the same.
git fetch --all                 # same, for all remotes
git fetch --prune               # also clean names of branches already deleted on GitHub
git fetch origin development    # download only the development branch

git log --oneline HEAD..origin/development   # after fetch: commits on GitHub that I do not have
git diff HEAD origin/development             # after fetch: exact line changes from GitHub
```

### `git pull` - download AND update my files

`git pull` = `git fetch` + merge (or rebase).

```bash
git pull                              # download and join into my current branch
git pull origin development           # download origin/development and join it into my CURRENT branch
git pull --no-rebase origin main      # download + MERGE (this is the default, written clearly)
git pull --rebase                     # download + put MY commits on top of the new ones (straight history)
git pull --ff-only                    # update only if Git can simply move forward. Otherwise stop. Safest.
# fatal: Not possible to fast-forward, aborting.   <- histories are split. You must choose: merge or rebase.
```

| I want to... | Use |
|---|---|
| Only see what is new on GitHub | `git fetch` |
| Update my branch | `git pull` |
| Safe update of a shared branch | `git pull --ff-only` |

---

## 10. `git push` - Local repo to Remote repo

```bash
git push                                       # upload my current branch to its connected branch
git push origin development                    # upload my development branch to GitHub
git push -u origin feature/payment-api         # FIRST push of a new branch. -u connects it. Next time plain "git push" works.
git push --all origin                          # push ALL my local branches
git push origin v1.0.0                         # push one tag
git push origin --tags                         # push all tags
git push origin --delete feature/payment-api   # delete this branch on GitHub
git push --force-with-lease                    # overwrite GitHub ONLY if nobody pushed something I have not seen. Safer.
git push --force                               # overwrite GitHub no matter what. DANGEROUS.
```

After the push, open a **Pull Request** (GitHub) or **Merge Request** (GitLab). The team reviews and CI runs.

> Use force only on **your own** feature branch (after rebase or amend). **Never on main.**

---

## 11. `git merge` - bring another branch INTO my current branch

```bash
git switch development                 # stand on the branch that should RECEIVE the changes
git pull --ff-only origin development  # update it first
git merge feature/login                # bring feature/login into development
git merge --no-ff feature/login        # always make a merge commit, so history shows "feature merged here"
git merge --ff-only feature/login      # merge only if Git can simply move forward (no merge commit)
git merge --abort                      # cancel the merge, go back to before
git merge --continue                   # finish the merge after fixing conflicts
```

### Merge conflict = two people changed the same line

Git cannot choose, so it asks you. The file will look like this:

```text
<<<<<<< HEAD
image: payment-api:v1            <- MY version (current branch)
=======
image: payment-api:v2            <- THEIR version (branch being merged)
>>>>>>> feature/update-image
```

Steps to fix:

```bash
git status                  # which files have a conflict?
vim deployment.yaml         # open it, keep the correct final text, DELETE the 3 marker lines (<<<<<<<, =======, >>>>>>>)
git diff                    # check the fixed file
git add deployment.yaml     # tell Git: "this file is fixed"
git merge --continue        # finish the merge (or: git commit)
git merge --abort           # panic? cancel everything
```

If this happens during a rebase: use `git rebase --continue` or `git rebase --abort`.
Do not blindly pick "ours" or "theirs" for production config. Read both and keep the correct one.

---

## 12. `git rebase` - put my commits on top of the newest code

Picture: you take your commits, lift them up, and put them again after the newest commits from the team.

```bash
git fetch origin                  # download the newest info
git switch feature/login          # go to my branch
git rebase origin/development     # lift my commits and place them after the newest development commits
```

If there is a conflict:

```bash
git status                  # which file has the conflict?
git add Dockerfile          # after fixing the file, add it
git rebase --continue       # go to the next commit
git rebase --skip           # skip the commit that causes the conflict (only if you do not want it)
git rebase --abort          # cancel, go back to before
git push --force-with-lease # after a rebase the history changed, so push needs this (only on MY branch)
```

### Interactive rebase - clean my last commits

```bash
git rebase -i HEAD~4    # -i = interactive. HEAD~4 = last 4 commits. An editor opens.
```

Inside the editor, write one word at the start of each line:

```text
pick   1b2c3d4 wip           # pick   = keep this commit
squash a7f8e9d fix again     # squash = join into the commit above, and edit the combined message
fixup  d4c5b6a typo          # fixup  = join into the commit above, throw away this message
reword e1a2b3c done          # reword = keep the changes, change the message
drop   9f8e7d6 test          # drop   = delete this commit
```

| Situation | Use |
|---|---|
| Update my own private branch | rebase |
| Branch shared with others | merge |
| Not sure | merge (the safe one) |

> Rebase changes commit IDs. **Never rebase commits that others already have.**

---

## 13. `git cherry-pick` - copy ONE commit to another branch

Real use: the bug fix is on `development`, but production needs only that fix.

```bash
git log --oneline development     # find the commit ID of the fix
git switch main                   # go to the branch that needs the fix
git cherry-pick a1b2c3d           # copy that one commit here (it gets a new ID)
git cherry-pick a1b2c3d e4f5a6b   # copy two commits, in this order
git cherry-pick --continue        # after a conflict: fix the file, git add, then run this
git cherry-pick --abort           # cancel
```

---

## 14. Undo: pick the right command

| My problem | Use |
|---|---|
| Edited a file, want the old version back | `git restore file` |
| Ran `git add` on the wrong file | `git restore --staged file` |
| Last commit has a wrong message or missing file (not pushed) | `git commit --amend` |
| Undo a local commit (not pushed) | `git reset` |
| Undo a commit that is already pushed | `git revert` |
| Lost some commits | `git reflog` |
| Junk new files | `git clean` |

### `git reset` - move my branch back (only for commits NOT pushed)

```bash
git log --oneline -3          # example: 7be10d4 Add test file   <- I want to undo this one
git reset --soft HEAD~1       # remove the commit, keep changes in the parcel box (staged)
git reset --mixed HEAD~1      # remove the commit, keep changes as normal edits (this is the default)
git reset --hard HEAD~1       # remove the commit AND DELETE the changes. Dangerous!
git reset --hard a1b2c3d      # go back to this commit, delete everything after it
git reset HEAD Dockerfile     # take one file out of the parcel box (older way of: restore --staged)
```

`HEAD~1` = one commit back. `HEAD~3` = three commits back.

| Mode | Commit removed? | My changes |
|---|---|---|
| `--soft` | yes | kept, staged |
| `--mixed` | yes | kept, not staged |
| `--hard` | yes | **deleted** |

### `git revert` - undo a PUSHED commit safely

```bash
git revert a1b2c3d              # make a NEW commit that does the opposite. The old commit stays in history.
git revert HEAD                 # undo the latest commit
git revert --no-commit a1b2c3d  # prepare the undo, let me check it, commit later
git push                        # upload the revert commit
```

- `reset` **erases** history. Use it only for commits nobody else has.
- `revert` **adds** to history. Safe for shared branches.

---

## 15. `git stash` - hide unfinished work

**Stash** = put your unfinished changes in a drawer. Do something else. Take them back later.

**Situation:** you are editing `login.js` and `login.css` on `feature/login`. Not finished. Your manager says: "Production is down, fix now!" You cannot commit half work, and you cannot switch branch with it.

```bash
git status                                     # see the unfinished changes
git stash push -m "unfinished login feature"   # put the work in the drawer with a label. My folder is clean now.
git switch main                                # now I can switch freely
git switch -c hotfix/login-crash               # make a branch for the fix
# ... fix, git add, git commit, git push, deploy ...
git switch feature/login                       # go back to my branch
git stash list                                 # stash@{0}: On feature/login: unfinished login feature
git stash pop                                  # take the work out of the drawer and remove it from the drawer
```

### All stash commands

```bash
git stash                          # hide edited files, with a default message
git stash push -m "message"        # hide with my own label
git stash -u                       # also hide NEW (untracked) files. Without -u they stay in the folder.
git stash -a                       # also hide ignored files. Careful: build output too.
git stash list                     # show all stashes
git stash show                     # short summary of the latest stash
git stash show -p                  # exact line changes of the latest stash
git stash apply                    # bring back the latest stash, but KEEP a copy in the drawer
git stash apply stash@{1}          # bring back the second stash
git stash pop                      # bring back the latest stash and REMOVE it from the drawer
git stash pop stash@{1}            # bring back a specific one and remove it
git stash drop stash@{0}           # delete one stash
git stash clear                    # delete ALL stashes
git stash branch feature/recover-login stash@{0}   # make a new branch from that stash, apply it, then drop it
```

| Command | Brings work back | Keeps a copy in the drawer |
|---|---|---|
| `git stash pop` | yes | no |
| `git stash apply` | yes | yes |

> Stash is only temporary. Commit important work when it is ready.

---

## 16. Detective: who changed what

```bash
git blame Dockerfile            # who last changed each line, and in which commit
git blame -L 10,30 Dockerfile   # only lines 10 to 30
git show a1b2c3d                # open that commit and read WHY it changed

git grep "containerPort"        # search text in all tracked files (like Ctrl+F for the whole project)
git grep -n "image:"            # same, and show line numbers
git grep -i "password"          # ignore upper/lower case. Never share real secrets you find.
```

### `git bisect` - find the commit that broke the app

Git does a "guess the number" game with your commits. It finds the bad one fast.

```bash
git bisect start        # begin
git bisect bad          # the current version is broken
git bisect good v1.0.0  # this old version worked
# Git jumps to a commit in the middle. Test your app, then tell Git:
git bisect good         # this one works
git bisect bad          # this one is broken
# ... repeat. About 7 tests for 80 commits. Then Git says: "a1b2c3d is the first bad commit"
git bisect reset        # finished, go back to where I started
```

---

## 17. `git clean` - delete untracked files

```bash
git clean -n     # DRY RUN: only SHOW which files would be deleted. Always run this first.
git clean -fdn   # dry run for files and folders
git clean -f     # delete untracked files
git clean -fd    # delete untracked files AND folders
git clean -fdx   # also delete IGNORED files (.env, build output). Very dangerous!
```

> There is no trash bin. Deleted files are gone forever.

---

## 18. `.gitignore` - files Git must skip

Create a file named `.gitignore` in the main folder of your project:

```text
# Local environment values, never commit secrets
.env
.env.*

# Dependencies
node_modules/

# Build output
dist/
build/

# Logs
*.log

# Editor settings
.vscode/
```

```bash
git status                  # check that these files are now ignored
git check-ignore -v .env    # show which rule ignores .env and where that rule is written
git add .gitignore          # add the rules so the whole team gets them
```

`.gitignore` does **not** stop tracking a file that Git already tracks. Do this:

```bash
git rm --cached .env                                     # Git forgets .env, the file stays on my disk
git add .gitignore                                       # add the ignore rule
git commit -m "Stop tracking local environment file"     # save
```

---

## 19. Tags - give a release a name

A tag is a fixed name for one commit, like a sticker "v1.0.0".

```bash
git tag                                           # list tags
git tag v1.0.0                                    # simple tag on the current commit
git tag -a v1.0.0 -m "Production release 1.0.0"   # tag with a message, author and date (better)
git show v1.0.0                                   # see the tag and its commit
git push origin v1.0.0                            # upload one tag. Tags are NOT pushed automatically.
git push origin --tags                            # upload all tags
git tag -d v1.0.0                                 # delete the tag on my computer
git push origin --delete v1.0.0                   # delete the tag on GitHub
git describe --tags                               # nearest tag, like v1.0.0-5-ga1b2c3d (5 commits after v1.0.0)
```

The pipeline can deploy when it sees a new tag. If `v1.3.0` has a bug, deploy `v1.2.0` again to roll back.

---

## 20. Recover work and check the repo

```bash
git reflog                               # Git's diary: every move HEAD made on my computer
git reflog --date=local                  # same, with local date and time
git show a1b2c3d                         # look at the lost commit
git branch recovery/save-work a1b2c3d    # make a branch that points to it. The safe way to recover.
git reset --hard a1b2c3d                 # or jump back to it (run git status first)
```

> Reflog saves **commits** only. Edits you never committed cannot be recovered.

```bash
git fsck --full       # check that the repo is not broken (only for troubleshooting)
git ls-files          # list all files Git tracks
git ls-files '*.yaml' # list tracked .yaml files
git show-branch       # show how branches relate to each other
git help commit       # open the manual of any command
```

---

## 21. Real DevOps flows

### Flow 1: Feature work, start to finish

```bash
cd payment-api                                        # 1. go to the project
git status                                            # 2. any unfinished work?
git branch --show-current                             # 3. which branch am I on?
git fetch origin                                      # 4. download latest info (my files do not change)
git switch development                                # 5. go to the team branch
git pull --ff-only origin development                 # 6. update it from GitHub
git switch -c feature/update-payment-deployment       # 7. make my own branch
vim Dockerfile                                        # 8. edit the files
vim deployment.yaml
git status                                            # 9. what changed?
git diff                                              # 10. read my edits
git add Dockerfile deployment.yaml                    # 11. put them in the parcel box
git diff --staged                                     # 12. check what will be saved
git commit -m "Update payment deployment image"       # 13. save on my computer
git fetch origin                                      # 14. any news from the team?
git rebase origin/development                         # 15. put my commits on top of the latest
git push -u origin feature/update-payment-deployment  # 16. upload. Then open a Pull Request.
# ... review, checks, merge on GitHub ...
git switch development                                # 17. back to the team branch
git pull --ff-only origin development                 # 18. get the merged code
git branch -d feature/update-payment-deployment       # 19. delete my local branch
git push origin --delete feature/update-payment-deployment   # 20. delete it on GitHub
git fetch --prune                                     # 21. clean old remote branch names
```

### Flow 2: Production bug while I am busy

```bash
git stash push -u -m "wip healthcheck"      # hide my unfinished work (also new files)
git switch main                             # go to the production code
git pull --ff-only origin main              # get the latest
git switch -c hotfix/db-timeout             # branch for the fix
git add config.yaml                         # put the fixed file in the parcel box
git commit -m "Fix database timeout to 30s" # save the fix
git push -u origin hotfix/db-timeout        # upload, then open PR, merge, deploy
git switch development                      # now copy the fix to development too
git cherry-pick 9c8d7e6                     # copy only that commit (ID from git log on main)
git switch feature/healthcheck              # back to my own work
git stash pop                               # bring my hidden work back
```

### Flow 3: A bad change was pushed to main

```bash
git switch main                     # the shared branch
git pull --ff-only origin main      # get the latest history
git log --oneline -5                # find the bad commit
git show a1b2c3d                    # read it before undoing
git revert a1b2c3d                  # NEW commit that undoes it
git push origin main                # upload the revert. The pipeline deploys the fix.
```

> Do **not** use `reset --hard` + force push for this. It rewrites shared history.

### Flow 4: I committed `.env` by mistake

```bash
git rm --cached .env                 # stop tracking it, keep the file on my disk
echo ".env" >> .gitignore            # never add it again
git add .gitignore                   # add the new rule
git commit -m "Stop tracking .env"   # save
git push                             # upload
# IMPORTANT: the password is still in old commits. CHANGE THE PASSWORD NOW.
```

### Flow 5: Before any risky command

```bash
git status                                              # do I have local work?
git log --oneline -5                                    # check recent commits
git stash push -u -m "backup before risky operation"    # optional backup of edited + new files
```

---

## 22. How teams use branches

| Style | How it works | Good for |
|---|---|---|
| GitHub Flow | `main` is always ready to deploy. One branch per task, Pull Request, merge, deploy. | Most web apps |
| Git Flow | `main` (releases), `development` (new work), `feature/*`, `release/*`, `hotfix/*` | Versioned software with a testing phase |
| Trunk-based | Everyone merges into `main` every day with small changes and automatic tests | Teams with strong CI/CD |

| Merge button on a Pull Request | Result |
|---|---|
| Merge commit | Keeps all commits and adds one merge commit |
| Squash and merge | All your commits become 1 commit on main |
| Rebase and merge | Commits go on main in a straight line |

Good branch names: `feature/login-page`, `bugfix/memory-leak`, `hotfix/prod-crash`.

---

## 23. Quick finder: "I want to..."

| I want to... | Command |
|---|---|
| See what is going on | `git status` / `git status -s` |
| See my current branch | `git branch --show-current` |
| See edits not yet added | `git diff` |
| See what my next commit has | `git diff --staged` |
| See what the last commit changed | `git diff HEAD~1 HEAD` |
| Compare two commits | `git diff <id1> <id2>` |
| Compare two branches | `git diff main development` |
| Add one file | `git add file` |
| Add all changes in this folder | `git add .` |
| Add all changes in the project | `git add -A` |
| Save on my computer | `git commit -m "message"` |
| Fix my last commit | `git commit --amend` |
| Upload a new branch | `git push -u origin branch` |
| Upload commits | `git push` |
| Download only (look) | `git fetch origin` |
| Download and update my files | `git pull --ff-only` |
| New branch and move onto it | `git switch -c branch` |
| Join a branch into the current one | `git merge branch` |
| Hide unfinished work | `git stash push -m "msg"` |
| Bring it back and remove from drawer | `git stash pop` |
| Bring it back and keep in drawer | `git stash apply` |
| Copy one commit to another branch | `git cherry-pick <id>` |
| Throw away file edits | `git restore file` |
| Unstage a file | `git restore --staged file` |
| Undo a local commit, keep changes | `git reset --soft HEAD~1` |
| Undo a pushed commit | `git revert <id>` |
| Find lost commits | `git reflog` |
| Find who changed a line | `git blame file` |
| Search text in the project | `git grep "text"` |
| Find the commit that broke things | `git bisect` |
| Preview junk file deletion | `git clean -n` |
| Mark a release | `git tag -a v1.0.0 -m "msg"` |

---

## 24. Dangerous commands: be careful

| Command | Why it is dangerous |
|---|---|
| `git reset --hard` | Deletes local changes and moves the branch back |
| `git clean -fd` | Deletes untracked files and folders. No undo. |
| `git clean -fdx` | Also deletes ignored files like `.env` and build output |
| `git push --force` | Can replace GitHub history and delete teammates' commits |
| `git branch -D name` | Deletes a branch even with unmerged commits |
| `git stash clear` | Deletes every stash |
| `git rebase` | Changes commit IDs. Never on shared commits. |
| `git commit --amend` | Changes the last commit's ID. Never after pushing. |
| `git restore file` | Throws away edits with no undo |

---

## 25. Final rules

1. Run `git status` before every important command.
2. Never work directly on `main`. Always use a branch.
3. Never amend, reset, rebase or force push commits that other people already have.
4. Preview first: `git diff`, `git clean -n`.
5. Practice `reset`, `rebase` and `reflog` in a test repo, not in a real project.
6. If a secret was committed, remove it **and** change it.

**Best daily flow:**

```text
status -> diff -> add -> diff --staged -> commit -> push
```
