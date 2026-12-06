# Git & GitHub — From Version Control Fundamentals to Professional Team Collaboration

**Level:** Beginner to Intermediate  
**Duration:** 10 lessons  
**Format:** Hands-on training  
**Trainer:** William Foma  
**Training provider:** Foundation of Mastering Automation (FOMA)  
**Website:** https://foma.life

## Course introduction

Modern software development is rarely the work of one person. Developers work in teams, build applications, introduce new features, fix bugs, modify existing code, and release new versions of software.

As projects grow, teams need reliable answers to important questions:

- Who modified a file, and what changed?
- How can a team recover an earlier working version?
- How can multiple developers work on the same project without overwriting one another?
- How can code from different contributors be combined safely?
- How can changes be reviewed before they become part of the application?
- How can sensitive information be protected?
- How can code be tested automatically whenever a change is submitted?

**Git** is a distributed version-control system that records project history and helps developers manage changes. **GitHub** is a hosting and collaboration platform built around Git. It provides remote repositories, pull requests, code review, issues, permissions, and automation.

This course takes learners from the fundamentals of version control to a practical team workflow. Learners create local repositories, make commits, work with branches, resolve conflicts, publish repositories, collaborate through pull requests, protect project contents, and create a basic CI workflow with GitHub Actions.

## Training philosophy

> **Understand the concept, see the demonstration, execute the commands, solve the problem, and explain the result.**

Every lesson contains learning objectives, explanations, terminal demonstrations, visual illustrations, guided labs, common mistakes, knowledge checks, and assignments.

## Course roadmap

- [Lesson 1: Introduction to Git and Version Control](lessons/01-introduction-version-control.md)
- [Lesson 2: Working with Local Git Repositories](lessons/02-local-repositories.md)
- [Lesson 3: Staging, Commits, and Project History](lessons/03-staging-commits-history.md)
- [Lesson 4: Branching and Merging](lessons/04-branching-merging.md)
- [Lesson 5: Undoing Changes, Stashing, and Tags](lessons/05-undoing-and-tags.md)
- [Lesson 6: GitHub and Remote Repositories](lessons/06-github-and-remotes.md)
- [Lesson 7: Team Collaboration and Pull Requests](lessons/07-collaboration-pull-requests.md)
- [Lesson 8: GitHub Project Management and Repository Security](lessons/08-github-project-management-security.md)
- [Lesson 9: GitHub Actions and CI/CD Fundamentals](lessons/09-github-actions-ci.md)
- [Lesson 10: Git Best Practices, Security, and Final Project](lessons/10-best-practices-capstone.md)

## Learning outcomes
By the end, learners should be able to explain Git and GitHub, manage local history, stage and commit, branch and merge, recover safely, synchronize remote repositories, collaborate through PRs, organize work, protect secrets, and build a basic CI workflow.

## How to use this course
- Follow lessons in sequence.
- Type commands in your own terminal.
- Use a practice repository for destructive exercises.
- Compare your output with expected results.
- Complete each assignment before moving forward.
- Never use real passwords, tokens, API keys, or private keys in exercises.

## Course capstone
The final project simulates a small engineering team collaborating on a shared documentation project using issues, branches, commits, pull requests, reviews, conflict resolution, and CI.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
*Understand. Automate. Deliver.*


## Instructor delivery guide and environment requirements

### Who this course is for
This course is designed for learners who are new to Git or have used a few commands but need to understand the complete workflow. Basic computer use and the ability to create and edit files are required. Prior Git experience is not required. Basic terminal familiarity is helpful but will be taught through the exercises.

### Required learner environment
Every learner should have:
- A computer with a supported current version of Windows, macOS, or Linux.
- Git installed and available in a terminal.
- A text editor for creating and editing files.
- Internet access for GitHub lessons 6–10.
- A GitHub account for individual remote-repository and pull-request exercises. If a learner cannot create an account, the instructor must arrange a supervised shared-repository or paired exercise; do not ask learners to share passwords.

**Terminal guidance:** On Windows, use Git Bash for the shell commands in this course. PowerShell can run many Git commands, but shell syntax and file-creation commands can differ. On macOS and Linux, use Terminal. Commands are shown without a prompt character so learners can copy them directly. Run commands from the directory stated in each exercise.

### Instructor preparation checklist
Before starting the course:
1. Install and verify Git on the instructor computer.
2. Prepare a text editor and a projector or screen-sharing setup.
3. Create a disposable practice directory and verify that learners can write files in it.
4. Configure Git author name and email on the instructor computer.
5. Create a GitHub training repository with no production credentials or confidential data.
6. Decide whether learners will collaborate as repository collaborators or use forks. Confirm permissions before class.
7. Test the GitHub Actions example in a separate test repository before teaching it.
8. Keep a clean copy of the starter files so the lab can be restarted if a learner's repository becomes confused.

### Suggested course schedule
The duration of each class depends on learner pace. A practical starting point is one 90–100 minute session per lesson, with Lesson 10 delivered in a longer session or split into two sessions. Allow additional time for learners who are new to command-line work. The schedule is a planning recommendation, not a requirement of Git.

| Lesson | Main practical outcome |
|---|---|
| 1 | Git installed and author identity configured |
| 2 | Local repository created and files staged |
| 3 | Multiple meaningful commits and readable history |
| 4 | Feature branch merged and conflict resolved |
| 5 | Safe use of restore, reset, revert, stash, and tags |
| 6 | Local repository published and synchronized with GitHub |
| 7 | Pull request opened, reviewed, and updated |
| 8 | Issues organized and repository content protected |
| 9 | GitHub Actions validation workflow passing |
| 10 | Team capstone completed and assessed |

### How command examples are presented
Code blocks labelled `bash` are terminal commands intended to be entered in the order shown. Replace values written as placeholders, such as `USERNAME`, `ORIGINAL-OWNER`, `PROJECT`, or `COMMIT_ID`, with real values from the learner's own GitHub repository or terminal output. Do not type angle-bracket placeholder text as if it were a real account or commit identifier.

Code blocks labelled `text`, `yaml`, or another language are examples of file contents or output; they are not shell commands unless the lesson explicitly says to save or execute them. Comments beginning with `#` inside command examples explain a step and are not commands to execute.

### Accuracy and safety rules for learners
- Read the current directory and Git status before making changes.
- Inspect `git diff` and `git diff --staged` before committing.
- Use a disposable practice repository for exercises involving `reset`, `restore`, and conflict creation.
- Never commit passwords, access tokens, private keys, or production secrets.
- Never use `git push --force` or `git reset --hard` just to make an error disappear. Understand the effect first.
- If a command's output differs from the expected result, stop and inspect it. Do not continue blindly to the next command.

### Teaching method for every lesson
1. State the learning objectives and explain the reason the topic is used in software teams.
2. Explain new vocabulary before introducing commands.
3. Demonstrate each command and interpret its output.
4. Let learners repeat the command in their own practice repository.
5. Use the guided lab to verify the expected state.
6. Troubleshoot errors using status, logs, and evidence rather than guessing.
7. Finish with the knowledge check and assignment.

### Course scope
This course covers core Git usage, GitHub remote repositories, pull requests, repository organization and security basics, and a basic GitHub Actions CI workflow. It does not claim to be a complete reference for every Git command, every GitHub feature, advanced release engineering, production deployment, or organization-specific security policy. Those topics depend on project needs and platform configuration and can be taught as follow-on modules.
