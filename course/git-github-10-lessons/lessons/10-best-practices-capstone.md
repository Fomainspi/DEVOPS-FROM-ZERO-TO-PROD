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


## Instructor preparation and final capstone delivery

**Suggested duration:** 120–150 minutes, or split across two class sessions. **Prerequisite:** Lessons 1–9.

**Capstone scenario**
A small team maintains documentation for an internal DevOps tool. The team must make improvements without allowing every contributor to commit directly to the shared `main` branch. Learners will simulate a professional collaboration workflow.

**Before class**
- Create a training repository and confirm learners have the access needed for their assigned roles.
- Decide whether learners will work in one shared repository or forks. Do not assume all learners have write permission.
- If branch protection or required reviews are unavailable on the account plan, enforce the review rule manually as a classroom procedure and explain the limitation.
- Prepare three issues: improve installation guide, add troubleshooting guide, and document usage examples.
- Ensure no real secrets or production credentials are used.

**Role definitions**
- Maintainer: owns repository settings, reviews proposed work, and merges approved pull requests.
- Contributor: takes an assigned issue, creates a branch, makes changes, commits, pushes, and opens a PR.
- Reviewer: inspects the PR and gives specific feedback. One learner may perform more than one role in a small class, but the responsibilities should remain clear.

**Contributor workflow**
```bash
git switch main
git pull
git switch -c docs/installation-guide
# Create or edit the assigned documentation file
git status
git diff
git add docs/installation.md
git diff --staged
git commit -m "docs: add installation guide"
git push -u origin docs/installation-guide
```
Explain that the file path must match the file the learner actually created. The comment line is instructional, not a command. Each learner must create at least two focused commits and push the branch before opening a PR.

**Pull request requirements**
Each PR must state:
- Which issue or task it addresses.
- What was changed.
- Why the change is needed.
- How it was checked.
- Any known limitations.

Reviewers must inspect the diff, check spelling and technical accuracy, identify missing steps, and confirm no secrets were added. A reviewer should leave at least one useful comment or explicitly state that no changes are requested and why.

**Conflict-resolution exercise**
Have two contributors edit the same line in a shared training file on separate branches. Merge one PR first. The second PR may now require conflict resolution. Explain that the conflict is not a Git failure: it is a decision that requires understanding the intended content. The contributor resolves it, removes conflict markers, stages the result, commits, pushes, and updates the PR.

**CI requirement**
Use the workflow from Lesson 9. The final repository should show a successful workflow run for the final PR or main branch. Learners must identify the run and explain what it validates.

**Final acceptance criteria**
- Repository contains a README and clear documentation structure.
- At least three issues exist with useful acceptance criteria.
- Each contributor uses a feature branch.
- Each contributor creates at least two focused commits.
- PRs contain a clear summary and test/verification note.
- Peer review is recorded.
- At least one merge conflict is resolved and explained.
- CI workflow runs and passes after fixes.
- No credentials, private keys, or real secrets are committed.
- Final history can be read and understood.

**Scoring rubric — 100 points**
| Assessment area | Points | Evidence |
|---|---:|---|
| Repository structure and README | 10 | Files and clear project description |
| Issues and acceptance criteria | 10 | Three actionable issues |
| Branches and commits | 15 | Focused branches and commit messages |
| Remote synchronization | 10 | Successful push/pull |
| Pull request quality | 15 | Clear PR description and linked issue |
| Peer review | 10 | Useful review feedback |
| Conflict resolution | 10 | Resolved file and explanation |
| CI workflow | 10 | Successful run and explanation |
| Security and documentation | 10 | No secrets; useful .gitignore and documentation |
| **Total** | **100** | |

**Instructor debrief**
Ask each learner to narrate the complete path: issue → branch → file edit → staged diff → commit → push → pull request → review → automated check → merge. Ask what could go wrong at each stage and how they would detect it.

**Individual final assessment**
Each learner, without copying another learner's terminal session, must:
1. Explain Git versus GitHub.
2. Initialize or clone a repository.
3. Stage and commit a change.
4. Create and switch branches.
5. Merge a branch and explain a conflict.
6. Explain restore, reset, and revert differences.
7. Push and pull changes.
8. Open or describe a pull request review.
9. Explain how to avoid committing secrets.
10. Explain what the course CI workflow validates and what it does not validate.

**Course completion standard**
A learner passes the practical course when they meet the instructor's announced passing threshold and can independently complete the core workflow. The instructor should set the threshold before assessment; this course does not assume a particular institutional grading policy.