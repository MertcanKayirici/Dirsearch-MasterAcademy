# 58. Contributing and Code Review

## 1. Overview

Open-source projects grow through collaboration.

Dirsearch is maintained through contributions from developers who report bugs, suggest improvements, write code, improve documentation, and review changes.

Contributing to Dirsearch involves more than writing code.

A good contribution should:

- Solve a clearly identified problem.
- Follow the existing architecture.
- Preserve expected behavior.
- Include appropriate tests.
- Follow project conventions.
- Provide clear documentation.
- Be easy for maintainers to review.

This final lesson covers the contribution lifecycle, from identifying an improvement to preparing a pull request.

### Learning Objectives

By the end of this lesson, you should be able to:

- Identify suitable contribution opportunities.
- Understand issues and feature requests.
- Prepare a focused development branch.
- Implement and test a change.
- Write useful commit messages.
- Prepare a pull request.
- Review code for correctness and maintainability.
- Respond to review feedback.
- Understand the responsibilities of an open-source contributor.

---

## 2. Understanding Open-Source Contributions

There are several ways to contribute to Dirsearch.

| Contribution type | Example |
|---|---|
| Bug report | Report incorrect response classification |
| Feature request | Suggest a new discovery capability |
| Bug fix | Correct an existing implementation |
| Feature implementation | Add a supported capability |
| Documentation | Improve usage or API documentation |
| Testing | Add regression tests |
| Code review | Identify issues in a proposed change |
| Maintenance | Improve dependencies or packaging |

Not every contribution requires modifying Python code.

Documentation improvements and reproducible bug reports can be valuable contributions.

### 2.1 Read the Project Before Contributing

Start with the official repository:

https://github.com/maurosoria/dirsearch

Read:

- `README.md`
- `AGENTS.md`
- `CONTRIBUTING.md`, if present in the current checkout
- Relevant files under `docs/`
- Existing tests
- Recent commit history

The repository's current contribution guidance is particularly important because conventions can change.

Do not assume an old tutorial describes the current development process.

---

## 3. Finding a Contribution Opportunity

Before implementing anything, identify a genuine problem or improvement.

### 3.1 Search Existing Issues

Official issue tracker:

https://github.com/maurosoria/dirsearch/issues

Look for:

- Confirmed bugs.
- Reproducible failures.
- Feature requests.
- Documentation gaps.
- Issues marked for investigation.
- Issues that need additional information.

### 3.2 Avoid Duplicate Work

Before starting a feature:

1. Search the issue tracker.
2. Search existing pull requests.
3. Inspect the current implementation.
4. Check the changelog.
5. Verify whether the feature already exists.

A feature may have been implemented recently but not yet documented in older tutorials.

### 3.3 Example: Investigating an Issue

Suppose you discover a report about incorrect filtering behavior.

Your initial investigation should answer:

- Which request backend is affected?
- Which command-line options are involved?
- Can the behavior be reproduced?
- Is it specific to one response type?
- Is there an existing regression test?
- Has the behavior already been corrected?

Do not begin implementation based only on an issue title.

---

## 4. Writing a Good Bug Report

A useful bug report allows another developer to reproduce the problem.

Include:

### 4.1 Title

Use a short description of the failure.

Example:

```text
Incorrect response filtering with a specific request backend
```

### 4.2 Environment

Provide relevant technical information:

```text
Operating System:
Python Version:
Dirsearch Version:
Installation Method:
Request Backend:
```

### 4.3 Steps to Reproduce

Provide the smallest reproducible command or script.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    -w tests/static/wordlist.txt \
    -q
```

Use a local test service or another authorized target.

### 4.4 Expected Behavior

Explain what should happen.

### 4.5 Actual Behavior

Explain what actually happens.

### 4.6 Logs and Error Messages

Include relevant error output.

Remove:

- Authentication tokens.
- Passwords.
- Private infrastructure details.
- Sensitive session information.
- Personal information.

### 4.7 Example Bug Report Structure

```markdown
## Bug Description

Briefly describe the problem.

## Environment

- Operating System:
- Python Version:
- Dirsearch Version:
- Request Backend:

## Steps to Reproduce

1. Start the local test service.
2. Run the reproduction command.
3. Observe the output.

## Expected Behavior

Describe the expected result.

## Actual Behavior

Describe the observed result.

## Additional Information

Include relevant logs and observations.
```

A good report focuses on reproducible technical facts rather than assumptions about the cause.

---

## 5. Understanding Feature Requests

A feature request proposes new functionality.

It should explain the problem before prescribing an implementation.

### 5.1 Example

Imagine a developer wants a new report-processing capability.

A useful request should explain:

**Problem:**

Existing output does not directly support the required downstream workflow.

**Proposed behavior:**

Provide an additional structured representation of results.

**Use case:**

An external application needs to process findings automatically.

**Expected behavior:**

The feature should produce predictable, documented output.

**Compatibility considerations:**

Existing output formats should continue working.

### 5.2 Avoid Vague Requests

Weak:

```text
Add more options to Dirsearch.
```

Better:

```text
Add an option that allows users to select
a specific response classification behavior.
```

The second description provides a clearer problem to investigate.

---

## 6. Preparing Your Development Environment

Before implementing a contribution, create a clean working copy.

### 6.1 Fork the Repository

If you intend to submit changes through GitHub:

1. Open the official Dirsearch repository.
2. Create a fork.
3. Clone your fork locally.

Example:

```bash
git clone https://github.com/YOUR_USERNAME/dirsearch.git
cd dirsearch
```

Replace `YOUR_USERNAME` with your GitHub username.

### 6.2 Add the Upstream Repository

```bash
git remote add upstream https://github.com/maurosoria/dirsearch.git
```

Inspect remotes:

```bash
git remote -v
```

You should have:

- `origin`: your fork.
- `upstream`: the original project.

### 6.3 Update Your Local Branch

```bash
git fetch upstream
git switch master
git pull upstream master
```

This example assumes the repository's target development branch is named `master`.

Always verify the current default branch before using these commands.

### 6.4 Create a Feature Branch

The official project guidelines prefer plain descriptive branch names.

Example:

```bash
git switch -c fix-response-classification
```

Other examples:

```text
fix-dns-resolution
improve-json-reporting
add-request-validation-tests
update-python-api-documentation
```

Avoid automation-specific prefixes such as `codex/`.

---

## 7. Implementing a Contribution

A contribution should be small enough to understand and test.

Before changing code, define:

- The problem.
- The intended behavior.
- The affected components.
- Compatibility requirements.
- Test cases.
- Documentation changes.

### 7.1 Inspect the Relevant Code

Dirsearch's main source areas include:

| Directory | Responsibility |
|---|---|
| `lib/connection/` | HTTP and DNS communication |
| `lib/controller/` | Scan coordination |
| `lib/core/` | Core scanner behavior and settings |
| `lib/parse/` | Parsing and input handling |
| `lib/report/` | Report generation |
| `lib/utils/` | Supporting utilities |
| `lib/view/` | Terminal presentation |
| `tests/` | Automated tests |

Choose the smallest appropriate component.

### 7.2 Follow Existing Conventions

The official development guidance specifies:

- Four-space indentation.
- `snake_case` for functions and variables.
- `PascalCase` for classes.
- Straightforward, modular Python code.
- Small helpers for exception-heavy logic.
- Clean module boundaries.
- Existing flake8 rules from `pyproject.toml`.

Example:

```python
class ResponseProcessor:

    def classify_response(self, status_code):
        if status_code == 200:
            return "success"

        return "other"
```

This is an illustrative helper, not a proposed change to Dirsearch's internal implementation.

### 7.3 Avoid Unnecessary Dynamic Access

The current project guidelines prefer explicit, initialized attributes and typed protocols over unnecessary use of:

```python
getattr()
hasattr()
```

Do not use dynamic attribute access to hide missing initialization or preserve obsolete object structures.

Use explicit adapters when compatibility behavior is genuinely required.

---

## 8. Testing Before Submission

A contribution is not complete simply because the code executes successfully once.

It needs appropriate validation.

### 8.1 Run the Relevant Tests

For request, DNS, and scanner behavior:

```bash
python3 -m unittest \
    tests.connection.test_requester \
    tests.connection.test_dns \
    tests.core.test_scanner
```

### 8.2 Run the Complete Test Suite

```bash
python -m unittest discover -s tests -t .
```

### 8.3 Validate Installation

```bash
python3 -m pip install .
```

This helps verify packaging and console entry points.

### 8.4 Run a CLI Smoke Test

```bash
python3 dirsearch.py \
    -u https://example.com \
    -w tests/static/wordlist.txt \
    -q
```

For development, prefer a local authorized target.

### 8.5 Validate Report Changes

If you modify report generation, inspect the actual report artifact.

Do not rely only on a successful process exit code.

### 8.6 Validate Compatibility-Sensitive Changes

Changes to dependencies, packaging, Docker, or runtime defaults may require additional validation.

The official guidance identifies three release stacks:

- `threaded`
- `async`
- `native-rust`

When modifying Docker release behavior, use the Compose-generated Bake plan described in `AGENTS.md`, and validate every relevant stack.

Do not assume a successful test on one backend guarantees compatibility with the others.

---

## 9. Commit Message Guidelines

A commit message should explain the change clearly.

The current project history favors short imperative messages.

Examples:

```text
Fix async SSL classification and add tests
```

```text
Use PyInstaller spec in GitHub workflows
```

```text
Improve response filtering validation
```

### 9.1 Good Commit Messages

A useful commit message:

- Starts with an action.
- Describes the actual change.
- Avoids unnecessary detail.
- Does not claim more than the commit implements.

### 9.2 Avoid Vague Messages

Weak:

```text
update
```

```text
fix
```

```text
changes
```

Better:

```text
Fix request timeout handling
```

### 9.3 Keep Commits Focused

A single commit should ideally represent one logical change.

Avoid combining:

- An unrelated documentation rewrite.
- A request backend modification.
- A dependency upgrade.
- A report-format redesign.

Separate unrelated changes into different commits.

### 9.4 Inspect Before Committing

```bash
git status
git diff --check
git diff
```

Stage only relevant files:

```bash
git add lib/core/ tests/core/
```

Commit:

```bash
git commit -m "Fix response classification and add tests"
```

---

## 10. Preparing a Pull Request

A pull request (PR) proposes merging your changes into the original repository.

The official README welcomes pull requests and feature requests.

### 10.1 Push Your Branch

```bash
git push -u origin fix-response-classification
```

### 10.2 Create the Pull Request

Open your fork on GitHub.

Choose the option to create a pull request against the original repository.

Verify:

- Base repository: `maurosoria/dirsearch`.
- Base branch: the current upstream development branch.
- Head repository: your fork.
- Compare branch: your feature branch.

### 10.3 Pull Request Title

Use a short descriptive title.

Example:

```text
Fix response classification for filtered results
```

Avoid titles such as:

```text
My changes
```

```text
New update
```

The official guidelines also discourage automation-specific prefixes such as `[codex]`.

### 10.4 Pull Request Description

A useful PR description includes:

1. Problem statement.
2. User-visible effect.
3. Implementation summary.
4. Related issue link, when applicable.
5. Tests performed.
6. Relevant documentation changes.

Example:

```markdown
## Summary

Fixes an issue affecting response classification.

## Changes

- Corrected the classification behavior.
- Added regression tests.
- Updated relevant documentation.

## Testing

- python -m unittest discover -s tests -t .
- CLI smoke test against a local test service.

## Related Issue

Closes #1234
```

Replace the example issue number with a real issue, or remove the section if there is no related issue.

Do not claim tests passed unless you actually ran them.

---

## 11. Understanding Code Review

Code review is the process of examining a proposed change before it is merged.

Reviewers evaluate more than whether the code works in one example.

They consider:

- Correctness.
- Maintainability.
- Compatibility.
- Security.
- Performance.
- Test coverage.
- Documentation.
- Project conventions.

### 11.1 Correctness

Ask:

- Does the implementation solve the reported problem?
- Are edge cases handled?
- Does it preserve existing behavior?
- Are exceptions handled appropriately?

### 11.2 Maintainability

Ask:

- Is the code easy to understand?
- Are responsibilities separated?
- Are function and variable names descriptive?
- Is the implementation unnecessarily complicated?

### 11.3 Compatibility

Ask:

- Does the change affect other request backends?
- Does it change CLI behavior?
- Does it affect the public Python API?
- Are supported Python versions considered?
- Are packaging resources affected?

### 11.4 Security

Ask:

- Are secrets accidentally included?
- Is untrusted response data handled safely?
- Does the change expose sensitive infrastructure information?
- Could it cause unintended network activity?
- Are authorization boundaries preserved?

### 11.5 Testing

Ask:

- Are new tests included?
- Do tests verify actual behavior?
- Are failure cases covered?
- Are relevant regression tests passing?

---

## 12. Reviewing a Pull Request Yourself

Before requesting review, act as your own reviewer.

Inspect the final diff:

```bash
git diff upstream/master...HEAD
```

Check whitespace problems:

```bash
git diff --check
```

Review modified files:

```bash
git status
```

### 12.1 Self-Review Checklist

- [ ] Does the change solve the stated problem?
- [ ] Is the implementation in the correct module?
- [ ] Are naming conventions followed?
- [ ] Are unrelated changes excluded?
- [ ] Are tests included?
- [ ] Do relevant tests pass?
- [ ] Is documentation updated?
- [ ] Are secrets excluded?
- [ ] Are temporary files excluded?
- [ ] Does the PR accurately describe the implementation?

A PR should be understandable without requiring the reviewer to reconstruct your development process.

---

## 13. Responding to Review Feedback

Code review is a collaborative process.

A reviewer may request:

- A different implementation.
- Additional tests.
- Better naming.
- Documentation updates.
- Performance improvements.
- Compatibility changes.

### 13.1 Respond Professionally

Avoid treating technical feedback as a personal criticism.

If the reviewer identifies a real issue, correct it.

If you disagree, explain your reasoning with evidence.

### 13.2 Make the Requested Changes

Update the branch:

```bash
git add .
git commit -m "Address response classification review feedback"
git push
```

The existing pull request will reflect the updated branch.

### 13.3 Keep the Discussion Focused

A useful review response explains:

- What was changed.
- Why it was changed.
- Which tests were added or updated.
- Whether any concern remains unresolved.

Do not claim a review request has been addressed until the corresponding change is actually pushed.

---

## 14. Security and Repository Hygiene

The official project guidance explicitly warns contributors not to commit sensitive information.

Never commit:

- API tokens.
- Passwords.
- Private session artifacts.
- Local virtual environments.
- Cloud benchmark artifacts.
- Private infrastructure details.

### 14.1 Environment Variables

For example, use environment variables for credentials:

```python
import os

token = os.environ.get(
    "DIGITALOCEAN_ACCESS_TOKEN"
)
```

Do not place the actual token in source code, result files, or documentation.

### 14.2 Private Infrastructure Details

Do not expose private:

- Hostnames.
- Machine names.
- SSH targets.
- Provider account information.
- Internal IP addresses.
- Private file paths.
- Runner names.
- Operational topology.

When reporting validation results, describe the generic platform and toolchain rather than disclosing private infrastructure.

### 14.3 Check Your Git Diff

Before committing:

```bash
git diff
```

Inspect staged files too:

```bash
git diff --cached
```

A secret can accidentally enter a commit even when it is not part of the intended implementation.

If a secret has already been committed, deleting it from a later commit does not necessarily remove it from repository history. Treat it as exposed and rotate or revoke it.

---

## 15. Complete Contribution Workflow

The following sequence summarizes the contribution lifecycle.

```text
Identify a Problem
        |
        v
Check Issues and Existing PRs
        |
        v
Understand the Architecture
        |
        v
Fork and Clone
        |
        v
Create a Feature Branch
        |
        v
Implement a Focused Change
        |
        v
Write or Update Tests
        |
        v
Run Validation
        |
        v
Review the Git Diff
        |
        v
Commit and Push
        |
        v
Create Pull Request
        |
        v
Code Review
        |
        v
Address Feedback
        |
        v
Maintainer Decision
```

The final merge decision belongs to the project maintainers.

Submitting a pull request does not guarantee acceptance.

---

## 16. Practical Labs

<badge color="success">Hands-on exercises</badge>

### Lab 01 — Explore the Contribution Process

**Objective:** Understand the project's existing contribution environment.

Tasks:

1. Open the official Dirsearch repository.
2. Read `README.md`.
3. Read `AGENTS.md`.
4. Inspect the issue tracker.
5. Inspect recent pull requests.
6. Identify one bug report or feature request.
7. Explain the problem in your own words.

**Expected result:** A short contribution investigation report.

### Lab 02 — Write a Reproducible Bug Report

**Objective:** Practice technical issue reporting.

Tasks:

1. Identify a harmless reproducible problem in a local test application or your own code.
2. Record the environment.
3. Write minimal reproduction steps.
4. Describe expected behavior.
5. Describe actual behavior.
6. Include relevant sanitized logs.

**Expected result:** A complete example bug report.

### Lab 03 — Prepare a Feature Branch

**Objective:** Practice the Git contribution workflow.

Tasks:

1. Fork the official repository.
2. Clone your fork.
3. Add the upstream remote.
4. Fetch upstream changes.
5. Create a descriptive feature branch.
6. Verify the branch and remotes.

Useful commands:

```bash
git remote -v
git fetch upstream
git branch -a
git switch -c improve-test-documentation
```

**Expected result:** A clean contribution branch.

### Lab 04 — Prepare a Small Contribution

**Objective:** Practice a focused implementation.

Tasks:

1. Select a small documentation or testing improvement.
2. Identify the affected files.
3. Make the change.
4. Add or update tests if necessary.
5. Run the relevant validation commands.
6. Inspect the diff.

**Expected result:** A small, reviewable change.

### Lab 05 — Prepare a Pull Request

**Objective:** Practice communicating a contribution.

Tasks:

1. Write a descriptive commit message.
2. Push your branch.
3. Draft a PR title.
4. Write a summary.
5. Explain the user-visible effect.
6. List the commands you ran.
7. Link the related issue if applicable.

**Expected result:** A complete draft pull request description.

### Lab 06 — Perform a Code Review

**Objective:** Develop reviewer thinking.

Review a small Python change and evaluate:

- Correctness.
- Readability.
- Compatibility.
- Error handling.
- Security.
- Test coverage.
- Documentation.

Write at least three review observations.

**Expected result:** A structured code review with actionable feedback.

---

## 17. Knowledge Check

**Question 1:** What should you do before implementing a reported feature?

A. Immediately rewrite the affected module.  
B. Search existing issues, PRs, and implementation.  
C. Delete unrelated tests.  
D. Change the default branch.

**Question 2:** Which branch naming approach matches current project guidance?

A. `codex/fix-response`  
B. `[codex] response-fix`  
C. `fix-response-classification`  
D. `random-branch-123`

**Question 3:** What should a useful bug report contain?

A. Only a screenshot.  
B. Only the developer's opinion.  
C. Environment, reproduction steps, expected behavior, and actual behavior.  
D. A complete source-code rewrite.

**Question 4:** What should a pull request explain?

A. Only the branch name.  
B. User-visible effect, issue link when applicable, and validation commands.  
C. Only the number of modified files.  
D. Only the developer's experience.

**Question 5:** Which commit style is preferred by current project history?

A. Long paragraphs.  
B. Short imperative messages.  
C. Random identifiers.  
D. Empty messages.

**Question 6:** What should be inspected before committing?

A. Only the README title.  
B. Git status and the diff.  
C. Only the GitHub star count.  
D. Only the Python version.

**Question 7:** What should happen when a reviewer identifies a valid problem?

A. Ignore the feedback.  
B. Delete the pull request immediately.  
C. Address the issue and update the branch.  
D. Remove the tests.

**Question 8:** Which item must not be committed?

A. A relevant regression test.  
B. Updated documentation.  
C. An API token.  
D. A focused source-code change.

**Question 9:** Does submitting a pull request guarantee that a contribution will be merged?

A. Yes.  
B. No.  
C. Only for documentation.  
D. Only for bug fixes.

**Question 10:** Who makes the final merge decision?

A. The contributor automatically.  
B. The local Git installation.  
C. The project maintainers.  
D. The Python interpreter.

---

## 18. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Existing work should be investigated before implementation. |
| 2 | C | The project prefers plain descriptive branch names. |
| 3 | C | Reproducible technical information is essential. |
| 4 | B | PRs should explain the effect and validation performed. |
| 5 | B | Short imperative commit messages match project history. |
| 6 | B | Inspecting status and diffs helps prevent accidental changes. |
| 7 | C | Valid review feedback should be addressed. |
| 8 | C | Secrets must never be committed. |
| 9 | B | Maintainers decide whether a PR is accepted. |
| 10 | C | The project maintainers make the final decision. |

---

## 19. Key Takeaways

- Contributions can include code, tests, documentation, and bug reports.
- Investigate existing issues and pull requests before starting work.
- A good bug report must be reproducible.
- Feature requests should describe the problem and expected behavior.
- Use descriptive feature branch names.
- Keep commits focused and use short imperative messages.
- Test changes before submitting them.
- Pull requests should explain user-visible effects and list validation commands.
- Code review evaluates correctness, maintainability, compatibility, security, and tests.
- Respond to review feedback with evidence and focused changes.
- Never commit credentials, session artifacts, or private infrastructure details.
- Maintainers make the final merge decision.

---

## 20. References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Repository Guidelines (AGENTS.md)](https://github.com/maurosoria/dirsearch/blob/master/AGENTS.md)
- [Dirsearch — Issues](https://github.com/maurosoria/dirsearch/issues)
- [Dirsearch — Pull Requests](https://github.com/maurosoria/dirsearch/pulls)
- [Dirsearch — Contributors](https://github.com/maurosoria/dirsearch/blob/master/CONTRIBUTORS.md)
- [GitHub — About Pull Requests](https://docs.github.com/en/pull-requests)
- [GitHub — Fork a Repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [Git — Branching](https://git-scm.com/docs/git-branch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>