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

## Instructor demonstration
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
