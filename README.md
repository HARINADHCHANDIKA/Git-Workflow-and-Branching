# Git Workflow + Branching Assignment

## Objective

Learn Git branching, pull requests, merge conflicts, and rebasing.

---

## Steps Performed

### 1. Created Repository

Initialized a GitHub repository and pushed the first commit.

---

### 2. Created Feature Branch

Created feature/login-page.

Added login.html

Committed changes.

---

### 3. Pull Request

Opened a Pull Request.

Merged into main.

---

### 4. Merge Conflict

Created another feature branch.

Modified the same README file in both branches.

Git reported a merge conflict.

Resolved it manually.

---

### 5. Rebase

Created feature/navbar.

Updated main.

Rebased feature/navbar onto main.

Resolved conflicts (if any).

Force pushed the rebased branch.

---

## What Changed During Rebase?

Before rebase:

main
A → B → C

feature
A → B → D

After rebase:

main
A → B → C → D

The feature branch history was replayed on top of the latest main branch, resulting in a clean and linear commit history.

---

## What I Learned

- Creating branches
- Making meaningful commits
- Opening Pull Requests
- Resolving merge conflicts
- Using Git Rebase
- Understanding linear Git history
- Following a real-world Git workflow
