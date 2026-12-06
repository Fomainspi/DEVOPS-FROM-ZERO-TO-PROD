# LESSON 7 — TEAM COLLABORATION AND PULL REQUESTS
## Contribute through review instead of directly changing shared code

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

![Lesson 7 visual illustration](../illustrations/lesson-07.svg)

## 7.1 Why pull requests?
A **pull request (PR)** proposes that changes from one branch be integrated into another. It gives teammates a place to discuss code, request changes, run checks, and approve work before merging. A PR is a GitHub collaboration workflow, not a Git command.

## 7.2 Branch-based team workflow
1. Start from an up-to-date `main`.
2. Create a short-lived feature branch.
3. Make focused changes and commits.
4. Push the branch.
5. Open a pull request targeting `main`.
6. Respond to feedback and push updates.
7. Merge after required reviews and checks.
8. Delete the feature branch when no longer needed.

```bash
git switch main
git pull
git switch -c feature/update-readme
# edit files
git add README.md
git commit -m "docs: improve project overview"
git push -u origin feature/update-readme
```

## 7.3 Forks and upstream
A **fork** is a GitHub-hosted copy of another repository under your account. It is common in open-source contribution.
```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/PROJECT.git
git remote -v
git fetch upstream
```
`origin` usually points to your fork; `upstream` points to the source repository.

## 7.4 Review a pull request
Review correctness, readability, tests, security, scope, and whether the change solves the stated issue. Useful feedback is specific and respectful. On GitHub, open **Files changed**, comment on relevant lines, and submit a review according to repository rules.

## 7.5 Keep a branch current
If the target branch advances, fetch and integrate changes using the team's agreed merge or rebase policy. Avoid force-pushing shared branches without coordination. If force-pushing your own feature branch is necessary, understand the impact and prefer `--force-with-lease` over blind `--force`.

## Instructor demonstration
Use two learner accounts or a trainer-owned repository. One learner creates a branch and PR. Another reviews, requests a small change, and approves after the update.

## Hands-on team lab
- Create a shared repository.
- Assign a maintainer and contributors.
- Each contributor creates a feature branch and changes a separate file.
- Each opens a PR.
- Reviewers comment on at least one PR.
- Contributors respond and update branches.
- Maintainer merges approved PRs.

**Expected result:** learners experience a complete contribution and review cycle.

## Common mistakes
- Committing directly to protected main: use a feature branch.
- Opening a PR before pushing: push the branch first.
- Ignoring review feedback: discuss and address comments.
- Merging without checking tests: inspect PR checks and repository policy.

## Knowledge check
1. Is a PR a Git command? **No.**
2. What is a fork? **A hosted copy under another account or namespace.**
3. Why review code? **To improve correctness, maintainability, security, and shared understanding.**

## Assignment
Submit a PR to the class repository with a clear title, description, and reviewer. Review another learner's PR with at least one useful comment.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life
