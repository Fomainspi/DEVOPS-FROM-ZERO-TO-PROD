# LESSON 2 — WORKING WITH LOCAL GIT REPOSITORIES
## Initialize a project and understand Git's working model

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

![Lesson 2 visual illustration](../illustrations/lesson-02.svg)

## 2.1 What is a repository?
A **repository** is a project directory whose history is managed by Git. It includes the working files and a hidden `.git` directory containing Git metadata and objects. Do not manually edit files inside `.git`.

Git work is commonly explained using three areas:
1. **Working tree:** files and directories you edit.
2. **Staging area (index):** proposed content for the next commit.
3. **Repository:** committed history.

Staging lets you choose exactly which changes enter the next commit.

## 2.2 Initialize a repository
```bash
mkdir foma-git-lab
cd foma-git-lab
git init
pwd
ls -la
git status
```
Git initializes the current directory. The `-a` option to `ls` displays hidden entries, including `.git`.

## 2.3 Create files and inspect status
```bash
echo "# FOMA Git Lab" > README.md
mkdir src
echo 'print("Hello, Git")' > src/app.py
git status
```
An **untracked** file exists in the working tree but is not yet tracked by Git.

## 2.4 Stage selected files
```bash
git add README.md
git status
git add src/app.py
git status
```
`git add` stages the file's current content. If you edit it again after staging, stage it again to include the new edit. `git add .` stages changes below the current directory; inspect status before using it.

## 2.5 Understand .git
The `.git` directory stores repository configuration, references, objects, and metadata. Deleting it removes local Git history and configuration even if ordinary project files remain.

## Instructor demonstration
Create a repository live. Pause after each command and ask learners to predict the next `git status`. Demonstrate untracked versus staged files.

## Hands-on lab
1. Create `student-git-lab` and run `git init`.
2. Create `README.md`, `notes.txt`, and `src/app.py`.
3. Run `git status`.
4. Stage only `README.md` and inspect status.
5. Stage the remaining files and inspect status again.

**Expected result:** all three files are staged, ready for a commit.

## Common mistakes
- Initializing in the wrong directory: verify with `pwd`.
- Assuming `git add` commits: it only stages.
- Deleting `.git` to reset a project: this destroys local history.

## Knowledge check
1. Where are unstaged edits? **Working tree.**
2. What does `git add` do? **Stages content for the next commit.**
3. Where is local repository metadata stored? **The `.git` directory.**

## Assignment
Create a repository with four files. Stage exactly two files first, capture `git status`, then stage the rest and explain the difference.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life


## Instructor preparation and lesson delivery

**Suggested duration:** 90 minutes. **Prerequisite:** Lesson 1 and a working Git installation.

**Prepare**
- Use a new, empty practice folder. Do not use a real work repository for first-time exercises.
- Confirm Git identity is configured. If not, complete the configuration from Lesson 1.
- Explain that commands below are entered one at a time, in order. The learner should check the output after each group.

**Explain the three areas carefully**
- **Working tree:** the files visible in the project directory. Editing a file changes this area.
- **Staging area / index:** the proposed snapshot for the next commit. Staging is selective; it allows a developer to include one file while leaving another out.
- **Repository history:** the commits already recorded by Git.

A file can be untracked, modified, staged, or committed. These terms describe its relationship to Git, not whether the file exists on disk.

**Instructor demonstration — exact sequence**
```bash
mkdir foma-git-lab
cd foma-git-lab
git init
git status
```
Explain the result: Git creates a repository in the current directory. The output usually says an empty repository was initialized and identifies its path. `git status` reports that there are no commits yet and no tracked changes.

Now create files:
```bash
echo "# FOMA Git Lab" > README.md
mkdir src
echo 'print("Hello, Git")' > src/app.py
git status
```
Explain:
- `echo` writes the supplied text.
- `>` creates or replaces the target file.
- `mkdir src` creates a directory.
- The status output should list `README.md` and `src/` as untracked items. Git reports an untracked directory rather than necessarily listing every file inside it.

Stage one file:
```bash
git add README.md
git status
```
Expected: `README.md` appears under “Changes to be committed”; `src/` remains untracked.

Stage the Python file:
```bash
git add src/app.py
git status
```
Expected: both files are staged. Explain that the staging area now contains the versions of the files as they existed when `git add` ran.

**Important demonstration: edit after staging**
```bash
echo "Second line" >> README.md
git status
```
Expected: Git can show `README.md` both staged and modified, because the staged snapshot and current working-tree content differ. Run `git add README.md` again to stage the newer content.

**Lab verification**
```bash
git status
git diff --cached
```
Expected: status lists the files staged for the next commit; cached diff shows the content that would be committed. No commit has been created yet.

**Troubleshooting**
- “not a git repository”: run `pwd` and `ls -la`; confirm `git init` was run in the intended directory.
- “permission denied”: check folder ownership and permissions; do not solve it by running every Git command with `sudo`.
- File not listed: check spelling, current directory, and whether a matching ignore rule exists.
- `git status` says clean: the file may already be staged/committed, or the learner may be in a different directory. Check `pwd`.

**Assessment**
Ask learners to show a staged README and an unstaged change in another file at the same time. They must explain which content would enter the next commit and why.