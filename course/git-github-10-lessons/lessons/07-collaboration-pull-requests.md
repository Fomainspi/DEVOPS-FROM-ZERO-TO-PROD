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

## Worked example
Use two GitHub accounts with the required repository permissions, or work in pairs where one person owns the repository. One contributor creates a branch and pull request. Another contributor reviews it, requests a small change, and approves after the update.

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


## Additional explanations and worked examples

**Estimated study time:** 100 minutes. **Prerequisite:** GitHub repository and basic remote commands from Lesson 6.

**Clarify the workflow**
A pull request is a proposal to merge changes from a source branch into a target branch. It is not itself a Git command. The source branch contains proposed work; the target branch is where the team proposes to integrate it. Reviewers inspect the diff and discuss the change before merge.

**Worked example — branch to pull request**
In a clone of the class repository:
```bash
git switch main
git pull
git switch -c feature/update-readme
echo "Contribution exercise" >> README.md
git diff
git add README.md
git commit -m "docs: add contribution exercise"
git push -u origin feature/update-readme
```
Explain each command and verify the branch name before pushing. Then on GitHub:
1. Open the repository.
2. Select the prompt to compare/open a pull request, or open **Pull requests → New pull request**.
3. Set the base branch to `main` and compare branch to `feature/update-readme`.
4. Inspect the changed files.
5. Enter a clear title and description: what changed, why it changed, and how it was tested.
6. Create the pull request.
7. Add a reviewer if the repository and permissions allow it.

**Reviewing**
Open **Files changed**. Check whether the change matches the stated purpose, whether it introduces unrelated edits, whether tests or documentation are needed, and whether secrets or unsafe changes appear. A useful comment identifies the exact issue and suggests a constructive next step. “This is bad” is not actionable review feedback.

**Responding to review**
If a reviewer requests a change, update the same feature branch:
```bash
# Edit the requested file first
git diff
git add README.md
git commit -m "docs: clarify contribution instructions"
git push
```
The existing pull request updates automatically because it tracks that branch.

**Fork workflow**
Explain the distinction:
- A collaborator with write permission may create a branch directly in the shared repository.
- A contributor without write permission commonly forks the repository to their own account, clones their fork, and proposes changes back to the original repository through a pull request.
- `origin` usually points to the contributor's fork; `upstream` commonly points to the original project.

Example:
```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/PROJECT.git
git remote -v
git fetch upstream
```
Use the real source repository URL. Do not assume the learner has permission to push to the original project.

**Merge and branch cleanup**
Only merge after required reviews and checks pass and the target branch is correct. GitHub may offer merge, squash, or rebase options depending on repository settings. Explain the selected policy before clicking. Delete a feature branch only after verifying the PR was merged and no further work depends on it.

**Troubleshooting**
- No PR prompt: open Pull requests → New pull request and choose source/target manually.
- No reviewer available: repository permissions or team setup may not allow assigning one; ask a repository maintainer or another authorized collaborator to review.
- PR says no changes: confirm the pushed branch and target branch are correct.
- Push rejected: fetch and integrate according to the team's policy; do not overwrite shared work.

**Assessment**
Every learner opens one PR and reviews a peer's PR. A complete submission includes a meaningful title, purpose, test information, and at least one specific review comment.