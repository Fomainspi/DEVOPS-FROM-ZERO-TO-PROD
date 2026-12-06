# LESSON 3 — STAGING, COMMITS, AND PROJECT HISTORY
## Record meaningful checkpoints and inspect what changed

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

![Lesson 3 visual illustration](../illustrations/lesson-03.svg)

## 3.1 What is a commit?
A **commit** is a recorded checkpoint in repository history. It identifies a project state and includes metadata such as author, timestamp, message, and parent commit(s). A commit records staged content; it is a deliberate history entry, not simply a save button.

## 3.2 The everyday workflow
```bash
git status
git add README.md
git diff --staged
git commit -m "docs: add project introduction"
git status
```
The sequence is: inspect, stage, review the staged snapshot, commit, and verify.

## 3.3 Understand diff
`git diff` shows unstaged changes between working tree and index. `git diff --staged` (also `--cached`) shows staged content compared with the current commit.
```bash
echo "Installation instructions" >> README.md
git diff
git add README.md
git diff --staged
```

## 3.4 Write useful commit messages
A good message explains the purpose of a change. Prefer small commits that represent one logical task.
```text
feat: add user registration endpoint
fix: handle empty configuration file
docs: explain local installation
test: add email validation tests
```
Avoid vague messages such as `update`, `changes`, or `final version`.

## 3.5 Inspect history
```bash
git log
git log --oneline
git log --oneline --graph --decorate --all
git show
git show --stat
```
`git log` displays history; `--oneline` is compact; `--graph` draws an ASCII graph; `git show` displays a commit and its changes.

## Instructor demonstration
Make edits to two files. Stage one file only and inspect the staged diff. Commit it. Stage and commit the second file separately. Use `git log --oneline` to show focused checkpoints.

## Hands-on lab
Create `README.md` and `app.py`. Commit the README as documentation. Add a Python greeting and commit it separately. Then run:
```bash
git status
git log --oneline
git show --stat HEAD
```
**Expected result:** two separate commits with descriptive messages and a clean working tree.

## Common mistakes
- Committing without reviewing: use `git diff --staged`.
- Staging blindly: inspect status and stage specific files when appropriate.
- One huge commit: separate unrelated work.
- Assuming a commit happened after `git add`: staging and committing are separate.

## Knowledge check
1. Does `git add` create a commit? **No.**
2. Which command shows staged changes? **`git diff --staged`.**
3. Which command shows compact history? **`git log --oneline`.**

## Assignment
Create three commits: documentation, feature, and correction. Submit `git log --oneline` and explain each message.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life
