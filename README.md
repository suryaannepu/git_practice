# git_practice 
# 🚀 Industry-Level Git & GitHub Commands Practice

## 📌 Objective

This repository demonstrates industry-level Git and GitHub commands starting from an empty repository to advanced collaboration workflows.

Each command includes:
- Syntax
- Purpose
- Explanation
- Practical usage context

---

# 🧩 1. Git Configuration Commands

## 🔹 git config --global user.name
**Syntax:**
git config --global user.name "Your Name"

**Purpose:** Sets your global username for commits.

**Explanation:** Every commit will contain this name as the author identity.

---

## 🔹 git config --global user.email
**Syntax:**
git config --global user.email "your@email.com"

**Purpose:** Sets your global email for commits.

**Explanation:** This email links your commits with your GitHub account.

---

## 🔹 git config --list
**Syntax:**
git config --list

**Purpose:** Displays all configured Git settings.

---

## 🔹 git config --unset
**Syntax:**
git config --global --unset user.name

**Purpose:** Removes a configuration value.

---

# 🏗 2. Repository Setup Commands

## 🔹 git init
**Syntax:**
git init

**Purpose:** Initializes a new Git repository.

**Explanation:** Creates a hidden `.git` folder to track changes.

---

## 🔹 git clone
**Syntax:**
git clone <repository-url>

**Purpose:** Copies a remote repository to local machine.

---

## 🔹 git clone --branch
**Syntax:**
git clone --branch <branch-name> <repository-url>

**Purpose:** Clones a specific branch only.

---

## 🔹 git clone --depth
**Syntax:**
git clone --depth 1 <repository-url>

**Purpose:** Creates a shallow clone with limited history.

---

# 🔍 3. Repository Status & Inspection

## 🔹 git status
git status

Shows current file states.

---

## 🔹 git log
git log

Displays full commit history.

---

## 🔹 git log --oneline
git log --oneline

Shows compact commit history.

---

## 🔹 git log --graph
git log --graph --oneline --all

Displays branch structure visually.

---

## 🔹 git show
git show <commit-id>

Shows details of a specific commit.

---

## 🔹 git diff
git diff

Shows unstaged changes.

---

## 🔹 git diff --staged
git diff --staged

Shows staged changes.

---

## 🔹 git blame
git blame <file-name>

Shows who modified each line.

---

## 🔹 git reflog
git reflog

Shows HEAD history movements.

---

## 🔹 git shortlog
git shortlog

Shows commit summary by author.

---

# 📂 4. File Tracking Commands

## 🔹 git add
git add <file-name>

Stages a file.

---

## 🔹 git add .
git add .

Stages all changes.

---

## 🔹 git add -p
git add -p

Stages changes interactively.

---

## 🔹 git restore
git restore <file-name>

Discards working directory changes.

---

## 🔹 git restore --staged
git restore --staged <file-name>

Unstages a file.

---

## 🔹 git rm
git rm <file-name>

Removes a file from repository.

---

## 🔹 git mv
git mv old-name new-name

Renames a file.

---

# 📝 5. Commit Commands

## 🔹 git commit
git commit

Opens editor to write commit message.

---

## 🔹 git commit -m
git commit -m "Commit message"

Commits directly with message.

---

## 🔹 git commit --amend
git commit --amend

Edits last commit.

---

## 🔹 git commit --no-edit
git commit --amend --no-edit

Amends without changing commit message.

---

# 🌿 6. Branch Management Commands

## 🔹 git branch
git branch

Lists branches.

---

## 🔹 git branch -a
git branch -a

Lists local and remote branches.

---

## 🔹 git branch -d
git branch -d <branch-name>

Deletes branch safely.

---

## 🔹 git branch -D
git branch -D <branch-name>

Force deletes branch.

---

## 🔹 git checkout
git checkout <branch-name>

Switches branch.

---

## 🔹 git checkout -b
git checkout -b <branch-name>

Creates and switches branch.

---

## 🔹 git switch
git switch <branch-name>

Modern way to switch branch.

---

## 🔹 git switch -c
git switch -c <branch-name>

Creates and switches branch.

---

# 🔀 7. Merge & Integration Commands

## 🔹 git merge
git merge <branch-name>

Merges specified branch into current branch.

---

## 🔹 git merge --no-ff
git merge --no-ff <branch-name>

Creates a merge commit even if fast-forward is possible.

---

# 🌍 8. Remote Repository Commands

## 🔹 git remote
git remote

Lists remote connections.

---

## 🔹 git remote -v
git remote -v

Shows remote URLs.

---

## 🔹 git remote add
git remote add origin <repository-url>

Adds remote repository.

---

## 🔹 git remote remove
git remote remove origin

Removes remote repository.

---

## 🔹 git fetch
git fetch

Downloads changes without merging.

---

## 🔹 git fetch --all
git fetch --all

Fetches from all remotes.

---

## 🔹 git pull
git pull origin main

Fetches and merges changes.

---

## 🔹 git pull --rebase
git pull --rebase origin main

Fetches and rebases changes.

---

## 🔹 git push
git push

Pushes changes to remote.

---

## 🔹 git push -u origin branch-name
git push -u origin branch-name

Pushes branch and sets upstream.

---

## 🔹 git push --force
git push --force

Force pushes changes (use carefully).

---

# 📦 9. Stash Commands

## 🔹 git stash
git stash

Temporarily saves changes.

---

## 🔹 git stash list
git stash list

Lists stashed changes.

---

## 🔹 git stash pop
git stash pop

Applies and removes latest stash.

---

## 🔹 git stash apply
git stash apply

Applies stash without removing it.

---

## 🔹 git stash drop
git stash drop

Deletes specific stash.

---

## 🔹 git stash clear
git stash clear

Deletes all stashes.

---

# 🔄 10. Reset & Undo Commands

## 🔹 git reset
git reset HEAD~1

Moves HEAD back one commit.

---

## 🔹 git reset --soft
git reset --soft HEAD~1

Keeps changes staged.

---

## 🔹 git reset --mixed
git reset --mixed HEAD~1

Keeps changes unstaged.

---

## 🔹 git reset --hard
git reset --hard HEAD~1

Deletes changes completely.

---

## 🔹 git revert
git revert <commit-id>

Creates new commit that undoes changes.

---

## 🔹 git clean -f
git clean -f

Removes untracked files.

---

## 🔹 git clean -fd
git clean -fd

Removes untracked files and directories.

---

# 🔁 11. Rebasing Commands

## 🔹 git rebase
git rebase main

Reapplies commits on top of another branch.

---

## 🔹 git rebase -i
git rebase -i HEAD~3

Interactive rebase.

---

## 🔹 git rebase --continue
git rebase --continue

Continues rebase after conflict.

---

## 🔹 git rebase --abort
git rebase --abort

Cancels rebase process.

---

# 🍒 12. Cherry Pick & Patch Commands

## 🔹 git cherry-pick
git cherry-pick <commit-id>

Applies specific commit to current branch.

---

## 🔹 git format-patch
git format-patch HEAD~1

Creates patch file.

---

## 🔹 git apply
git apply patchfile.patch

Applies patch manually.

---

## 🔹 git am
git am patchfile.patch

Applies patch with commit metadata.

---

# 🏷 13. Tagging Commands

## 🔹 git tag
git tag

Lists tags.

---

## 🔹 git tag -a
git tag -a v1.0 -m "Version 1.0"

Creates annotated tag.

---

## 🔹 git tag -d
git tag -d v1.0

Deletes tag.

---

## 🔹 git push origin --tags
git push origin --tags

Pushes tags to remote.

---

# 📦 14. Submodule Commands

## 🔹 git submodule add
git submodule add <repository-url>

Adds another repository inside project.

---

## 🔹 git submodule init
git submodule init

Initializes submodule.

---

## 🔹 git submodule update
git submodule update

Updates submodule content.

---

# 🐞 15. Debugging Commands

## 🔹 git bisect
git bisect start

Binary search for problematic commit.

---

## 🔹 git bisect good
git bisect good <commit-id>

Marks commit as good.

---

## 🔹 git bisect bad
git bisect bad

Marks commit as bad.

---

# 🌐 GitHub Workflow Features

- Create repository  
- Add README  
- Add .gitignore  
- Create issue  
- Assign issue  
- Create branch  
- Push branch  
- Create pull request  
- Review pull request  
- Merge pull request  
- Resolve merge conflict  
- Close issue  
- Add labels  
- Add collaborators  

---

# ✅ Final Submission Commands

git add git_industry_commands.md  
git commit -m "Added industry level Git commands practice"  
git push  

---

# 🎯 Conclusion

This document covers complete Git and GitHub industry workflow from initialization to advanced debugging and collaboration.

Mastering these commands ensures professional-level version control and team collaboration skills.