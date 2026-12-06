# LESSON 10 — GIT BEST PRACTICES, SECURITY, AND FINAL PROJECT
## Bring the complete workflow together in a realistic team exercise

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

![Lesson 10 visual illustration](../illustrations/lesson-10.svg)

## 10.1 A professional daily workflow
1. Read the task and acceptance criteria.
2. Update local `main`.
3. Create a branch for one focused change.
4. Make small changes and test locally.
5. Review the diff.
6. Commit with a meaningful message.
7. Push the branch.
8. Open a pull request.
9. Respond to review and automated checks.
10. Merge according to repository policy and clean up the branch.

## 10.2 Commit and branch conventions
Example branch names:
```text
feature/add-login
fix/handle-empty-input
docs/update-installation
chore/upgrade-dependencies
```
Use concise messages that describe intent. Keep commits focused. No single branching strategy fits every team; small teams may use short-lived feature branches and frequent integration, while release-driven teams may need release branches.

## 10.3 Ignore generated and sensitive files
```gitignore
.env
.env.*
!.env.example
*.log
*.pem
*.key
node_modules/
dist/
build/
.venv/
__pycache__/
```
Adapt the file to the project. Do not ignore files required to build or run the application.

## 10.4 Security checklist
- Never commit credentials or private keys.
- Use least-privilege repository and workflow permissions.
- Require review and automated checks for important branches.
- Maintain dependencies and review dependency changes.
- Rotate credentials immediately if exposed.
- Treat logs, screenshots, and copied terminal output as possible disclosure channels.
- Review third-party Actions and their permissions.

## 10.5 Final capstone: collaborate on a shared project
**Scenario:** Your team maintains a documentation website for an internal DevOps tool. Add features without directly changing protected `main`.

**Roles:** Maintainer creates the repository, defines rules, reviews and merges PRs. Contributors add installation, troubleshooting, and usage guides, plus a CI workflow.

**Required tasks**
1. Create a GitHub repository with a README.
2. Add `.gitignore` and a contribution guide.
3. Create at least three issues with acceptance criteria.
4. Each contributor creates a feature branch.
5. Each contributor makes at least two focused commits.
6. Push branches and open pull requests.
7. Review another learner's PR.
8. Resolve one deliberately created merge conflict.
9. Add a GitHub Actions workflow to validate the repository.
10. Merge approved changes and inspect final history.

**Acceptance criteria**
- Work is stored in the shared GitHub repository.
- Contributors use branches rather than committing directly to `main`.
- PRs contain useful descriptions.
- At least one peer review is recorded.
- A merge conflict is resolved and documented.
- CI runs successfully.
- No credentials or private keys are committed.
- Commit history is understandable and focused.

## Instructor assessment rubric

| Area | Points |
|---|---:|
| Repository setup and structure | 10 |
| Branches and meaningful commits | 15 |
| Remote synchronization | 10 |
| PR quality and peer review | 20 |
| Conflict resolution | 15 |
| Issues and project organization | 10 |
| CI workflow | 10 |
| Security and documentation | 10 |
| **Total** | **100** |

## Final reflection
Ask each learner to explain the path from a local file edit to an approved, tested change merged into the shared repository. Learners should justify why each stage exists, not merely recite commands.

## Final knowledge check
1. Why create a feature branch? **To isolate a focused change from the shared integration branch.**
2. Why review a staged diff? **To confirm exactly what will be committed.**
3. Why use a PR? **To discuss, review, and validate changes before integration.**
4. Why protect secrets? **A leaked credential can grant unauthorized access even if the repository is private.**
5. What does CI add? **Repeatable automated validation of changes.**

## Course completion
Learners complete the course when they can independently create a repository, manage project history, branch and merge safely, collaborate through PRs, protect repository contents, and interpret an automated CI run.

**Understand the change. Review the change. Deliver the change safely.**

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life
