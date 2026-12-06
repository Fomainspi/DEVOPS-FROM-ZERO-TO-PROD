# LESSON 4 — BRANCHING AND MERGING
## Develop features independently and integrate changes safely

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

![Lesson 4 visual illustration](../illustrations/lesson-04.svg)

## 4.1 Why branches?
A branch is a movable reference to a commit. Branches let developers work on a feature or fix without immediately changing the main development line. A common convention is to keep `main` releasable and use short-lived branches for tasks.

## 4.2 Inspect and create branches
```bash
git branch
git branch --show-current
git switch -c feature/add-about-page
```
`git switch -c` creates and switches to a branch. To switch to an existing branch, use `git switch main`. Older tutorials may use `git checkout`; `switch` is clearer for branch navigation.

## 4.3 Make a change and commit it
```bash
echo "About our project" > about.md
git add about.md
git commit -m "feat: add about page"
git log --oneline --decorate --all
```
The new commit belongs to the feature branch; `main` has not moved.

## 4.4 Merge a branch
Switch to the branch that should receive the work, then merge:
```bash
git switch main
git merge feature/add-about-page
git log --oneline --graph --decorate --all
```
A **fast-forward** merge is possible when the receiving branch has no divergent commits. Otherwise Git may create a merge commit joining histories.

## 4.5 Understand merge conflicts
A conflict happens when Git cannot automatically combine changes, often because the same lines were edited differently. Git pauses and marks conflicted files.

A conflicted file may contain:
```text
<<<<<<< HEAD
Main branch version
=======
Feature branch version
>>>>>>> feature/change-readme
```
These markers are not final content. Edit the file to the intended result, remove all markers, then:
```bash
git status
git add README.md
git commit
```
For a merge in progress, `git merge --abort` attempts to return to the pre-merge state.

## Instructor demonstration
Draw two development lines. Demonstrate a feature branch, fast-forward merge, then a deliberate same-line conflict. Explain why Git cannot safely choose a version.

## Hands-on lab
1. Create a repository and commit a README.
2. Create `feature/contact-page`.
3. Add `contact.md` and commit.
4. Switch to `main` and merge.
5. Inspect `git log --oneline --graph --all`.
6. In a second exercise, create and resolve a same-line conflict.

**Expected result:** the feature is integrated and the conflict is resolved.

## Common mistakes
- Merging from the wrong branch: check `git branch --show-current`.
- Forgetting to stage a resolution: run `git add` after editing.
- Leaving conflict markers: search for `<<<<<<<`, `=======`, and `>>>>>>>`.
- Deleting a branch before verifying the merge: inspect history first.

## Knowledge check
1. Does creating a branch duplicate the whole directory? **No.**
2. Which branch receives a merge? **The currently checked-out branch.**
3. What follows editing a conflicted file? **Stage the resolution and complete the merge.**

## Assignment
Create a feature branch, make two commits, merge into main, and submit the graph output. Document your conflict-resolution steps.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life


## Instructor preparation and lesson delivery

**Suggested duration:** 100 minutes. **Prerequisite:** a repository with at least one commit on `main`.

**Teach the mental model**
A branch is a named reference to a commit. Creating a branch does not create an independent copy of every file. It gives the developer a separate line of development. When a commit is made while a branch is checked out, that branch reference advances to the new commit.

**Demonstration A — create a feature branch**
```bash
git branch
git switch -c feature/add-about-page
git branch --show-current
```
Expected: Git creates the branch and switches to it. The current branch command prints `feature/add-about-page`. The asterisk in `git branch` marks the checked-out branch.

Create a change and commit:
```bash
echo "About this project" > about.md
git add about.md
git commit -m "feat: add about page"
git log --oneline --decorate --all
```
Explain that the new commit is on the feature branch. The `main` reference has not moved.

**Demonstration B — merge**
```bash
git switch main
git merge feature/add-about-page
git log --oneline --graph --decorate --all
```
Expected: Git integrates the feature branch into the currently checked-out `main`. If main has not advanced since the feature branch was created, Git can fast-forward main. Explain that a fast-forward moves the branch pointer; it does not need a separate merge commit.

**Demonstration C — create a real conflict**
Start with a committed `README.md` containing one line, for example `Project status: draft`.
```bash
git switch -c feature/change-status
echo "Project status: ready" > README.md
git add README.md
git commit -m "docs: mark project ready"
git switch main
echo "Project status: in progress" > README.md
git add README.md
git commit -m "docs: update project status"
git merge feature/change-status
```
Expected: Git reports a conflict in `README.md`, because both branches changed the same line differently. Git does not know which wording is correct for the project.

Open `README.md`. Explain the conflict markers:
- `<<<<<<< HEAD`: begins the current branch's version.
- `=======`: separates the two versions.
- `>>>>>>> feature/change-status`: ends the incoming branch's version.
The marker text is temporary merge metadata, not valid final project content.

Resolve by choosing a final line, for example `Project status: ready for review`, and removing all markers:
```bash
git add README.md
git status
git commit -m "merge: resolve project status conflict"
```
Expected: status no longer lists unmerged paths; the merge is completed. Depending on Git's merge state and configuration, Git may open an editor for the merge commit message; save and close the editor to finish.

**Abort option**
If the merge is still in progress and the learner wants to abandon it, `git merge --abort` attempts to return to the state before the merge. It is not a general undo command for arbitrary edits made outside the merge.

**Instructor lab checkpoints**
At each checkpoint ask learners to show current branch, status, and log graph. Learners must demonstrate a clean merge and one manually resolved conflict.

**Troubleshooting**
- “Already up to date”: the target branch already contains the commits being merged; verify branch names and graph.
- “Not something we can merge”: check the spelling of the branch and `git branch`.
- Merge conflict remains: inspect `git status`, edit the file, remove every marker, then stage it.
- Accidental edits before merge: inspect status before aborting; protect uncommitted work.

**Assessment**
Learners explain which branch receives the merge and why a conflict cannot be resolved safely by Git without project context.