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


## Instructor preparation and lesson delivery

**Suggested duration:** 90 minutes. **Prerequisite:** a local repository with at least one commit.

**Teach the difference between saving and committing**
Saving a file writes its current contents to disk. Staging selects content for the next snapshot. Committing records that staged snapshot in repository history. A commit does not automatically upload anything to GitHub.

**Demonstration A — first commit**
In a repository initialized for this exercise:
```bash
echo "# Training Notes" > README.md
git status
git add README.md
git diff --staged
git commit -m "docs: add training notes"
git status
```
Explain every stage:
- Before staging, Git reports an untracked file.
- `git add` puts the file's current content in the index.
- `git diff --staged` shows the staged change compared with the current commit (or the empty initial state).
- `git commit` creates a history entry from the index.
- After a successful commit, status should say the working tree is clean if nothing else changed.

**Demonstration B — unstaged and staged differences**
```bash
echo "First edit" >> README.md
git diff
git add README.md
git diff --staged
```
Before staging, `git diff` displays the working-tree change not yet staged. After staging, `git diff --staged` displays the proposed commit content. If the file is edited again after staging, `git diff` can show the additional unstaged change while `git diff --staged` continues to show the staged snapshot.

**Demonstration C — separate logical commits**
```bash
mkdir src
echo 'print("Hello")' > src/app.py
git add src/app.py
git commit -m "feat: add greeting script"
echo "Run the script with python src/app.py" >> README.md
git add README.md
git commit -m "docs: explain how to run the script"
git log --oneline
```
Expected: two new commits with different purposes. The exact abbreviated commit IDs are generated by Git and will differ on every repository.

**Explain history commands**
- `git log`: shows commit history with details.
- `git log --oneline`: one compact line per commit.
- `git log --oneline --graph --decorate --all`: adds a text graph, branch/tag labels, and all visible refs.
- `git show HEAD`: shows the latest commit and its patch.
- `git show --stat HEAD`: summarizes files changed in the latest commit.
- `HEAD`: symbolic name for the currently checked-out commit (normally through the current branch).

**Commit message standard**
A message should say what the change accomplishes. The prefixes `feat:`, `fix:`, `docs:`, and `test:` are conventions used in this course, not mandatory Git syntax. Explain the difference between a convention and a command requirement.

**Common failure**
If Git says there is nothing to commit, run `git status`. The file may not have changed, or the changes may not be staged. If Git says the author identity is unknown, configure `user.name` and `user.email`, then retry the commit.

**Guided lab answer criteria**
Learners must produce at least three commits: documentation, a feature file, and a correction. Their final `git log --oneline` must show three separate, understandable commit messages. They must run `git status` and explain whether the working tree is clean.

**Exit ticket**
Ask: “If I stage a file, edit it again, and commit without staging again, which version is committed?” Correct answer: the staged version; the later edit remains unstaged.