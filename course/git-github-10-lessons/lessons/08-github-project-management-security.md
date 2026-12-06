# LESSON 8 — GITHUB PROJECT MANAGEMENT AND REPOSITORY SECURITY
## Organize work and protect the codebase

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

![Lesson 8 visual illustration](../illustrations/lesson-08.svg)

## 8.1 Issues make work visible
A GitHub **Issue** can represent a bug, task, feature request, question, or improvement. A useful issue explains context, expected behavior, actual behavior (for bugs), acceptance criteria, and evidence.

Example:
```text
Title: Add input validation to registration form
Problem: The form accepts an empty email address.
Expected: Reject empty or invalid email addresses.
Acceptance criteria:
- Empty email is rejected.
- Invalid email format is rejected.
- A clear validation message is shown.
```

## 8.2 Organize work
Use labels to categorize work (`bug`, `documentation`, `good first issue`). Use milestones to group work toward a release or deadline. GitHub Projects can organize issues and pull requests in table or board views.

A simple workflow is **Todo → In Progress → In Review → Done**. Define statuses clearly so the team shares the same understanding.

## 8.3 Permissions and least privilege
Give each person only the access needed for their role. Review collaborators and teams periodically. Use protected branches or repository rules to require PRs, reviews, and passing checks where appropriate. Exact settings depend on repository visibility, plan, and organization policy.

## 8.4 Protect secrets
Never commit passwords, API keys, access tokens, private SSH keys, cloud credentials, or production connection strings. A private repository is not a secret manager.

Use environment variables for local configuration and a suitable secrets manager or GitHub Actions secrets for automation. Commit a safe example such as `.env.example`, not a real `.env`.

Example `.gitignore`:
```gitignore
.env
.env.*
!.env.example
*.pem
*.key
__pycache__/
.venv/
node_modules/
```
If a secret is committed, assume it may be exposed: revoke or rotate it immediately. Removing it from the latest file does not erase it from Git history or copies already made.

## Instructor demonstration
Create an issue with acceptance criteria, label it, add it to a project board, and link it to a PR. Show repository access and branch protection settings. Explain why private does not mean safe for secrets.

## Hands-on lab
1. Create two issues: one bug and one feature.
2. Add labels and assign owners.
3. Create a project board with four statuses.
4. Add the issues to the board.
5. Create a `.gitignore` file with the patterns above.
6. Demonstrate a branch protection rule if available.
**Expected result:** visible work items and a basic security baseline.

## Common mistakes
- Vague issues: include context and acceptance criteria.
- Giving everyone admin access: apply least privilege.
- Committing real environment files: ignore them and use safe examples.
- Assuming deletion removes a leaked credential: rotate/revoke immediately.

## Knowledge check
1. What is an issue for? **Tracking bugs, features, and tasks.**
2. Does a private repository guarantee a committed token is safe? **No.**
3. What follows a credential leak? **Revoke or rotate it immediately and investigate exposure.**

## Assignment
Create a project board with at least five issues, labels, owners, and acceptance criteria. Add a `.gitignore` and explain how the repository avoids storing secrets.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life


## Instructor preparation and lesson delivery

**Suggested duration:** 90 minutes. **Prerequisite:** access to a GitHub repository. Project board features and branch protection options can vary by account plan and organization policy; demonstrate only controls visible in the training repository.

**Teach issue quality**
An issue is a record of work, not just a short title. A useful issue answers:
- What problem or opportunity is being addressed?
- What behavior is expected?
- What is happening now, if reporting a bug?
- What conditions prove the work is complete?
- Is there a screenshot, log, or reproduction step that helps?

**Instructor demonstration — create an issue**
1. Open the repository's **Issues** tab.
2. Choose **New issue**.
3. Enter a specific title such as `Validate empty email address`.
4. Describe the current behavior and expected behavior.
5. Add acceptance criteria as a checklist.
6. Create the issue.
7. Add a label and assignee if those controls are available.

Explain labels categorize work; assignees identify responsibility; milestones group work toward a release; Projects provide a view of work items. A project board is an organizational aid, not a replacement for clear issue descriptions.

**Example acceptance criteria**
- Empty email is rejected.
- Invalid email format is rejected.
- A useful error message is displayed.
- Valid email continues through the intended flow.

**Demonstrate a simple workflow**
Create or use columns named Todo, In Progress, In Review, and Done. Explain the entry and exit condition for each:
- Todo: accepted work not yet started.
- In Progress: an owner is actively working on it.
- In Review: a pull request is ready for review or checks.
- Done: acceptance criteria are met and the change is integrated.

**Repository access and least privilege**
Explain that permissions should match the work required. Read access allows viewing and cloning; write access allows pushing changes; maintain/admin capabilities can change repository settings and access. Exact permission labels depend on whether the repository belongs to a personal account or an organization. Do not grant administrative access just for convenience.

**Secrets: exact distinction**
A `.gitignore` rule prevents matching untracked files from being added accidentally. It does not remove a file already tracked by Git, and it does not erase secrets from history. If a credential has been committed or exposed, revoke/rotate it first. Then remove it from the repository and assess history and downstream copies. A private repository does not make committed credentials safe.

Example `.gitignore`:
```gitignore
.env
.env.*
!.env.example
*.pem
*.key
__pycache__/
.venv/
node_modules/
```
Explain each pattern. `.env` and `.env.*` ignore environment files; the exception keeps the safe example file; `*.pem` and `*.key` ignore common key file extensions; the directory rules ignore common generated/dependency folders. Project requirements may require additional entries.

**Demonstrate that ignore does not untrack**
If a file is already tracked, adding it to `.gitignore` does not stop Git tracking it. In a disposable repo, demonstrate:
```bash
git ls-files .env
git rm --cached .env
git status
```
Only use this if `.env` is actually tracked. `git rm --cached` removes it from the index but leaves the local file. It does not revoke an exposed credential or erase past commits.

**Lab and expected evidence**
Learners create two issues with acceptance criteria, apply labels, assign owners where available, add them to a project view if available, and add a `.gitignore` file. They submit issue links and the contents of the ignore file, with no secrets.

**Assessment**
Ask: “Does adding a leaked token to .gitignore make the token safe?” Correct answer: no; revoke or rotate it immediately. Ask learners to explain why least privilege reduces the impact of mistakes and compromised accounts.