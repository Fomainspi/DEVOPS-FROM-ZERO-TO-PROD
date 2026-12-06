# DAY 5 — GITHUB AND PROFESSIONAL COLLABORATION
## Remote Repositories, Authentication, Pull Requests, Reviews, Issues, Security and CI

**Program:** DevOps From Zero to Production — Part 1  
**Training provider:** Foundation of Mastering Automation (FOMA)  
**Trainer:** William Foma  
**Website:** https://foma.life

> **FOMA learning principle:** Code is not ready for integration simply because it runs on one developer's laptop. Share it, review it, test it and protect the delivery process.

## 1. Day 5 overview

Day 4 taught Git's local version-control model. Day 5 focuses on GitHub as a remote hosting and collaboration platform and on how teams use Git safely together.

### Learning outcomes

By the end of Day 5, you should be able to:

- explain local and remote repositories;
- create and configure a GitHub repository;
- connect an existing local repository to GitHub;
- authenticate using HTTPS credentials or SSH keys;
- clone, fetch, pull and push;
- understand remote-tracking and upstream branches;
- resolve common synchronization problems safely;
- explain forks and Pull Requests;
- open, review and merge a Pull Request;
- use Issues and Projects to organize work;
- apply branch protection and least-privilege practices;
- avoid committing and exposing secrets;
- create a basic GitHub Actions workflow;
- investigate a failed workflow;
- complete a team-based collaboration exercise.

### Suggested session plan

| Activity | Time |
|---|---:|
| GitHub concepts and repository setup | 20 min |
| Remote operations and authentication | 25 min |
| Pull Requests, reviews and Issues | 25 min |
| Actions and security | 20 min |
| Team lab and review | 20 min |
| **Total** | **110 min** |

## 2. What is a remote repository?

A local repository lives on your computer. A remote repository is another copy of a Git repository available through a network, commonly hosted on GitHub.

GitHub provides a place for a team to share commits, branches and releases. It also provides collaboration tools such as Pull Requests, Issues, branch rules and Actions.

### Illustration: local and remote repositories

\`\`\`text
            GITHUB
       Remote Repository
          /    |    \\\\
         /     |     \\\\
        v      v      v
     Dev A   Dev B   Dev C
     Local   Local   Local
     Repo    Repo    Repo
\`\`\`

Each developer can commit locally. The team synchronizes changes with the remote repository.

**Important:** A local commit is not automatically on GitHub. It must be pushed.

## 3. Create a GitHub repository

Visit https://github.com and sign in.

Create a repository:

1. Select the plus (+) menu.
2. Choose **New repository**.
3. Enter a name such as foma-github-lab.
4. Choose Public or Private.
5. Add a README if desired.
6. Create the repository.

### Public versus private

- **Public:** The repository can be viewed by anyone.
- **Private:** Access is limited to authorized users and collaborators.

Visibility is not a substitute for security. Never commit passwords, private keys or production credentials to either type of repository.

### Repository page concepts

A GitHub repository typically contains:

- Code: files and folders.
- Issues: tasks, bug reports and feature requests.
- Pull requests: proposed changes for review.
- Actions: automated workflows.
- Settings: repository access and configuration.

## 4. Connect a local repository to GitHub

Create a local project:

\`\`\`bash
mkdir foma-github-lab
cd foma-github-lab
git init
git branch -M main
echo "# FOMA GitHub Lab" > README.md
git add README.md
git commit -m "docs: add initial README"
\`\`\`

Add the GitHub repository as a remote:

\`\`\`bash
git remote add origin https://github.com/USERNAME/foma-github-lab.git
\`\`\`

Replace USERNAME with your GitHub username.

Inspect remote configuration:

\`\`\`bash
git remote -v
\`\`\`

### What is origin?

origin is the conventional name for the default remote. It is a local nickname, not a special server or GitHub account.

The remote URL tells Git where the remote repository is located.

Push the local main branch:

\`\`\`bash
git push -u origin main
\`\`\`

The -u option sets the upstream relationship so later pushes and pulls can usually omit the remote and branch arguments.

## 5. Authentication: HTTPS and SSH

GitHub must verify that you are allowed to access a repository.

### HTTPS

An HTTPS remote looks like:

\`\`\`text
https://github.com/USERNAME/REPOSITORY.git
\`\`\`

For Git operations over HTTPS, GitHub does not accept your normal GitHub account password. Use a supported credential flow, such as Git Credential Manager/browser sign-in, or a personal access token where appropriate.

Never paste a token into a public issue, commit, README or shell command that may be saved in history.

### SSH

An SSH remote looks like:

\`\`\`text
git@github.com:USERNAME/REPOSITORY.git
\`\`\`

SSH uses a key pair:

- Private key: stays on your computer and must be protected.
- Public key: can be added to your GitHub account.

Generate an Ed25519 key:

\`\`\`bash
ssh-keygen -t ed25519 -C "student@example.com"
\`\`\`

Start the SSH agent and add the key (commands may differ by operating system):

\`\`\`bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
\`\`\`

Display the public key so you can add it to GitHub:

\`\`\`bash
cat ~/.ssh/id_ed25519.pub
\`\`\`

Add the public key in GitHub account settings under SSH and GPG keys. Never upload or share the private key.

Test the connection:

\`\`\`bash
ssh -T git@github.com
\`\`\`

Change a repository's remote URL if needed:

\`\`\`bash
git remote set-url origin git@github.com:USERNAME/foma-github-lab.git
git remote -v
\`\`\`

## 6. Clone, fetch, pull and push

These four operations are essential for daily collaboration.

### Clone

Clone creates a local copy of a remote repository and its history:

\`\`\`bash
git clone https://github.com/USERNAME/foma-github-lab.git
cd foma-github-lab
\`\`\`

### Fetch

Fetch downloads new remote objects and updates remote-tracking references. It does not automatically merge those changes into your current branch.

\`\`\`bash
git fetch origin
\`\`\`

Inspect remote branches:

\`\`\`bash
git branch --all
git log --oneline --graph --decorate --all
\`\`\`

### Pull

Pull fetches and integrates remote changes into the current branch. The integration method depends on configuration and command options.

A cautious fast-forward-only example:

\`\`\`bash
git pull --ff-only origin main
\`\`\`

If local and remote histories have diverged, this command stops instead of creating a merge commit. Inspect the history and decide on an integration strategy.

### Push

Push sends local commits to the remote:

\`\`\`bash
git push origin main
\`\`\`

### Illustration

\`\`\`text
LOCAL REPOSITORY                   GITHUB
       |                              |
       |---------- git push --------->|
       |                              |
       |<--------- git fetch ---------|
       |                              |
       |<------ git pull / integrate -|
\`\`\`

| Command | Main purpose |
|---|---|
| git clone | Copy a remote repository locally |
| git fetch | Download remote objects and references |
| git pull | Fetch and integrate remote changes |
| git push | Upload local commits |

## 7. Remote-tracking and upstream branches

A remote-tracking branch is a local reference that records the last fetched state of a branch on a remote.

For example:

- main: local branch.
- origin/main: remote-tracking reference for the remote's main branch.

These references can differ.

Inspect:

\`\`\`bash
git branch -vv
git branch --all
\`\`\`

When you run:

\`\`\`bash
git push -u origin main
\`\`\`

Git sets the upstream relationship for the local branch.

After this, the following may be sufficient:

\`\`\`bash
git push
git pull
\`\`\`

## 8. Push a feature branch

Use a feature branch rather than making every change directly on main.

\`\`\`bash
git switch main
git pull --ff-only origin main
git switch -c feature/health-check
\`\`\`

Make a change:

\`\`\`bash
mkdir -p docs
echo "Health check endpoint: GET /health" > docs/health-check.md
git add docs/health-check.md
git commit -m "docs: add health-check documentation"
\`\`\`

Push the branch:

\`\`\`bash
git push -u origin feature/health-check
\`\`\`

The branch is now available on GitHub.

## 9. Pull Requests

A Pull Request (PR) is a GitHub collaboration feature that proposes integrating changes from one branch into another.

A PR gives the team a place to inspect a diff, discuss the design, request changes, approve the work and check automated results.

### PR workflow illustration

\`\`\`text
           TASK / ISSUE
                |
                v
          FEATURE BRANCH
                |
                v
          CODE + COMMITS
                |
                v
              PUSH
                |
                v
          PULL REQUEST
                |
                v
         REVIEW + DISCUSSION
                |
                v
           AUTOMATED CI
                |
          +-----+-----+
          |           |
         PASS        FAIL
          |           |
          v           v
        MERGE      FIX AND PUSH
          |
          v
         MAIN
\`\`\`

### Create a Pull Request

After pushing your feature branch:

1. Open the repository on GitHub.
2. Select the Pull Requests tab.
3. Select New Pull Request.
4. Choose base: main.
5. Choose compare: feature/health-check.
6. Review the diff.
7. Add a meaningful title and description.
8. Create the Pull Request.

### Example PR description

\`\`\`markdown
## Summary
Adds documentation for the application health endpoint.

## Why
Operators need a clear way to understand the health check.

## Testing
- Reviewed the endpoint documentation.
- Verified the documented route and response.

## Risks
Documentation-only change.

## Checklist
- [x] Changes are focused
- [x] No credentials added
- [x] Documentation reviewed
\`\`\`

A good PR explains what changed, why it changed, how it was tested and what risks or operational considerations exist.

## 10. Code review

A code review is a structured examination of proposed changes.

Reviewers should examine:

- correctness;
- tests and test coverage;
- readability;
- security;
- performance;
- maintainability;
- operational impact;
- unnecessary complexity.

### Review communication

Good review feedback is specific and respectful.

Example:

\`\`\`text
Could we validate this input before using it?
That would prevent unexpected values from reaching
the application command.
\`\`\`

Avoid personal criticism. Review the code and its behavior, not the person.

A reviewer may:

- approve the PR;
- comment without approving;
- request changes.

After updates are pushed to the same feature branch, the PR updates automatically.

## 11. Issues and Projects

### GitHub Issues

Issues track work such as:

- bugs;
- features;
- documentation;
- technical debt;
- operational tasks.

A useful issue includes:

\`\`\`text
Title: Login endpoint returns an error

Problem:
Users cannot log in with valid credentials.

Steps to reproduce:
1. Open the login page.
2. Enter valid credentials.
3. Submit the form.

Expected behavior:
The user should be authenticated.

Acceptance criteria:
- Valid credentials are accepted.
- Invalid credentials return a clear error.
- Automated tests cover both cases.
\`\`\`

### GitHub Projects

Projects help teams organize and track work.

A simple Kanban board:

\`\`\`text
+----------+-------------+--------+------+
| TO DO    | IN PROGRESS | REVIEW | DONE |
+----------+-------------+--------+------+
| Login    | About page  | API    | Setup|
| Tests    | Contact     |        |      |
+----------+-------------+--------+------+
\`\`\`

Keep tasks small, measurable and connected to the work they describe.

## 12. Branch protection and repository permissions

A production branch should not depend only on developer discipline.

Repository rules can require:

- Pull Requests before changes are merged;
- one or more approving reviews;
- successful automated checks;
- resolution of review conversations;
- restrictions on direct pushes.

Use least privilege: give each collaborator only the access required for their work.

Common repository roles include Read, Triage, Write, Maintain and Admin. The available capabilities depend on the repository context and GitHub plan.

## 13. GitHub Actions: first CI workflow

GitHub Actions automates tasks in response to repository events.

Common CI tasks include:

- checking out code;
- installing dependencies;
- running tests;
- linting;
- scanning dependencies;
- building an application.

### CI illustration

\`\`\`text
       PUSH / PULL REQUEST
                |
                v
         GITHUB ACTIONS
                |
                v
          CHECKOUT CODE
                |
                v
         INSTALL DEPENDENCIES
                |
                v
           RUN TESTS
                |
           +----+----+
           |         |
          PASS      FAIL
           |         |
           v         v
       Continue    Investigate
                   and fix
\`\`\`

### Create a small Python example project

\`\`\`bash
mkdir foma-actions-lab
cd foma-actions-lab
git init
git branch -M main

cat > app.py <<'EOF'
def add(a, b):
    return a + b
EOF

cat > test_app.py <<'EOF'
from app import add

def test_add():
    assert add(2, 3) == 5
EOF

cat > requirements.txt <<'EOF'
pytest
EOF
\`\`\`

Create the workflow directory:

\`\`\`bash
mkdir -p .github/workflows
\`\`\`

Create .github/workflows/ci.yml:

\`\`\`yaml
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: pytest -q
\`\`\`

Commit and push this project to a GitHub repository. The workflow runs on pushes to main and on Pull Requests targeting main.

**Teaching note:** The action references shown here are examples. In production, verify action publishers, pin trusted actions to immutable commit SHAs where required by your security policy, and review workflow permissions.

### Understand the YAML

| Field | Meaning |
|---|---|
| name | Workflow name |
| on | Events that trigger the workflow |
| push | Run when a matching branch receives a push |
| pull_request | Run for matching Pull Request events |
| jobs | Work to be executed |
| runs-on | Runner environment |
| steps | Ordered actions or commands |
| uses | Invoke an existing action |
| run | Execute shell commands |

### Inspect a workflow run

1. Open the GitHub repository.
2. Select Actions.
3. Select the Python CI workflow.
4. Open a run.
5. Inspect the job and its steps.
6. Read the first meaningful error if a step fails.

Do not assume every red run is a code defect. Check dependency installation, Python version, paths, environment variables, permissions and test output.

## 14. GitHub security and secrets

Never commit:

- passwords;
- API tokens;
- cloud access keys;
- private SSH keys;
- production database credentials;
- certificates containing private keys.

Use repository/environment secrets or an approved external secret manager for CI/CD credentials.

### .gitignore example

\`\`\`gitignore
.env
.env.*
!.env.example
*.pem
*.key
credentials.json
node_modules/
.terraform/
*.tfstate
*.tfstate.*
\`\`\`

Remember: .gitignore only prevents matching untracked files from being added by normal Git workflows. It does not erase an already committed file or secret from history.

If a credential is committed:
1. revoke or rotate it immediately;
2. investigate exposure and access;
3. remove the secret from current files;
4. follow an approved history-cleanup procedure if necessary;
5. enable preventive secret scanning.

History cleanup does not replace credential rotation.

### Workflow permissions

Use the minimum permissions needed by an Actions workflow. For example, a workflow that only checks out and tests code generally should not receive write access to repository contents.

## 15. Collaboration best practices

Use focused branches:

\`\`\`text
main
 ├── feature/login
 ├── feature/health-check
 ├── fix/api-timeout
 └── docs/deployment-guide
\`\`\`

Use consistent commit messages:

\`\`\`text
feat: add health endpoint
fix: handle missing configuration
docs: update deployment guide
test: add API health checks
ci: add Python test workflow
refactor: simplify deployment script
\`\`\`

Keep Pull Requests small and understandable. Communicate breaking changes and operational risks. Keep the main branch in a known-good state through review and automated checks.

## 16. Hands-on project — FOMA team collaboration lab

### Scenario

Your team has been asked to build a small company website. Developers must work independently and submit their work for review.

### Team roles

| Role | Responsibility |
|---|---|
| Team leader | Creates repository and manages integration |
| Developer 1 | Homepage |
| Developer 2 | About Us page |
| Developer 3 | Contact page |
| Reviewer | Reviews changes and checks the workflow |

For a small class, the reviewer can be the team leader.

### Project structure

\`\`\`text
company-website/
├── README.md
├── index.html
├── about.html
├── contact.html
├── style.css
├── .gitignore
└── .github/
    └── workflows/
        └── ci.yml
\`\`\`

### Team workflow

**Team leader**

1. Create a GitHub repository.
2. Add an initial README.
3. Share the repository URL with the team.
4. Add collaborators with appropriate permissions.
5. Protect main where the repository settings and plan allow.

**Each developer**

1. Clone the repository.
2. Create a feature branch.
3. Create the assigned page.
4. Stage and commit the changes.
5. Push the feature branch.
6. Open a Pull Request.
7. Respond to review comments.

**Reviewer / team leader**

1. Inspect the Pull Request diff.
2. Check file names, content and quality.
3. Review automated checks.
4. Request changes or approve.
5. Merge approved work.
6. Confirm the final content on main.

### Required final outcome

The team should have a GitHub repository containing all pages, reviewable Pull Requests, at least one Issue, a working CI workflow and a documented release.

## 17. Troubleshooting common GitHub problems

### Authentication failed

Inspect the remote URL:

\`\`\`bash
git remote -v
\`\`\`

For SSH:

\`\`\`bash
ssh -T git@github.com
\`\`\`

Check that the correct account, SSH key or HTTPS credential is being used.

### Permission denied

Check:
- repository access;
- collaborator role;
- remote URL;
- account or SSH key in use;
- whether the repository belongs to an organization with additional policies.

### Remote already exists

\`\`\`bash
git remote -v
\`\`\`

Update the URL if required:

\`\`\`bash
git remote set-url origin NEW_REMOTE_URL
\`\`\`

### Push rejected: non-fast-forward

This means the remote branch contains commits not included in your local branch.

First inspect:

\`\`\`bash
git fetch origin
git log --oneline --graph --decorate --all
\`\`\`

Then integrate the remote changes using an agreed strategy.

For example, when appropriate for the branch:

\`\`\`bash
git pull --rebase origin main
\`\`\`

Resolve any conflicts, test, and push again.

Do not force-push blindly, especially to shared branches.

### Pull Request conflict

Update your feature branch from the target branch using the team's merge or rebase policy, resolve conflicts locally, test and push the updated feature branch.

### GitHub Actions failure

Inspect:
1. The failed job and step.
2. The first meaningful error in the log.
3. Runtime and dependency versions.
4. Working directory and file paths.
5. Environment variables and permissions.
6. Test output and exit status.

Fix the cause and push a correction.

## 18. Independent practical challenges

**Challenge A — Remote synchronization**
1. Create a repository on GitHub.
2. Push a local commit.
3. Edit README on GitHub.
4. Fetch the remote update.
5. Inspect the difference.
6. Integrate the update safely.

**Challenge B — Feature Pull Request**
1. Clone a repository.
2. Create a feature branch.
3. Add a file.
4. Commit and push.
5. Open a PR.
6. Request a review.
7. Update the PR following feedback.

**Challenge C — Issue tracking**
1. Create an Issue describing a bug.
2. Add reproduction steps and acceptance criteria.
3. Link the relevant Pull Request.
4. Close the issue when the work is completed.

**Challenge D — CI troubleshooting**
1. Create the Python CI workflow.
2. Push a passing test.
3. Introduce a deliberate failing assertion.
4. Push the failure.
5. Inspect Actions logs.
6. Fix the assertion and push again.
7. Confirm a successful run.

**Challenge E — Security review**
1. Inspect the repository for sensitive files.
2. Add appropriate patterns to .gitignore.
3. Verify no credentials are committed.
4. Explain what to do when a secret has already been pushed.

## 19. Knowledge check

1. What is a remote repository?
2. What does origin represent?
3. What does git push -u origin main do?
4. What is the difference between HTTPS and SSH remotes?
5. Why must the SSH private key remain private?
6. What does clone do?
7. What does fetch do?
8. What does pull do?
9. What is a remote-tracking branch?
10. What is an upstream branch?
11. What is a Pull Request?
12. What is the difference between a fork and a clone?
13. What should a good PR description contain?
14. What is a code review?
15. What are GitHub Issues used for?
16. What is a GitHub Project?
17. Why protect the main branch?
18. What is GitHub Actions?
19. What is a workflow runner?
20. What should you investigate after a failed workflow?
21. Why is .gitignore not a complete secrets solution?
22. What should happen immediately after a credential is exposed?
23. Why should workflow permissions be limited?
24. Why should developers avoid force-pushing shared branches?

### Answer key

1. A Git repository hosted separately from the local working repository.
2. The conventional nickname for a default remote.
3. Pushes main and sets its upstream tracking relationship.
4. HTTPS uses a supported HTTPS credential flow; SSH uses an SSH key pair.
5. Anyone with the private key may be able to authenticate as its owner.
6. Creates a local copy of a remote repository and its history.
7. Downloads remote objects and updates remote-tracking references without integrating into the current branch.
8. Fetches and integrates remote changes.
9. A local reference to the last fetched state of a remote branch.
10. The remote branch a local branch tracks by default for push/pull.
11. A proposal to review and integrate branch changes.
12. Fork creates a hosted copy under an account; clone downloads a repository locally.
13. What changed, why, how tested, risks and deployment impact.
14. An examination of proposed code changes.
15. Bugs, features, tasks and follow-up work.
16. A way to organize and track work.
17. To require review and checks before important changes are integrated.
18. GitHub's workflow automation platform.
19. The environment that executes workflow jobs.
20. The failed step, meaningful error, dependencies, paths, versions, environment and permissions.
21. It does not remove secrets already tracked or committed.
22. Revoke or rotate the credential and investigate exposure.
23. To reduce the impact of compromised workflows.
24. It can rewrite shared history and disrupt collaborators.

## 20. Day 5 completion checklist

- [ ] I can create a GitHub repository.
- [ ] I can connect a local repository to GitHub.
- [ ] I understand HTTPS and SSH authentication.
- [ ] I can clone, fetch, pull and push.
- [ ] I understand remote-tracking and upstream branches.
- [ ] I can push a feature branch.
- [ ] I can open and describe a Pull Request.
- [ ] I can review and respond to code feedback.
- [ ] I can create and manage Issues.
- [ ] I understand Projects and branch protection.
- [ ] I can create a basic GitHub Actions workflow.
- [ ] I can inspect a failed workflow.
- [ ] I understand repository secrets and least privilege.
- [ ] I have completed the team collaboration lab.

## 21. Day 4 and Day 5 — Full Git program coverage

| Subject | Day |
|---|---|
| Version control and Git concepts | 4 |
| Installation and configuration | 4 |
| Repository initialization and cloning | 4 |
| Working tree, staging and commits | 4 |
| Status, diff, log, show and blame | 4 |
| HEAD and commit history | 4 |
| Branch creation, switching and deletion | 4 |
| Fast-forward and three-way merges | 4 |
| Merge conflicts and recovery | 4 |
| Restore, reset, revert and stash | 4 |
| Tags and semantic versioning | 4 |
| .gitignore and secret-handling basics | 4 |
| GitHub repositories and remotes | 5 |
| HTTPS and SSH authentication | 5 |
| Push, fetch, pull and upstream tracking | 5 |
| Forks and Pull Requests | 5 |
| Code review and branch protection | 5 |
| Issues and Projects | 5 |
| GitHub Actions and basic CI | 5 |
| Collaboration security and final team project | 5 |

## 22. What comes next?

With Git and GitHub understood, learners are ready to study how applications are packaged and delivered using containers.

The next module in the existing course roadmap is **Day 6 — Python for DevOps**, followed by the Docker and CI/CD modules.

---

**Foundation of Mastering Automation (FOMA)**  
**William Foma — DevOps Trainer**  
https://www.foma.life

*Learn • Practice • Build • Advance*
