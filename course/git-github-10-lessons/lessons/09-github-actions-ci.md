# LESSON 9 — GITHUB ACTIONS AND CI/CD FUNDAMENTALS
## Automate checks whenever code changes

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

![Lesson 9 visual illustration](../illustrations/lesson-09.svg)

## 9.1 Continuous Integration
**Continuous Integration (CI)** is the practice of frequently integrating changes and validating them with automated checks. A CI workflow can run tests, linters, builds, and security checks when code is pushed or a pull request is opened.

**Continuous Delivery** aims to keep software deployable. **Continuous Deployment** goes further by automatically releasing changes that pass the required process. These terms are related but not interchangeable.

## 9.2 GitHub Actions concepts
- **Workflow:** automated process defined in YAML.
- **Event:** trigger such as push or pull_request.
- **Job:** group of steps that runs on a runner.
- **Runner:** machine executing the job.
- **Step:** individual command or reusable action.
- **Action:** reusable automation unit.

## 9.3 Create a workflow
Create `.github/workflows/ci.yml`:
```yaml
name: Basic CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Show repository files
        run: ls -la

      - name: Validate Python syntax
        run: |
          python -m compileall -q .
```
The `on` section defines triggers. `jobs` defines work. The job runs on an Ubuntu-hosted runner. Checkout makes repository content available. The final step checks Python syntax; it is not a substitute for a full test suite.

## 9.4 Commit and inspect
```bash
git add .github/workflows/ci.yml
git commit -m "ci: add basic GitHub Actions workflow"
git push
```
Open the **Actions** tab. Select the run and inspect each step's logs.

## 9.5 Troubleshoot failures
Read the first meaningful error in the failing step. Check whether the event triggered, YAML indentation is valid, the runner has required tools, and the command works locally. A green workflow means configured checks passed; it does not prove the application is defect-free.

## Security considerations
Use minimal workflow permissions, review third-party actions according to your organization's policy, and store credentials in GitHub Actions secrets or an appropriate secret integration. Never print secrets in logs. Treat pull-request workflows from untrusted forks carefully, especially when workflows could access secrets or write permissions.

## Instructor demonstration
Create the workflow, push it, and show the run in Actions. Introduce a deliberate syntax error in a test branch, observe the failed check, fix it, and push again.

## Hands-on lab
1. Add the workflow above.
2. Push to main or open a PR targeting main.
3. Confirm the workflow starts.
4. Inspect each step's log.
5. Introduce a Python syntax error on a feature branch.
6. Push and observe failure.
7. Fix the error and verify the next run passes.

**Expected result:** learners connect a code change to an automated workflow run and explain the result.

## Common mistakes
- Incorrect YAML indentation: structure depends on whitespace.
- Workflow in wrong path: use `.github/workflows/`.
- No trigger: inspect event and branch filters.
- Assuming green means production-ready: checks only validate what you configure.

## Knowledge check
1. What triggers a workflow? **An event such as push or pull_request.**
2. Where are workflow files stored? **In `.github/workflows/`.**
3. Does a passing workflow prove there are no bugs? **No.**

## Assignment
Build a workflow that runs on pushes and pull requests. Include an automated validation step and submit a successful run plus an explanation of one failure you investigated.

---
**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://foma.life  
#foma.life
