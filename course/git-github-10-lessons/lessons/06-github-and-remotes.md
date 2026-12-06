# LESSON 6 — GITHUB AND REMOTE REPOSITORIES
## Publish a local project and synchronize with a remote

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

![Lesson 6 visual illustration](../illustrations/lesson-06.svg)

## 6.1 Local and remote repositories
A local repository lives on your computer. A remote repository is hosted elsewhere and is reachable over a network. GitHub hosts Git repositories and provides collaboration tools.

A local commit does not automatically appear on GitHub: push it. Commits made by others do not automatically enter your local branch: fetch or pull them.

## 6.2 Create a GitHub repository
Sign in at https://github.com. Choose **New repository**, name it (for example `foma-github-lab`), select public or private visibility, and create it.

For a first push from an existing local project, it is often simplest to create the remote without adding a README, license, or .gitignore if your local repository already has an initial commit. This avoids an unrelated initial-history divergence for beginners.

## 6.3 Connect your local repository
```bash
git remote add origin https://github.com/USERNAME/foma-github-lab.git
git remote -v
git branch -M main
git push -u origin main
```
Replace `USERNAME` and use the exact repository URL. `origin` is a conventional local nickname, not a special GitHub account. `-u` sets upstream tracking.

## 6.4 Authentication
GitHub supports HTTPS and SSH. With HTTPS, use a supported credential manager/browser sign-in flow or a personal access token where required; GitHub account passwords are not accepted for Git operations over HTTPS. With SSH, create a key pair, add the public key to GitHub, and use the SSH remote URL.

Never publish private keys or tokens. Do not paste secrets into source code, README files, screenshots, or public terminal recordings.

## 6.5 Clone, fetch, pull, push
```bash
git clone https://github.com/USERNAME/foma-github-lab.git
cd foma-github-lab
git fetch origin
git pull
git push
```
- `clone` creates a local copy of a remote repository.
- `fetch` downloads remote objects and updates remote-tracking references; it does not merge into your current branch.
- `pull` fetches and integrates changes into the current branch (commonly by merge, depending on configuration).
- `push` sends local commits to a remote.

## Instructor demonstration
Create a GitHub repository, push a local project, edit README in the web interface, then fetch and pull locally. Explain download versus integration.

## Hands-on lab
1. Create and commit a local README and source file.
2. Create an empty GitHub repository.
3. Add it as `origin` and push `main`.
4. Clone into a second directory.
5. Change, commit, and push from the clone.
6. Return to the first directory and fetch/pull.
**Expected result:** two working copies synchronize through one remote.

## Common mistakes
- Authentication failed: check URL and credential/key setup.
- Push rejected: fetch and integrate remote changes first.
- Repository not found: check owner, spelling, URL, and permissions.
- Unrelated histories: inspect before integrating; use an empty remote for this beginner exercise.

## Knowledge check
1. Does a local commit upload automatically? **No.**
2. Does fetch merge into the current branch? **No.**
3. What is origin? **A conventional remote name.**

## Assignment
Publish a repository, clone it elsewhere, push a change from the clone, then pull it into the first copy. Explain fetch versus pull.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life
