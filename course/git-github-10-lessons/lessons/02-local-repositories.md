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
