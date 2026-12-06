# LESSON 1 — INTRODUCTION TO GIT AND VERSION CONTROL
## Why software teams need a reliable history of change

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

![Lesson 1 visual illustration](../illustrations/lesson-01.svg)

## 1.1 The problem version control solves
Imagine building a website. You add a login form, change the navigation, and accidentally break the login page. Without version control, developers often create folders named `final`, `final-new`, and `final-fixed`. These copies do not reliably explain what changed, who changed it, or how to return to a known-good state.

**Version control** records changes to files over time. It gives a project a history that can be inspected and, when appropriate, restored.

## 1.2 Centralized versus distributed version control
A centralized system stores the main history on a central server. A distributed system gives each developer a local repository containing project history. Git is distributed: you can inspect history, create commits, and create branches locally without internet access. A remote host such as GitHub is used to share work, not to make local Git function.

## 1.3 Git versus GitHub
- **Git** is version-control software. It tracks content, commits, branches, and merges.
- **GitHub** is a hosting and collaboration platform. It adds remote repositories, pull requests, reviews, issues, permissions, and automation.

Git can be used without GitHub. Other Git hosting services and self-hosted Git servers exist.

## 1.4 Install Git
On Ubuntu or Debian:
```bash
sudo apt update
sudo apt install git -y
git --version
```
On Windows, install Git for Windows and use Git Bash or PowerShell. On macOS, install Git using supported developer tools or a package manager. Verify with `git --version`.

## 1.5 Configure your identity
Git records a configured name and email in commit metadata. These values are not your GitHub password.
```bash
git config --global user.name "Student One"
git config --global user.email "student@example.com"
git config --global init.defaultBranch main
git config --list --show-origin
```
Use an email address you are comfortable associating with your commits.

## Worked example
1. Ask learners how they currently back up code.
2. Show manually named project copies and discuss the confusion.
3. Explain recorded history and commits.
4. Run `git --version` and inspect configuration.
5. Clarify author identity versus authentication.

## Hands-on lab
Install Git, configure your name and email, then run:
```bash
git --version
git config user.name
git config user.email
git config --global init.defaultBranch
```
**Expected result:** Git prints its version, configured author details, and `main` as the default initial branch.

## Common mistakes
- **Command not found:** Git is not installed or PATH has not refreshed.
- **Wrong commit identity:** Correct it with `git config --global user.name` and `user.email`. Existing commits are not rewritten automatically.
- **Confusing Git and GitHub:** Git manages history; GitHub hosts repositories and collaboration.

## Knowledge check
1. Is GitHub required for a local commit? **No.**
2. What does Git record? **Project history through commits and metadata.**
3. Does `user.email` set your GitHub password? **No.**

## Assignment
Explain Git versus GitHub in your own words. Submit the output of `git --version` and the relevant Git configuration (remove private information before sharing).

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life


## Additional explanations and worked examples

**Estimated study time:** 90 minutes. This is a teaching recommendation, not a technical requirement.

**Before you begin**
- Confirm every learner can open a terminal. On Windows, Git Bash is suitable; on Linux, use the system terminal; on macOS, use Terminal.
- Identify your operating system before choosing installation instructions. Do not assume all commands for installing software are identical.
- Explain that this lesson uses Git locally. A GitHub account is not required for the first exercises.
- Make sure you understand the terms *version*, *change*, *history*, *repository*, and *commit* before continuing.

**How to approach this lesson**
1. Start with a concrete example: a website has a working homepage. A developer edits it and accidentally removes a navigation link.
2. Ask how the developer could identify the previous content if there were no saved history.
3. Explain that a normal file save replaces the previous file contents; version control records a sequence of project states.
4. Distinguish a backup from version control. A backup is a copy for recovery; version control records changes and their relationships over time.
5. Explain that Git is distributed. Each clone has repository history locally. GitHub is a hosted collaboration service, not the Git engine itself.
6. Demonstrate Git version and configuration commands. Explain each output field rather than simply asking learners to copy it.

**Command explanation**
- `git --version`: prints the installed Git version. It does not install or update Git.
- `git config --global user.name "Student One"`: sets the author name in the user's global Git configuration.
- `git config --global user.email "student@example.com"`: sets the author email used in commit metadata.
- `git config --global init.defaultBranch main`: sets the initial branch name for newly initialized repositories. It does not rename branches in repositories that already exist.
- `git config --list --show-origin`: displays effective configuration entries and the files from which they were read. Review the output before sharing it because configuration can contain personal details.

**Verify installation**
Run `git --version`. A successful installation prints a line similar to `git version 2.x.y`; the exact version depends on the installed release. If the command is not found, Git is not available on the current PATH. Install Git using the official instructions for the learner's operating system, reopen the terminal, and retry.

**Guided exercise with expected result**
Each learner must:
1. Run `git --version`.
2. Configure their own name and an email they are permitted to use.
3. Run `git config user.name` and `git config user.email`.
4. Explain that the output is commit author metadata, not login credentials.
5. Run `git config --global init.defaultBranch`.

Expected: Git prints a version; the two identity queries print the configured values; the default-branch query prints `main` if the global setting was applied. If a learner has a different pre-existing configuration, inspect it rather than assuming the command failed.

**Self-check questions**
- If you edit and save a file twice, can a normal editor necessarily show the earlier version? No, not unless another history or backup mechanism exists.
- Can Git create a commit without a GitHub account? Yes.
- Does setting a Git author email authenticate you to GitHub? No.

**Exit ticket**
Write two sentences: one defining Git and one explaining what GitHub adds. Your explanation should make clear that Git and GitHub are not the same thing.