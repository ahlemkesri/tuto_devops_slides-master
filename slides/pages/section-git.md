---
layout: section
---

# Git Basics

---
layout: two-cols-header
---

# Git — Introduction

::left::

## What is Git?

- **Decentralized** version control system
- **Free and open source** (GPL license)
- Created by **Linus Torvalds** in 2005
- Developed for the **Linux kernel**
  - One of the largest repositories in the world
  - Thousands of contributors
  - Millions of lines of code

::right::

## Why Git?

- Fast and efficient
- Works offline (distributed)
- Strong support for branching
- Data integrity (cryptographic hashing)
- Widely adopted in the industry

---
layout: two-cols-header
---

# Git — Core Concepts

::left::

## Repository Structure

- **Repository (repo)**: The complete project history
- **Working directory**: Current files you're editing
- **Staging area (index)**: Changes ready to commit

## Objects

- **Blob**: File contents
- **Tree**: Directory structure
- **Commit**: Snapshot of the repository
- **Tag**: Named reference to a commit

::right::

## References

- **SHA-1**: Unique identifier for each commit (40-character hash)
- **HEAD**: Pointer to current commit
- **Branch**: Movable pointer to a commit
  - `main` / `master`: Default branch
  - Feature branches, release branches, hotfix branches
- **Remote**: Reference to a remote repository
  - `origin`: Default remote name

---
layout: section
---

# Git Exercises

**Objectives**:
1. Understand basic Git commands
2. Learn the differences between merge and rebase
3. Build practical skills with hands-on exercises

---
layout: two-cols-header
---

# Exercise 1: Initialize a Repository

::left::

## Objective
Create a new Git repository and understand its structure

## Commands

```sh
# Create a new directory for your project
mkdir my-git-project
cd my-git-project

# Initialize a Git repository
git init
```

::right::

## Observations

- What files/directories were created?
- Use `ls -la` to see the `.git` directory
- Explore `.git` contents with `find .git`

---
layout: two-cols-header
---

# Exercise 2: Stage Changes

::left::

## Objective
Learn how to add files to the staging area

## Commands

```sh
# Create a new file
echo "# My Project" > README.md

# Check repository status
git status

# Add file to staging area
git add README.md

# Check status again
git status
```

::right::

## Observations

- What does "untracked files" mean?
- What changed after `git add`?
- Try creating another file and use `git add .` to add all files

---
layout: two-cols-header
---

# Exercise 3: Create Commits

::left::

## Objective
Save changes to the repository history

## Commands

```sh
# Commit staged changes
git commit -m "Initial commit: Add README"

# Check the commit log
git log

# Create and commit more changes
echo "## Description" >> README.md
git add README.md
git commit -m "Add description section"

# View log in compact form
git log --oneline
```

::right::

## Observations

- What information does `git log` show?
- What is the commit hash (SHA-1)?
- Who is the author? How is the timestamp formatted?

---
layout: two-cols-header
---

# Exercise 4: View History

::left::

## Objective
Navigate and understand repository history

## Commands

```sh
# View detailed log
git log --all --decorate --oneline --graph

# View changes in last commit
git show HEAD

# View changes in a specific file
git log README.md

# Show differences between commits
git diff HEAD~1 HEAD
```

::right::

## Observations

- What does the `--graph` option show?
- What does `HEAD~1` refer to?
- How can you see what changed in each commit?

---
layout: two-cols-header
---

# Exercise 5: Work with Branches

::left::

## Objective
Create and manage branches

## Commands

```sh
# List branches
git branch

# Create a new branch
git branch feature/add-content

# List branches again
git branch

# Switch to the new branch
git checkout feature/add-content

# Or create and switch in one command
git checkout -b feature/add-footer
```

::right::

## Observations

- Which branch are you currently on? (Look for `*`)
- What does `git status` show about your current branch?
- Create a file on this branch and commit it

---
layout: two-cols-header
---

# Exercise 6: Switch Branches

::left::

## Objective
Navigate between branches and understand working directory changes

## Commands

```sh
# Create a file on feature branch
echo "Footer content" > footer.txt
git add footer.txt
git commit -m "Add footer"
# Switch back to main
git checkout main
# Check if footer.txt exists
ls -la
# Switch back to feature branch
git checkout feature/add-footer
# Check again
ls -la
```

::right::

## Observations

- Does `footer.txt` exist on the `main` branch?
- What happens to your working directory when you switch branches?
- Try editing a file without committing, then switch branches. What happens?

---
layout: two-cols-header
---

# Exercise 7: Merge Branches

::left::

## Objective
Integrate changes from one branch into another

## Commands

```sh
# Make sure you're on main branch
git checkout main

# Merge the feature branch
git merge feature/add-footer

# View the log
git log --oneline --graph

# Delete the merged branch
git branch -d feature/add-footer
```

::right::

## Observations

- What type of merge occurred? (fast-forward or merge commit)
- How does the commit graph look?
- What happens when you try to delete an unmerged branch?

---
layout: two-cols-header
---

# Exercise 8: Rebase Branches

::left::

## Objective
Understand rebasing and compare it with merging

## Commands

```sh
# Create a new branch from main
git checkout -b feature/rebase-example
# Add a commit on the feature branch
echo "Feature work" > feature.txt
git add feature.txt
git commit -m "Add feature work"
# Switch to main and add a commit
git checkout main
echo "Main work" >> README.md
git add README.md
git commit -m "Update README on main"
# Switch back to feature branch
git checkout feature/rebase-example
# Rebase onto main
git rebase main
```

::right::

## Observations

- How does the commit history look after rebase?
- Compare this with the merge from Exercise 7
- What does "rebase" actually do to your commits?

**Note**: Run `git log --oneline --graph --all` to visualize the difference

---

# Exercise 9: Merge vs Rebase Comparison

## Objective
Understand when to use merge vs rebase

## Setup & Commands

```sh
# View the history after merge (from Exercise 7)
git log --oneline --graph feature/add-content main

# View the history after rebase (from Exercise 8)
git log --oneline --graph feature/rebase-example main
```

---
layout: two-cols-header
---

# Exercise 9: Merge vs Rebase Comparison

::left::

## Key Differences

| Merge | Rebase |
|-------|--------|
| Creates a merge commit | Rewrites commit history |
| Preserves exact history | Creates linear history |
| Shows when branches diverged | Cleaner, easier to follow |
| Safer for shared branches | **Never rebase shared commits!** |

::right::

## When to Use

- **Merge**: For integrating completed features into main
- **Rebase**: For cleaning up local branch before pushing

---
layout: two-cols-header
---

# Exercise 10: Get Help

::left::

## Objective
Learn how to get help with Git commands

## Commands

```sh
# Get general help
git help

# Get help for a specific command
git help commit

# Quick help (short form)
git commit --help

# Even shorter help
git commit -h

# Search for commands
git help -a | grep branch
```

::right::

## Observations

- How is the help documentation structured?
- What are the common options for most commands?
- Try getting help for: `log`, `rebase`, `merge`

---

# Git Best Practices — Key Takeaways

After these exercises, remember:

1. **Commit often** with meaningful messages
2. **Pull before push** to avoid conflicts
3. **Use branches** for new features or experiments
4. **Rebase carefully** — never rebase shared commits
5. **Merge** for integrating features into main branch
6. **Use `.gitignore`** to exclude build artifacts and dependencies
7. **Review changes** with `git diff` before committing
8. **Use `git help`** when in doubt

**Modern Git**: Recent Git versions introduce `git switch` (for switching branches) and `git restore` (for restoring files) as alternatives to `git checkout`. While we use `git checkout` in these exercises (most common in existing projects), feel free to explore these newer commands!

---
layout: section
---

# Advanced Git Topics

---
layout: two-cols-header
---

# Exercise 11: Interactive Rebase (`git rebase -i`)

::left::

## Objective
Edit, reorder, squash, or remove commits using interactive rebase.

## Commands

```sh
# Start an interactive rebase for the last 3 commits
git rebase -i HEAD~3
```

- In the editor, change `pick` to `squash` or `edit` as needed.
- Save and follow instructions.

::right::

## Observations

- What options are available in the interactive editor?
- Try squashing two commits together.
- How does the commit history change?

---
layout: two-cols-header
---

# Exercise 12: Cherry-Pick Commits (`git cherry-pick`)

::left::

## Objective
Apply a specific commit from one branch onto another.

## Commands

```sh
# Find a commit hash to cherry-pick
git log --oneline

# Switch to target branch
git checkout main

# Cherry-pick the commit
git cherry-pick <commit-hash>
```

::right::

## Observations

- What happens if there are conflicts?
- How does cherry-pick differ from merge or rebase?
- Try cherry-picking multiple commits.

---
layout: two-cols-header
---

# Exercise 13: Stash Changes (`git stash`)

::left::

## Objective
Save and restore uncommitted changes.

## Commands

```sh
# Make changes to a file
echo "Temporary change" >> README.md

# Stash the changes
git stash

# List stashes
git stash list

# Apply the latest stash
git stash apply
```

::right::

## Observations

- What happens to your working directory after stashing?
- Can you stash multiple times?
- Try dropping or popping a stash.

---
layout: two-cols-header
---

# Exercise 14: Bisect (`git bisect`)

::left::

## Objective
Find the commit that introduced a bug using binary search.

## Commands

```sh
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good <commit-hash>

# Follow instructions to test and mark commits
git bisect good/bad

# End bisect
git bisect reset
```

::right::

## Observations

- How does bisect choose commits to test?
- How many steps does it take to find the culprit?
- Try automating with a test script.

---
layout: two-cols-header
---

# Exercise 15: Submodules (`git submodule`)

::left::

## Objective
Add and manage external repositories as submodules.

## Commands

```sh
# Add a submodule
git submodule add https://github.com/example/repo.git external/repo

# Initialize and update submodules
git submodule init
git submodule update

# List submodules
git submodule status
```

::right::

## Observations

- Where are submodule references stored?
- How do you update submodules?
- Try cloning a repo with submodules.

---
layout: two-cols-header
---

# Exercise 16: Reset vs Revert

::left::

## Objective
Understand the difference between undoing commits with `reset` and `revert`.

## Commands

```sh
# Soft reset (keeps changes staged)
git reset --soft HEAD~1

# Hard reset (discards changes)
git reset --hard HEAD~1

# Revert a commit (creates a new commit)
git revert <commit-hash>
```

::right::

## Observations

- What happens to your working directory after each command?
- When should you use revert instead of reset?
- Try reverting a merge commit.

---
layout: two-cols-header
---

# Exercise 17: Worktrees (`git worktree`)

::left::

## Objective
Work with multiple branches in separate directories.

## Commands

```sh
# Create a new worktree for a branch
git worktree add ../feature-worktree feature/add-content

# List worktrees
git worktree list

# Remove a worktree
git worktree remove ../feature-worktree
```

::right::

## Observations

- How does a worktree differ from a clone?
- What use cases are ideal for worktrees?
- Try making changes in both worktrees.

