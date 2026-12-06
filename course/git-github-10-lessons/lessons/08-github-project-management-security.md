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
