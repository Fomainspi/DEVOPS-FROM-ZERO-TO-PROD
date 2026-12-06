# Git & GitHub — From Version Control Fundamentals to Professional Team Collaboration

**Level:** Beginner to Intermediate  
**Duration:** 10 lessons  
**Format:** Hands-on training  
**Training provider:** Foundation of Mastering Automation (FOMA)  
**Trainer:** William Foma  
**Website:** https://foma.life

## Welcome to the course

Software development involves continuous change. Developers add features, fix defects, update documentation, and maintain applications over time. When several people work on the same project, they need a reliable way to track changes, preserve history, work independently, and combine contributions safely.

**Git** is a distributed version-control system. It records changes in a project and allows developers to inspect and manage its history. **GitHub** is a platform for hosting Git repositories and collaborating through remote repositories, pull requests, code reviews, issues, access controls, and automation.

This course starts with the fundamentals and progressively builds the workflow used by software teams. You will create repositories, stage and commit changes, use branches, resolve merge conflicts, recover from mistakes, synchronize with GitHub, review pull requests, organize project work, protect sensitive information, and create a basic continuous-integration workflow.

## What you will learn

By completing the course, you should be able to:

- Explain version control and distinguish Git from GitHub.
- Create and manage local Git repositories.
- Understand the working tree, staging area, and repository history.
- Create meaningful commits and inspect project history.
- Create branches, merge changes, and resolve conflicts.
- Choose appropriate commands to undo or recover changes.
- Connect local repositories to GitHub and synchronize changes.
- Collaborate through pull requests and code reviews.
- Use issues and repository settings to organize and protect work.
- Create and troubleshoot a basic GitHub Actions CI workflow.
- Complete a collaborative project using a professional Git workflow.

## Before you begin

You need:
- A computer running Windows, macOS, or Linux.
- Git installed and available from a terminal.
- A text editor.
- Internet access for Lessons 6–10.
- A GitHub account for the individual collaboration exercises.

On Windows, Git Bash is recommended for the shell commands in this course. On macOS and Linux, use Terminal. PowerShell can run Git commands, but some file and shell commands may use different syntax.

Check that Git is installed:

```bash
git --version
```

Configure the name and email that Git will record in your commits. Use your own permitted details:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

Verify your configuration:

```bash
git config user.name
git config user.email
```

The configured email is commit metadata; it is not your GitHub password or an authentication credential.

## Course roadmap

1. [Introduction to Git and Version Control](lessons/01-introduction-version-control.md)
2. [Working with Local Git Repositories](lessons/02-local-repositories.md)
3. [Staging, Commits, and Project History](lessons/03-staging-commits-history.md)
4. [Branching and Merging](lessons/04-branching-merging.md)
5. [Undoing Changes, Stashing, and Tags](lessons/05-undoing-and-tags.md)
6. [GitHub and Remote Repositories](lessons/06-github-and-remotes.md)
7. [Team Collaboration and Pull Requests](lessons/07-collaboration-pull-requests.md)
8. [GitHub Project Management and Repository Security](lessons/08-github-project-management-security.md)
9. [GitHub Actions and CI/CD Fundamentals](lessons/09-github-actions-ci.md)
10. [Git Best Practices, Security, and Final Project](lessons/10-best-practices-capstone.md)

## How to study each lesson

1. Read the explanation and understand the vocabulary before running commands.
2. Follow the command examples in order, from the directory specified in the lesson.
3. Read the expected result and compare it with your terminal.
4. Complete the hands-on lab independently.
5. Use the troubleshooting section when your result differs from the expected result.
6. Answer the knowledge-check questions and complete the assignment.

Command examples are shown without a terminal prompt so they can be copied. Replace example values such as `USERNAME`, `PROJECT`, or `COMMIT_ID` with the values from your own repository. Do not type placeholder values literally.

A code block labelled `bash` contains terminal commands. Blocks labelled `yaml`, `text`, or another language may represent file contents or sample output; follow the surrounding instructions to know whether to save them in a file.

## Important safety practices

- Check your current directory with `pwd` and your repository state with `git status` before changing files.
- Inspect `git diff` and `git diff --staged` before committing.
- Use a disposable practice repository for exercises involving destructive or recovery commands.
- Never commit passwords, access tokens, private keys, or production secrets.
- Do not use `git reset --hard` or `git push --force` as a shortcut for fixing errors. Understand the consequences first.
- If command output differs from the lesson, stop and investigate rather than continuing blindly.

## Final collaborative project

In Lesson 10, you will work with other learners on a shared documentation project. The team will organize tasks, assign responsibilities, create feature branches, commit changes, submit pull requests, review contributions, resolve conflicts where needed, and verify automated checks.

The goal is not simply to memorize commands. It is to understand how Git and GitHub help a team make changes safely, transparently, and collaboratively.

---

**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
*Understand. Automate. Deliver.*
