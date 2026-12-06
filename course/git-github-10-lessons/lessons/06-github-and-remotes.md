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


## Instructor preparation and lesson delivery

**Suggested duration:** 100 minutes. **Prerequisite:** local repository and internet access. A GitHub account is needed for the publishing lab.

**Before class**
- Ask learners to create or sign in to a GitHub account before the lesson. If they cannot, let them complete the local Git parts and pair with an authorized account holder for the remote exercise.
- Do not ask learners to share passwords or personal access tokens with the trainer.
- Explain that GitHub's web interface labels can change; focus on the function of each control.

**Explain local versus remote**
A local repository is on the learner's computer. A remote is another repository address registered in local Git configuration. A remote name such as `origin` is only a nickname. The local and remote histories can differ until commits are transferred and integrated.

**Instructor demonstration — create an empty remote**
1. On GitHub, choose **New repository**.
2. Name it `foma-github-lab`.
3. Select visibility deliberately: public means anyone can view; private restricts viewing to permitted users.
4. For this demonstration, do not initialize with README, license, or .gitignore because the local repository already has its own first commit.
5. Copy the repository's HTTPS URL.

**Connect and push**
```bash
git remote add origin https://github.com/USERNAME/foma-github-lab.git
git remote -v
git branch -M main
git push -u origin main
```
Replace `USERNAME` and repository name with the real owner and repository. Explain:
- `remote add` stores a remote nickname and URL.
- `remote -v` shows fetch and push URLs.
- `branch -M main` renames the current branch to `main`; `-M` forces the rename if a branch named main already exists.
- `push` sends local commits to the remote.
- `-u` sets upstream tracking so future push/pull commands can use the configured upstream.

**Authentication facts**
GitHub does not accept an account password for Git over HTTPS. Learners should use the credential manager/browser flow supported by their Git installation, or an appropriately scoped personal access token where required. A token is a secret: do not paste it into a command that will be saved in shell history, commit it, or share it. SSH authentication uses a private/public key pair: the private key stays on the learner's machine; only the public key is added to GitHub.

**Clone and synchronize**
```bash
git clone https://github.com/USERNAME/foma-github-lab.git
cd foma-github-lab
git remote -v
git fetch origin
git pull
```
Explain:
- `clone` creates a new local working copy and configures its remote.
- `fetch` downloads remote commits and updates remote-tracking references; it does not by itself integrate them into the checked-out branch.
- `pull` fetches and then integrates changes into the current branch. The integration method depends on Git configuration and command options.
- `push` sends local commits to the remote; it does not download teammates' changes.

**Demonstrate two copies**
In one clone, edit README, commit, and push. In the other clone:
```bash
git fetch origin
git status
git pull
git log --oneline -3
```
Expected: after pull completes, the second copy contains the committed change from the first copy.

**Troubleshooting**
- Authentication failure: verify account access and credential/SSH setup; never send credentials to the trainer.
- Repository not found: check the full URL, owner, spelling, and access permission.
- Push rejected because remote contains work: fetch and inspect remote changes, then integrate them; do not force-push as the first response.
- “src refspec main does not match any”: check whether a commit exists and whether the current branch is named `main` using `git status` and `git branch --show-current`.

**Assessment**
Learners must show `git remote -v`, explain origin, demonstrate one push and one pull, and explain why fetch alone does not change the checked-out files.