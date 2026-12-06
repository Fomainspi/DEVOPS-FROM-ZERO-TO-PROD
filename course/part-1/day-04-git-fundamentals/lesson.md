# DAY 4 — GIT FUNDAMENTALS
## Version Control, Local Repositories, Branching, Merging and Recovery

**Program:** DevOps From Zero to Production — Part 1  
**Training provider:** Foundation of Mastering Automation (FOMA)  
**Trainer:** William Foma  
**Website:** https://foma.life

> **FOMA learning principle:** Understand the state of your files before changing it. Every meaningful change should be traceable, reviewable and recoverable.

## 1. Day 4 overview

Day 4 focuses on Git itself: the distributed version-control system used to record and manage project history. Day 5 covers GitHub and team collaboration.

### Learning outcomes

By the end of this lesson, you should be able to:

- explain version control and distributed version control;
- distinguish Git from GitHub;
- install and configure Git;
- initialize and clone repositories;
- explain the working tree, index (staging area), commits and HEAD;
- stage, commit and inspect changes;
- write useful commit messages;
- inspect history, diffs, files and authorship;
- create, rename, switch and delete branches;
- understand fast-forward and three-way merges;
- resolve and abort merge conflicts;
- undo changes safely with restore, reset and revert;
- temporarily shelve work with stash;
- use tags and semantic version numbers;
- use .gitignore appropriately;
- recognize why committed secrets must be treated as exposed.

### Suggested session plan

| Activity | Time |
|---|---:|
| Concepts and visual explanations | 25 min |
| Instructor terminal demonstration | 25 min |
| Guided exercises | 30 min |
| Independent troubleshooting lab | 20 min |
| Knowledge review | 10 min |
| **Total** | **110 min** |

## 2. Version control: the problem Git solves

Version control is a way to record changes to files over time. It helps a team understand what changed, when it changed, who recorded it, and how to return to an earlier state.

Consider a developer who manually saves multiple copies:

\`\`\`text
website/
├── website-final/
├── website-final-new/
├── website-final-v2/
└── website-final-really-final/
\`\`\`

This approach becomes confusing. Which copy is correct? Which one contains the login fix? Who changed the navigation menu?

A version-control system records a history instead of relying on manually named copies.

### Illustration: project history

\`\`\`text
Initial website
     |
     v
Add login page
     |
     v
Fix navigation
     |
     v
Add contact page
     |
     v
Release 1.0
\`\`\`

Each point represents a recorded state in the project's development.

### Version-control approaches

**Centralized version control (CVCS):** A central server stores the main repository. Developers work with that central service.

\`\`\`text
          CENTRAL SERVER
          /     |     \\\\
       Dev A  Dev B  Dev C
\`\`\`

**Distributed version control (DVCS):** Each developer has a local repository containing the project history. Git is a distributed version-control system.

\`\`\`text
          SHARED REMOTE
          /     |     \\\\
         /      |      \\\\
      Dev A   Dev B   Dev C
      local   local   local
      repo    repo    repo
\`\`\`

A developer can commit and inspect local history without being connected to GitHub.

## 3. Git and GitHub are different

**Git** is version-control software. It records changes and manages repository history.

**GitHub** is a hosting and collaboration platform built around Git repositories. It adds features such as Pull Requests, Issues, reviews and GitHub Actions.

| Git | GitHub |
|---|---|
| Version-control software | Repository hosting and collaboration platform |
| Runs locally | Cloud service accessed over a network |
| Tracks commits and branches | Hosts remote repositories |
| Works offline for local operations | Enables remote collaboration and automation |

Git does not require GitHub. Other Git hosting services exist, and teams can run their own Git servers.

### Where Git fits in DevOps

\`\`\`text
Developer changes source code
             |
             v
          Git commit
             |
             v
   Shared repository / GitHub
             |
             v
      CI/CD automation
             |
             v
     Build, test and scan
             |
             v
       Release / deploy
\`\`\`

Git is an important foundation for CI/CD and GitOps. The automation and GitHub-specific workflow are explored further on Day 5 and later CI/CD days.

## 4. Install and configure Git

Check whether Git is installed:

\`\`\`bash
git --version
\`\`\`

On Ubuntu or Debian:

\`\`\`bash
sudo apt update
sudo apt install git -y
\`\`\`

Configure the name and email recorded in your commits:

\`\`\`bash
git config --global user.name "Student One"
git config --global user.email "student@example.com"
\`\`\`

Inspect configuration:

\`\`\`bash
git config --global --list
git config --list
\`\`\`

**What does --global mean?** It applies the setting to repositories used by the current operating-system user. A repository-specific setting can override it.

The configured name and email are commit metadata. They do not authenticate you to GitHub.

## 5. Create a local repository

A repository (repo) is a project managed by Git. Git's internal data is stored in a hidden directory named .git.

Create a project:

\`\`\`bash
mkdir foma-git-lab
cd foma-git-lab
git init
\`\`\`

Inspect hidden files:

\`\`\`bash
ls -la
\`\`\`

You should see the .git directory.

### Create project files

\`\`\`bash
mkdir src docs
touch README.md src/app.py docs/notes.md
\`\`\`

Check the state:

\`\`\`bash
git status
\`\`\`

New files are reported as **untracked**. Git can see them, but they have not yet been added to the index.

### Clone an existing repository

Cloning creates a local copy of a remote repository, including its history:

\`\`\`bash
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
\`\`\`

Day 5 covers publishing and collaborating with a GitHub-hosted remote in detail.

## 6. The three local areas in Git

The most important mental model is the relationship between the working tree, staging area and local repository.

\`\`\`text
+---------------------------+
|      WORKING TREE         |
|  Files you edit and save  |
+---------------------------+
              |
          git add
              |
              v
+---------------------------+
|       STAGING AREA        |
|  Changes selected for     |
|      the next commit      |
+---------------------------+
              |
        git commit
              |
              v
+---------------------------+
|     LOCAL REPOSITORY      |
|  Recorded project history |
+---------------------------+
\`\`\`

### Working tree

This is the checked-out project on which you work. You edit files here.

### Staging area (index)

The staging area records the exact content selected for the next commit. You can stage some files while leaving other changes unstaged.

### Local repository

A commit records the staged snapshot in the repository history. A commit does not automatically upload anything to GitHub.

### Demonstration

\`\`\`bash
echo "# FOMA Git Lab" > README.md
echo "print('Hello FOMA')" > app.py

git status
git add README.md
git status
git add app.py
git status
git commit -m "Create initial project files"
git status
\`\`\`

Observe how the file states change after each command.

### File states

| State | Explanation |
|---|---|
| Untracked | Git is not tracking the new file |
| Unmodified | Tracked file matches the index |
| Modified | Tracked file has unstaged changes |
| Staged | Index contains changes selected for the next commit |

## 7. Stage and commit changes

Stage one file:

\`\`\`bash
git add README.md
\`\`\`

Stage all changes under the current directory:

\`\`\`bash
git add .
\`\`\`

Check what is staged:

\`\`\`bash
git status
git diff --staged
\`\`\`

Create a commit:

\`\`\`bash
git commit -m "docs: add project README"
\`\`\`

A commit is a recorded snapshot, with metadata such as an identifier, author, date, message and parent commit(s).

### Write meaningful commit messages

Prefer messages that describe the change:

\`\`\`text
feat: add user login
fix: handle missing configuration
docs: explain local setup
test: add health-check tests
refactor: simplify validation
\`\`\`

Avoid vague messages such as update, stuff or final.

Small, focused commits are easier to review and troubleshoot.

## 8. Inspect changes before committing

### git status

\`\`\`bash
git status
\`\`\`

Shows the current branch and the state of files.

### git diff

\`\`\`bash
git diff
\`\`\`

Shows unstaged changes compared with the index.

### git diff --staged

\`\`\`bash
git diff --staged
\`\`\`

Shows staged changes compared with the current commit.

### git show

\`\`\`bash
git show
git show COMMIT_ID
git show --stat COMMIT_ID
\`\`\`

Shows a commit and its changes.

### Demonstration

\`\`\`bash
echo "Day 4: Git fundamentals" >> README.md
git diff
git add README.md
git diff
git diff --staged
git status
\`\`\`

Before committing, inspect the staged diff. This helps prevent unrelated or sensitive changes from entering a commit.

## 9. Understand commit history and HEAD

A commit normally points to its parent commit. This creates a history of project snapshots.

\`\`\`text
A -------- B -------- C
Initial    Add login  Fix login
\`\`\`

View history:

\`\`\`bash
git log
git log --oneline
git log --oneline --decorate
git show HEAD
\`\`\`

**HEAD** identifies the current checkout. In ordinary branch-based work, HEAD points to the current branch, which in turn points to a commit.

Example:

\`\`\`text
HEAD -> main
\`\`\`

This says the current checkout is the main branch.

A detached HEAD occurs when you check out a commit directly rather than a branch. You can inspect that state, but commits made there are not automatically attached to a named branch.

### Inspect line history

\`\`\`bash
git blame README.md
\`\`\`

This annotates lines with the commit and author information associated with the current file content.

### Read a graphical history

\`\`\`bash
git log --oneline --decorate --graph --all
\`\`\`

- \`--oneline\`: compact commit display.
- \`--decorate\`: branch and tag labels.
- \`--graph\`: draw branch and merge structure.
- \`--all\`: include history reachable from all references.

## 10. Branching

A branch is a movable reference to a commit. Branches allow developers to develop features or fixes independently.

### Illustration

\`\`\`text
                  C---D  feature/login
                 /
A---B-----------+
     \\\\
      E                 main
\`\`\`

The feature branch and main share an earlier commit, then develop separately.

### List branches

\`\`\`bash
git branch
git branch --all
\`\`\`

### Create a branch

\`\`\`bash
git branch feature/login
\`\`\`

This creates a branch but does not switch to it.

### Switch branches

\`\`\`bash
git switch feature/login
\`\`\`

### Create and switch in one step

\`\`\`bash
git switch -c feature/about-page
\`\`\`

### Rename a branch

Rename the current branch:

\`\`\`bash
git branch -m feature/about
\`\`\`

Rename another branch:

\`\`\`bash
git branch -m old-name new-name
\`\`\`

### Delete a branch

Delete a branch that has been merged:

\`\`\`bash
git branch -d feature/about-page
\`\`\`

Force deletion:

\`\`\`bash
git branch -D feature/about-page
\`\`\`

Use force deletion only when you understand that unmerged work may be lost from normal branch references.

### Main and master

Historically, Git commonly initialized repositories with the name master. Many platforms now use main as the default branch. These are ordinary branch names, not different Git technologies.

## 11. Work on an independent feature branch

Start from your main branch:

\`\`\`bash
git switch main
git switch -c feature/health-check
\`\`\`

Create a file and commit it:

\`\`\`bash
mkdir -p scripts
cat > scripts/health-check.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

echo "Checking local system..."
uptime
df -h /
EOF

git add scripts/health-check.sh
git commit -m "feat: add basic system health check"
\`\`\`

Inspect the branch history:

\`\`\`bash
git log --oneline --decorate --graph --all
\`\`\`

Switch back to main:

\`\`\`bash
git switch main
\`\`\`

If the new file was created only on the feature branch and was not merged, it will not be present in the main branch's working tree.

Switch back:

\`\`\`bash
git switch feature/health-check
\`\`\`

This demonstrates how branches isolate work.

## 12. Merge branches

Merging integrates the history and changes of one branch into another.

The branch you have checked out is normally the target branch.

\`\`\`bash
git switch main
git merge feature/health-check
\`\`\`

### Fast-forward merge

If the target branch has not advanced since the feature branch split, Git may simply move the target branch reference forward.

Before:

\`\`\`text
A---B  main
     \\\\
      C---D  feature
\`\`\`

After:

\`\`\`text
A---B---C---D  main
\`\`\`

No separate merge commit is needed.

### Three-way merge

If both branches have moved forward from a common ancestor, Git uses the common ancestor and the two branch tips to combine the changes.

Before:

\`\`\`text
      C---D  feature
     /
A---B
     \\\\
      E     main
\`\`\`

A successful merge can create a merge commit:

\`\`\`text
      C---D
     /     \\\\
A---B       M  main
     \\     /
      E----
\`\`\`

The merge commit has two parents, preserving both lines of history.

### Inspect the result

\`\`\`bash
git log --oneline --graph --decorate --all
git show --stat HEAD
\`\`\`

## 13. Merge conflicts

A merge conflict occurs when Git cannot automatically combine changes. A common example is when two branches modify overlapping lines in the same file.

### Reproduce a conflict

Start with a repository containing introduction.txt and commit it on main:

\`\`\`bash
git switch main
echo "Welcome to the FOMA platform." > introduction.txt
git add introduction.txt
git commit -m "docs: add introduction"
\`\`\`

Create a feature branch:

\`\`\`bash
git switch -c feature/about-intro
echo "Welcome to the FOMA Cloud Engineering platform." > introduction.txt
git add introduction.txt
git commit -m "docs: update introduction on feature branch"
\`\`\`

Return to main and make a different change to the same line:

\`\`\`bash
git switch main
echo "Welcome to the FOMA DevOps platform." > introduction.txt
git add introduction.txt
git commit -m "docs: update introduction on main"
\`\`\`

Attempt the merge:

\`\`\`bash
git merge feature/about-intro
\`\`\`

Git should report a conflict because both branches changed the same line differently.

### Understand conflict markers

A conflicted file may contain:

\`\`\`text
<<<<<<< HEAD
Welcome to the FOMA DevOps platform.
=======
Welcome to the FOMA Cloud Engineering platform.
>>>>>>> feature/about-intro
\`\`\`

- \`<<<<<<< HEAD\`: beginning of the current branch's version.
- \`=======\`: separator.
- \`>>>>>>> feature/about-intro\`: end of the incoming branch's version.

These are temporary conflict markers, not valid final content.

### Resolve the conflict

Discuss the intended result. For example, choose:

\`\`\`text
Welcome to the FOMA DevOps and Cloud Engineering platform.
\`\`\`

Edit the file, remove all markers, then:

\`\`\`bash
git add introduction.txt
git commit -m "merge: resolve introduction conflict"
\`\`\`

Verify:

\`\`\`bash
git status
git log --oneline --graph --decorate --all
\`\`\`

**Professional rule:** Never choose ours or theirs blindly. Understand the desired behavior and test the resolved result.

### Abort an in-progress merge

If you decide not to continue the merge:

\`\`\`bash
git merge --abort
\`\`\`

This attempts to return the working tree and index to the state before the merge began.

## 14. Undo and recovery operations

Different commands undo different kinds of changes. Understand the state before choosing a command.

### Restore unstaged changes

Discard unstaged changes in a tracked file:

\`\`\`bash
git restore app.py
\`\`\`

This can discard work. Do not run it when you need to preserve those edits.

### Unstage a file

\`\`\`bash
git restore --staged app.py
\`\`\`

This removes the file from the staging area but keeps its working-tree changes.

### Reset

Reset moves the current branch reference to a target commit and updates the index and working tree depending on the selected mode.

**Soft reset:** moves the branch but keeps changes staged.

\`\`\`bash
git reset --soft HEAD~1
\`\`\`

**Mixed reset (default):** moves the branch and unstages the changes, keeping them in the working tree.

\`\`\`bash
git reset --mixed HEAD~1
\`\`\`

**Hard reset:** moves the branch and makes the index and working tree match the target commit.

\`\`\`bash
git reset --hard HEAD~1
\`\`\`

> **Danger:** A hard reset can discard uncommitted work. Do not use it casually, and do not rewrite shared branch history without coordinating with the team.

### Revert a commit

git revert creates a new commit that reverses the changes introduced by an earlier commit.

\`\`\`bash
git revert COMMIT_ID
\`\`\`

This is commonly preferred for undoing changes already shared with other people because it preserves the existing history.

### Reset versus revert

| Reset | Revert |
|---|---|
| Moves a branch reference | Creates a new reversing commit |
| Can rewrite local history | Preserves the existing commit history |
| Useful for local cleanup | Often safer for shared history |
| Can discard work depending on mode | May require conflict resolution |

### Stash unfinished work

Stash temporarily shelves tracked working-tree changes so you can switch tasks without making an incomplete commit.

\`\`\`bash
git stash
git stash list
git stash apply
git stash pop
git stash drop
\`\`\`

- stash apply restores changes and keeps the stash entry.
- stash pop restores changes and removes the stash entry if successful.

## 15. Tags and release versions

A tag gives a name to a particular commit. Teams commonly use tags to identify releases.

Create an annotated tag:

\`\`\`bash
git tag -a v1.0.0 -m "First FOMA lab release"
\`\`\`

List tags:

\`\`\`bash
git tag
\`\`\`

Inspect a tag:

\`\`\`bash
git show v1.0.0
\`\`\`

Push a tag to a remote:

\`\`\`bash
git push origin v1.0.0
\`\`\`

Push all local tags:

\`\`\`bash
git push origin --tags
\`\`\`

### Semantic versioning

A widely used convention is:

\`\`\`text
MAJOR.MINOR.PATCH
  2  .  4  .  3
\`\`\`

- MAJOR: incompatible changes.
- MINOR: new backward-compatible functionality.
- PATCH: backward-compatible fixes.

Example: 1.0.0 → 1.1.0 adds a compatible feature; 1.1.1 fixes a bug; 2.0.0 introduces a breaking change.

## 16. .gitignore and repository hygiene

A .gitignore file specifies patterns for untracked files that Git should ignore.

Example:

\`\`\`gitignore
# Environment variables and local secrets
.env
.env.*
!.env.example

# Dependencies
node_modules/

# Python
__pycache__/
*.pyc
.venv/

# Logs and local files
*.log
.DS_Store
Thumbs.db

# Terraform local state
.terraform/
*.tfstate
*.tfstate.*
\`\`\`

Create or edit the file:

\`\`\`bash
vim .gitignore
git status
\`\`\`

**Important:** .gitignore does not remove a file already tracked by Git. To stop tracking a file while keeping it locally:

\`\`\`bash
git rm --cached .env
git commit -m "chore: stop tracking local environment file"
\`\`\`

A secret that has been committed must be treated as exposed. Rotate or revoke it immediately, investigate access, and follow an approved process to clean repository history if needed. Removing the latest copy alone does not remove earlier copies from history or other clones.

## 17. Git security fundamentals

Never commit:

- cloud access keys;
- passwords;
- API tokens;
- private keys;
- production credentials;
- database passwords.

Use environment variables and approved secret managers. Before committing, inspect:

\`\`\`bash
git status
git diff --staged
\`\`\`

For sensitive repositories, use secret scanning and access controls. Repository visibility does not eliminate the need to protect credentials.

## 18. Hands-on lab — FOMA local Git workflow

### Objective

Build a local project, record commits, develop a feature branch, create a merge conflict, resolve it, and create a release tag.

### Step 1 — Create the project

\`\`\`bash
mkdir foma-git-day4
cd foma-git-day4
git init
\`\`\`

### Step 2 — Create files

\`\`\`bash
mkdir src docs
echo "# FOMA Day 4 Git Lab" > README.md
echo "print('Hello FOMA')" > src/app.py
echo "Local Git practice" > docs/notes.md
\`\`\`

### Step 3 — Stage and commit

\`\`\`bash
git status
git add .
git diff --staged
git commit -m "chore: initialize Git training project"
\`\`\`

### Step 4 — Create a feature branch

\`\`\`bash
git switch -c feature/health-check
echo "Health-check feature" >> README.md
git add README.md
git commit -m "feat: document health-check feature"
\`\`\`

### Step 5 — Change main independently

\`\`\`bash
git switch main
echo "Main branch update" >> README.md
git add README.md
git commit -m "docs: update main branch README"
\`\`\`

### Step 6 — Merge and resolve

\`\`\`bash
git merge feature/health-check
\`\`\`

If the changes overlap, inspect the conflict, edit the file, remove markers and complete the merge:

\`\`\`bash
git status
# Edit README.md to resolve the conflict
git add README.md
git commit -m "merge: resolve README conflict"
\`\`\`

### Step 7 — Inspect history and tag

\`\`\`bash
git log --oneline --graph --decorate --all
git status
git tag -a v1.0.0 -m "Day 4 lab release"
git tag
\`\`\`

### Expected result

You should have a clean working tree, a feature branch integrated into main, a visible merge history, and a release tag.

## 19. Independent troubleshooting challenges

Perform each challenge in a disposable practice repository.

**Challenge A — Unstaged change**
1. Commit a file.
2. Modify it.
3. Inspect git diff.
4. Restore the file.
5. Explain what was discarded.

**Challenge B — Incorrect staging**
1. Modify two files.
2. Stage only one.
3. Inspect git diff --staged.
4. Unstage the selected file.
5. Explain the difference between unstaging and restoring.

**Challenge C — Undo a local commit**
1. Create a commit.
2. Use git reset --soft HEAD~1.
3. Inspect status.
4. Explain why the changes remain staged.

**Challenge D — Revert shared-style history**
1. Create two commits.
2. Revert the earlier commit.
3. Inspect the graph.
4. Explain why the original commit remains.

**Challenge E — Stash**
1. Modify a tracked file.
2. Stash the change.
3. Switch branches.
4. Return and restore the stash.
5. Explain apply versus pop.

**Challenge F — Merge conflict**
1. Create two branches from a common commit.
2. Edit the same line differently.
3. Merge.
4. Resolve the conflict.
5. Explain the two parents of a merge commit.

## 20. Knowledge check

1. What problem does version control solve?
2. What is a distributed version-control system?
3. What is the difference between Git and GitHub?
4. What is stored in the .git directory?
5. Explain the working tree, staging area and repository.
6. What does git add do?
7. What does git commit do?
8. What is the difference between git diff and git diff --staged?
9. What does HEAD identify?
10. What is a branch?
11. Does git branch feature/x switch to the new branch?
12. Explain fast-forward and three-way merge.
13. What is a merge conflict?
14. How do you abort an in-progress merge?
15. Compare restore, reset and revert.
16. What is the purpose of git stash?
17. What is an annotated tag?
18. Explain MAJOR.MINOR.PATCH.
19. What does .gitignore do?
20. Why does .gitignore not protect a secret already committed?

### Answer key

1. It records changes and provides traceable history.
2. A system where developers have local repositories containing project history.
3. Git is version-control software; GitHub is a hosting and collaboration platform.
4. Git's repository metadata and object/history data.
5. Files being edited; selected changes; committed history.
6. It stages changes for the next commit.
7. It records a snapshot of staged content.
8. Unstaged versus staged differences.
9. The current checkout reference.
10. A movable reference to a commit, representing a line of development.
11. No. It creates the branch only.
12. Fast-forward moves a branch reference when possible; three-way merge combines divergent history using a common ancestor.
13. A change Git cannot automatically reconcile.
14. git merge --abort.
15. Restore changes files/index; reset moves a branch and may update index/worktree; revert creates a new reversing commit.
16. Temporarily shelves work.
17. A named tag with annotation/message metadata.
18. Major incompatible changes, minor compatible features, patch fixes.
19. It specifies patterns for untracked files to ignore.
20. The secret remains in Git history and must be treated as exposed.

## 21. Day 4 completion checklist

- [ ] I can explain version control and Git.
- [ ] I can install and configure Git.
- [ ] I can initialize and clone repositories.
- [ ] I understand the working tree, staging area and commits.
- [ ] I can stage and commit selected changes.
- [ ] I can inspect diffs and commit history.
- [ ] I understand HEAD and branches.
- [ ] I can create, switch, rename and delete branches.
- [ ] I can perform fast-forward and three-way merges.
- [ ] I can resolve and abort merge conflicts.
- [ ] I can explain restore, reset, revert and stash.
- [ ] I can create and inspect tags.
- [ ] I can use .gitignore appropriately.
- [ ] I understand the risk of committed secrets.

## 22. What comes next?

Day 5 moves from local Git fundamentals to GitHub-hosted repositories and professional collaboration:

- remote repositories and origin;
- HTTPS and SSH authentication;
- clone, fetch, pull and push;
- upstream branches and synchronization;
- forks and Pull Requests;
- code reviews and branch protection;
- Issues and Projects;
- GitHub Actions and CI;
- collaboration security and team workflow.

> **FOMA standard:** Every production change should be traceable from task → branch → commit → review → pipeline → deployment.

---

**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://www.foma.life

*Learn • Practice • Build • Advance*
