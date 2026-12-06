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


## Instructor preparation and lesson delivery

**Suggested duration:** 100 minutes. **Safety rule:** perform reset and discard exercises only in a disposable practice repository. Never demonstrate destructive commands on a learner's real project.

**Teach the decision process first**
Before undoing anything, ask:
1. Is the change committed?
2. Is it staged?
3. Is it already pushed or shared?
4. Must the change be discarded, kept for later, or reversed with a new commit?

The answer determines the appropriate command.

**Demonstration A — restore an unstaged file edit**
Start with a committed README:
```bash
echo "Temporary line" >> README.md
git status
git diff
git restore README.md
git status
```
Explain that `git restore README.md` discards the unstaged working-tree modification and restores the file from the index. If the file had staged content, restore without a source restores the working tree from the staged version, not necessarily from the last commit.

**Demonstration B — unstage but keep edits**
```bash
echo "Keep this line" >> README.md
git add README.md
git status
git restore --staged README.md
git status
git diff
```
Expected: the file is no longer staged, but its edit remains in the working tree. Explain that `--staged` changes the index; it does not discard the working-tree content.

**Demonstration C — reset modes**
Explain before running:
- `--soft`: move the current branch reference; keep index and working tree content.
- `--mixed`: move the branch reference and reset the index; keep working-tree content.
- `--hard`: move the branch reference and reset both index and working tree. Uncommitted changes can be lost.

In a disposable repository with at least two commits:
```bash
git log --oneline -3
git reset --soft HEAD~1
git status
```
Expected: the latest commit is no longer at the branch tip, and its changes are staged. Explain that this rewrites the local branch history. Do not use this casually on commits others may already have pulled.

**Demonstration D — revert a commit**
Use a commit ID from `git log --oneline`:
```bash
git log --oneline
git revert COMMIT_ID
git log --oneline -3
```
Replace `COMMIT_ID` with the actual identifier. Expected: Git creates a new commit that reverses the selected commit's changes. It preserves the earlier commit in history. If conflicts occur, resolve them as in Lesson 4.

**Demonstration E — stash**
```bash
echo "Unfinished work" >> README.md
git stash push -m "work in progress"
git status
git stash list
git stash show -p
git stash apply
git status
```
Explain that stash temporarily stores tracked working changes and restores the working tree to a clean state. By default, untracked files are not included; `git stash -u` includes untracked files. `apply` keeps the stash entry; `pop` applies and removes it if successful. Stash is not a substitute for commits or backups.

**Demonstration F — tags**
```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git show v1.0.0
git tag
```
Explain that an annotated tag labels a specific commit. It does not publish a release by itself. Pushing the tag requires a remote and permission.

**Troubleshooting and safe practice**
- If `git revert` opens an editor, enter/save the commit message and close the editor.
- If `git stash pop` causes conflicts, resolve files, stage the resolutions, and inspect the stash list; do not assume the stash was removed.
- If a reset appears to remove a commit, stop making changes and inspect `git reflog`; recovery may be possible, but it is not guaranteed indefinitely.
- Never run `git reset --hard` without understanding exactly what will be discarded.

**Assessment**
Give learners four scenarios: discard an unstaged edit; unstage but keep an edit; reverse a shared commit; temporarily put aside unfinished work. They must choose and justify the command before executing it.