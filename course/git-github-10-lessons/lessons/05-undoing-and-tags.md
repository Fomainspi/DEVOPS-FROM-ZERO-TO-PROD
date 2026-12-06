# LESSON 5 — UNDOING CHANGES, STASHING, AND TAGS
## Recover carefully without losing valuable work

**Course:** Git & GitHub — From Version Control Fundamentals to Professional Team Collaboration  
**Trainer:** William Foma  
**Training provider:** Foundation of Mastering Automation (FOMA)  
**Website:** https://foma.life

> **FOMA learning principle:** Understand the concept, see the demonstration, execute the commands, solve the problem, and explain the result.

## Learning objectives
- Understand the core concepts in this lesson
- Execute the relevant Git or GitHub workflow
- Interpret command output and troubleshoot common errors
- Complete the practical lab and assignment

![Lesson 5 visual illustration](../illustrations/lesson-05.svg)

## 5.1 Inspect before undoing
Before undoing anything, inspect the state:
```bash
git status
git diff
git diff --staged
git log --oneline -5
```
Different commands affect different states. Choosing the wrong one can discard work or rewrite shared history.

## 5.2 Discard unstaged edits with restore
`git restore FILE` replaces working-tree content with the staged version (or committed version if nothing is staged). This discards unstaged edits:
```bash
git restore README.md
```
To unstage a file while keeping its working-tree edits:
```bash
git restore --staged README.md
```
Restoring can permanently discard uncommitted changes.

## 5.3 Understand reset
`git reset` moves the current branch reference and can update the index and working tree depending on mode.
- `--soft`: move HEAD; keep changes staged.
- `--mixed` (default): move HEAD; keep changes in working tree, unstaged.
- `--hard`: move HEAD and overwrite index and working tree. This can destroy local work.

Practice only in a disposable repository:
```bash
git reset --soft HEAD~1
git status
```
This removes the last commit from the branch tip but keeps its changes staged. Do not casually reset commits teammates may have pulled.

## 5.4 Use revert for shared history
`git revert COMMIT` creates a new commit that reverses an earlier commit, preserving existing history. It is generally safer for undoing changes already shared.
```bash
git log --oneline
git revert <commit-id>
```
Replace the placeholder with a real commit ID.

## 5.5 Temporarily save work with stash
```bash
git stash push -m "work in progress: contact page"
git stash list
git stash show -p
git stash apply
```
`apply` restores but keeps the stash. `pop` restores and removes it if successful. Stash is not permanent backup.

## 5.6 Tags
Tags label specific commits, often releases:
```bash
git tag
git tag -a v1.0.0 -m "Release version 1.0.0"
git show v1.0.0
git push origin v1.0.0
```
Annotated tags store metadata and a message.

## Instructor demonstration
Use a disposable repository. Before each destructive example, inspect status and identify what is at risk. Contrast reset with revert for shared history.

## Hands-on lab
Create three commits. Make an unstaged edit and restore it. Stage another edit and unstage it while keeping the edit. Stash a third change, then apply it. Create an annotated `v1.0.0` tag.
**Expected result:** learners can explain what was discarded, retained, or recorded.

## Common mistakes
- `reset --hard` without checking status: may discard staged and unstaged work.
- Resetting shared history: coordinate; prefer revert for public changes.
- Treating stash as permanent storage: commit important work.
- Tagging the wrong commit: inspect `git show`.

## Knowledge check
1. Which command creates a new undo commit? **`git revert`.**
2. Which reset mode keeps changes staged? **`--soft`.**
3. Which command shelves unfinished work? **`git stash`.**

## Assignment
Demonstrate restore, reset --soft, revert, stash, and an annotated tag in a disposable repository. Explain the effect of each on HEAD, index, working tree, and history.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life
