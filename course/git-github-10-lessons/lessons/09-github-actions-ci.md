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


## Instructor preparation and lesson delivery

**Suggested duration:** 100 minutes. **Prerequisite:** GitHub repository, ability to push a branch, and basic YAML familiarity is helpful but not required.

**Explain the automation vocabulary**
- **Workflow:** the YAML-defined automation process.
- **Event:** what starts the workflow, such as a push or pull request.
- **Job:** a unit of work within a workflow.
- **Runner:** the machine that executes a job.
- **Step:** an individual command or action within a job.
- **Action:** a reusable unit that can be referenced by a workflow.

CI means changes are integrated frequently and validated automatically. Continuous Delivery aims to keep software in a deployable state. Continuous Deployment automatically releases qualifying changes. A workflow that only runs syntax checks is a CI example; it is not a complete deployment pipeline.

**Explain the YAML file location**
GitHub Actions workflow files must be stored in the repository under `.github/workflows/` and use YAML file extensions such as `.yml` or `.yaml`.

**Create the exact training workflow**
Create `.github/workflows/ci.yml` with:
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
Explain line by line:
- `name` is the workflow's display name.
- `on` lists events that trigger it.
- `push` runs when commits are pushed to main.
- `pull_request` runs for pull requests targeting main.
- `jobs` starts the job definitions.
- `validate` is the job's identifier; it can be named differently.
- `runs-on` selects a GitHub-hosted Ubuntu runner.
- `steps` are executed in order.
- `actions/checkout@v4` checks out repository content into the runner workspace.
- `ls -la` lists files, including hidden entries.
- `python -m compileall -q .` asks Python to compile Python source files under the current directory quietly. It checks syntax compilation; it does not execute application tests or prove behavior is correct.

**Commit and trigger**
```bash
git add .github/workflows/ci.yml
git diff --staged
git commit -m "ci: add basic GitHub Actions workflow"
git push
```
Open the repository's **Actions** tab. Select the workflow and open the run. Show the event, job, each step, logs, and final pass/fail status.

**Controlled failure exercise**
In a disposable feature branch, add a Python file with a deliberate syntax error, commit, and open a pull request. Confirm the workflow runs for the PR and fails at the validation step. Correct the syntax, commit, and push again. The pull request should receive a new workflow run. Do not deliberately break the main branch in a shared training repository.

**Troubleshooting**
- No run appears: confirm workflow file path, YAML syntax, event type, and branch filter.
- YAML parse error: check indentation and colon/list structure. YAML indentation is meaningful.
- Command not found: verify runner image and tool availability; hosted runner images change over time.
- Workflow passes but app is broken: explain that only configured checks ran. Add real unit/integration tests for stronger validation.
- Pull request from fork cannot access secrets: this is an intentional security restriction in many GitHub contexts; do not weaken it casually.

**Security explanation**
Use least-privilege workflow permissions. Review third-party actions and pinning policy with the organization. Do not print tokens or secrets. Treat untrusted pull-request code carefully, especially when workflows have write permissions or access to secrets.

**Assessment**
Learners explain what event started their run, which runner executed it, which step performed validation, and why a green result does not prove the application is bug-free.