# 23. Best Practices and Safe Usage

## Introduction

Dirsearch is a powerful web path discovery tool. Like any security testing tool, its effectiveness depends not only on technical knowledge but also on how responsibly it is used.

A poorly configured scan can generate excessive traffic, affect application performance, trigger security alerts, or disrupt services.

Professional security testing requires more than discovering directories and files. It requires authorization, planning, controlled execution, accurate analysis, and responsible reporting.

This lesson covers the best practices for using Dirsearch safely and effectively.

> **Core principle:** Only scan systems that you own or have explicit permission to test.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain why authorization is required before scanning.
- Define an appropriate scan scope.
- Configure scans to minimize unnecessary traffic.
- Select appropriate wordlists and extensions.
- Avoid common scanning mistakes.
- Handle sensitive information responsibly.
- Interpret findings without making unsupported assumptions.
- Produce clear and reproducible security reports.

---

## 1. Authorization and Legal Boundaries

Before running Dirsearch, establish whether you are authorized to interact with the target.

A publicly accessible website is not automatically an authorized testing target.

### 1.1 What Is Authorization?

Authorization is explicit permission from the system owner or another party with appropriate authority to conduct security testing.

Authorization should define:

- Which domains and IP addresses can be tested
- Which applications and environments are included
- Which testing techniques are permitted
- When testing can take place
- Which request rates are acceptable
- Which actions are prohibited
- Who should be contacted if an issue occurs

### 1.2 Define the Scope

A scan scope identifies the exact systems that may be tested.

Example:

| Scope item | Example |
|---|---|
| Target domain | `lab.example.com` |
| Environment | Staging |
| Allowed activity | Directory and file discovery |
| Excluded systems | Production applications |
| Testing window | Approved maintenance period |
| Request limit | 5 requests per second |
| Contact | Security testing coordinator |

Never assume that permission for one domain automatically includes its subdomains, related infrastructure, or third-party services.

### 1.3 Use Authorized Lab Environments

For learning and experimentation, prefer:

- Local applications
- Intentionally vulnerable virtual machines
- Training platforms
- Dedicated security labs
- Systems explicitly provided for testing

This allows you to understand tool behavior without affecting unrelated systems.

---

## 2. Plan Before Scanning

Do not start every scan with the same command and configuration.

The appropriate configuration depends on the target, the testing objective, and the permitted scope.

### Pre-scan checklist

| Question | Why it matters |
|---|---|
| Is the target authorized? | Establishes legal permission. |
| Is the target in scope? | Prevents testing unrelated systems. |
| What is the objective? | Helps select appropriate scan parameters. |
| Which wordlist is suitable? | Reduces irrelevant requests. |
| Which extensions are relevant? | Improves discovery accuracy. |
| Are rate limits defined? | Prevents excessive traffic. |
| Is authentication required? | Ensures the test reflects the intended access level. |
| Where will results be stored? | Supports documentation and analysis. |

### Define the objective

Examples of reasonable objectives in an authorized assessment:

- Identify publicly accessible application paths.
- Discover forgotten directories.
- Identify exposed backup files.
- Review accessible static resources.
- Compare authenticated and unauthenticated application behavior.

A clearly defined objective prevents unnecessary scanning.

---

## 3. Use Appropriate Wordlists

Wordlist selection directly affects scan quality.

A large wordlist is not automatically better. It may produce more requests without providing more useful information.

### 3.1 Choose Relevant Wordlists

Consider the target's characteristics:

- Application technology
- Programming language
- Framework
- Operating system
- Expected resource naming conventions
- Assessment objective

For example, a PHP application may benefit from a wordlist containing PHP-related paths and filenames.

### 3.2 Avoid Unnecessary Extensions

Only include extensions that make sense for the target.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js
```

Adding unrelated extensions increases the number of generated requests.

### 3.3 Prefer Focused Discovery

A focused wordlist can provide more useful results than an extremely large, unrelated dictionary.

Good wordlist management involves:

- Removing duplicate entries
- Reviewing irrelevant paths
- Selecting technology-specific entries
- Keeping wordlists organized
- Recording the wordlist used in each assessment

---

## 4. Control Request Volume

One of the most important operational considerations is request volume.

Dirsearch can generate many HTTP requests. Excessive traffic may affect the target application.

### 4.1 Understand Concurrency

Dirsearch uses asynchronous mode by default on supported Python versions. The `-t` / `--threads` option controls the number of separated brute-force processes.

Higher concurrency can improve performance, but it can also increase pressure on the target.

### 4.2 Use Conservative Settings

For an authorized lab, a controlled example is:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -t 5 \
  --max-rate 5 \
  --timeout 10 \
  --retries 1
```

The values shown are illustrative, not universal recommendations. Always follow the target owner's testing limits.

### 4.3 Use Delays When Appropriate

The `--delay` option introduces a delay between requests.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  --delay 0.5
```

### 4.4 Respect HTTP 429

HTTP 429 means the server is limiting requests.

When this happens:

1. Stop increasing request volume.
2. Reduce the request rate.
3. Follow the target owner's rate-limit policy.
4. Confirm whether testing can continue.
5. Document the behavior.

For URL-list scanning, Dirsearch also supports:

```bash
--skip-on-status 429
```

This can skip a target when the specified status code is encountered.

**Important:** Do not attempt to evade rate limits or security controls without explicit authorization.

---

## 5. Avoid Unnecessary Recursion

Recursive discovery can significantly increase the number of requests.

When Dirsearch discovers a directory, it may continue searching inside that directory.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -r \
  --max-recursion-depth 2
```

### Best practices

- Enable recursion only when it supports the assessment objective.
- Set a reasonable maximum depth.
- Exclude irrelevant subdirectories.
- Monitor the scan's request volume.
- Avoid recursively scanning large areas without a clear reason.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -r \
  --max-recursion-depth 2 \
  --exclude-subdirs media/,images/,css/
```

Recursive discovery should be intentional, not automatic for every assessment.

---

## 6. Use Authentication Responsibly

Authenticated discovery can reveal resources that are not accessible to anonymous visitors.

However, authentication introduces additional responsibilities.

### Best practices

- Use dedicated test accounts.
- Obtain permission for authenticated testing.
- Use accounts with the minimum necessary privileges.
- Avoid sharing passwords and session tokens.
- Verify session expiration behavior.
- Keep credentials outside public repositories.
- Remove sensitive information from reports.

Example using a test account:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  --auth testuser:testpassword \
  --auth-type basic
```

Use placeholder credentials in documentation and examples.

Never commit real credentials, cookies, API keys, or authentication tokens to Git repositories.

---

## 7. Manage Request Headers and User Agents

Custom headers can change how a web application processes requests.

Use them only when required by the authorized testing scenario.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -H "X-Test-Environment: authorized-assessment"
```

### User-Agent considerations

A User-Agent identifies the client application to the server.

Dirsearch supports:

```text
--user-agent
--random-agent
```

A random User-Agent does not provide anonymity and should not be treated as a security or privacy mechanism.

For reproducible assessments, using a consistent and clearly identified testing User-Agent may be preferable when permitted by the target owner.

---

## 8. Analyze Results Carefully

Discovery results require interpretation.

A response does not always mean that a resource is accessible or sensitive.

### 8.1 Do Not Rely Only on Status Codes

| Status | What to investigate |
|---|---|
| 200 | Verify that the response contains the expected resource. |
| 301 / 302 | Inspect the redirect destination. |
| 401 | Determine whether authentication is required. |
| 403 | Investigate the access restriction without assuming the resource is confirmed. |
| 404 | Consider whether the application uses custom error handling. |
| 429 | Respect rate limiting. |
| 5xx | Investigate server-side errors and potential service impact. |

### 8.2 Verify Findings

For each interesting result:

1. Review the complete URL.
2. Inspect the HTTP status.
3. Compare response size.
4. Examine response content when authorized.
5. Check redirect behavior.
6. Determine whether the response is a real resource or a generic application response.

### 8.3 Avoid Unsupported Conclusions

For example:

```text
/admin/ returned HTTP 403.
```

This observation alone does not prove that the directory contains an administrative interface.

A professional report distinguishes between:

- Observed behavior
- Verified findings
- Possible explanations
- Unconfirmed assumptions

---

## 9. Handle Sensitive Data Carefully

During discovery, you may encounter information that should not be publicly shared.

Examples include:

- Configuration files
- Backup archives
- Database exports
- Authentication tokens
- Session identifiers
- Internal application information
- Personal information

### Responsible handling

- Do not download or inspect sensitive data beyond the authorized scope.
- Do not publish discovered credentials.
- Do not upload sensitive responses to public repositories.
- Restrict access to assessment reports.
- Follow the organization's evidence-handling requirements.
- Notify the responsible contact through the approved reporting channel.

Finding an exposed resource does not automatically authorize accessing or downloading its contents.

---

## 10. Save and Document Scan Results

A professional assessment should be reproducible.

Record the configuration used during the scan.

Example:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e php,html,js \
  -w wordlist.txt \
  --max-rate 5 \
  -O json \
  -o assessment-report.json
```

### Recommended assessment metadata

| Field | Description |
|---|---|
| Assessment ID | Unique identifier for the test |
| Target | Authorized target |
| Date and time | Scan execution time |
| Dirsearch version | Tool version |
| Wordlist | Wordlist used |
| Extensions | Selected extensions |
| Request settings | Rate, timeout, retries |
| Authentication | Anonymous or authorized test account |
| Output format | JSON, CSV, HTML, etc. |
| Findings | Relevant verified observations |

### Example report structure

```text
Assessment/
├── README.md
├── configuration/
│   └── scan-settings.txt
├── reports/
│   ├── results.json
│   └── results.html
└── notes/
    └── findings.md
```

Do not store credentials or session tokens in the report directory.

---

## 11. Common Mistakes to Avoid

| Mistake | Why it is problematic | Better practice |
|---|---|---|
| Scanning without permission | Unauthorized activity | Confirm authorization first |
| Ignoring scope | May affect unrelated systems | Define allowed targets |
| Using enormous wordlists unnecessarily | Generates excessive traffic | Select focused wordlists |
| Setting excessive concurrency | May overload services | Follow approved request limits |
| Enabling deep recursion without a reason | Expands scan scope and volume | Set a depth limit |
| Ignoring HTTP 429 | Disregards server rate limits | Reduce request rate |
| Assuming HTTP 200 means success | May be a soft 404 | Inspect response content |
| Treating every 403 as a confirmed directory | Can produce false conclusions | Verify findings |
| Publishing raw reports | May expose sensitive information | Sanitize and restrict reports |
| Changing many settings simultaneously | Makes troubleshooting difficult | Change one variable at a time |

---

## 12. Professional Scanning Workflow

The following workflow combines the principles covered throughout this academy.

```text
       Authorization
             |
             v
        Define Scope
             |
             v
       Plan Assessment
             |
             v
      Select Wordlists
             |
             v
      Configure Dirsearch
             |
             v
      Run Controlled Scan
             |
             v
      Monitor Responses
             |
             v
      Analyze Findings
             |
             v
      Verify Observations
             |
             v
      Prepare Report
             |
             v
      Securely Deliver Results
```

### Workflow principles

**Before scanning**
- Confirm permission.
- Define the scope.
- Establish request limits.
- Select suitable wordlists.

**During scanning**
- Monitor request volume.
- Observe server responses.
- Stop when the target becomes unstable.
- Follow the agreed testing restrictions.

**After scanning**
- Review and verify findings.
- Remove sensitive information.
- Document the configuration.
- Deliver the report through the approved channel.

---

## 13. Practical Exercise

### Exercise 1 — Build a Safe Scan Configuration

Use an authorized local or training target.

Create a scan configuration with:

- A clearly defined target
- A relevant wordlist
- Appropriate extensions
- A conservative request rate
- A reasonable timeout
- A JSON output report

Document why you selected each setting.

### Exercise 2 — Compare Scan Configurations

Run two controlled scans against the same authorized lab.

Configuration A:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e html,js \
  --max-rate 5
```

Configuration B:

```bash
python3 dirsearch.py \
  -u https://lab.example.com \
  -e html,js \
  --max-rate 2 \
  --delay 0.5
```

Compare:

- Total execution time
- Request behavior
- Response consistency
- Server-side rate limiting

Do not exceed the lab's permitted request limits.

### Exercise 3 — Evaluate Findings

Review a sample report and classify each result as:

- Verified resource
- Redirect
- Access-restricted response
- Possible soft 404
- Unconfirmed observation

Explain why each classification is appropriate.

### Exercise 4 — Create an Assessment Report

Prepare a report containing:

```text
Assessment ID:
Target:
Authorization:
Testing Scope:
Date:
Dirsearch Version:
Wordlist:
Extensions:
Request Rate:
Findings:
Limitations:
Conclusion:
```

Do not include real credentials or sensitive response data.

---

## 14. Knowledge Check

### Question 1

What should be established before scanning a target?

A. Maximum thread count.

B. Explicit authorization and scope.

C. Random User-Agent.

D. Output format.

### Question 2

Why should wordlists be selected carefully?

A. They change the TLS certificate.

B. They eliminate the need for authorization.

C. They affect request volume and discovery relevance.

D. They disable response filtering.

### Question 3

What should you do when an authorized target returns HTTP 429?

A. Increase concurrency.

B. Ignore the response.

C. Reduce request frequency and respect the rate limit.

D. Automatically scan another unrelated domain.

### Question 4

Does HTTP 403 prove that a sensitive resource exists?

A. Yes, always.

B. No, the response requires further investigation.

C. Yes, but only over HTTPS.

D. No, because 403 means DNS failure.

### Question 5

Why should recursive scanning be controlled?

A. It disables authentication.

B. It can significantly increase request volume.

C. It changes the target's DNS records.

D. It prevents report generation.

### Question 6

What is the recommended approach to sensitive findings?

A. Publish them in a public repository.

B. Share them without restrictions.

C. Handle them according to the authorized evidence-handling process.

D. Download every discovered file.

### Question 7

What makes an assessment reproducible?

A. Recording the target, tool version, configuration, and wordlist.

B. Using a random configuration every time.

C. Avoiding reports.

D. Removing all scan metadata.

---

## 15. Answer Key

<details>
<summary>Show Answers and Explanations</summary>

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Authorization and scope establish which systems may be tested. |
| 2 | C | Wordlists influence the number and relevance of generated requests. |
| 3 | C | HTTP 429 indicates rate limiting and should be handled responsibly. |
| 4 | B | A 403 response alone does not prove the nature or existence of a resource. |
| 5 | B | Recursive discovery can expand the scan and generate many additional requests. |
| 6 | C | Sensitive findings must be handled according to the agreed security process. |
| 7 | A | Recording the environment and configuration makes results reproducible. |

</details>

---

## 16. Key Takeaways

- Authorization must be established before scanning.
- Always define the testing scope.
- Select wordlists and extensions according to the assessment objective.
- Control concurrency, request rate, and recursion.
- Respect server-side rate limits.
- Use authentication responsibly.
- Verify findings instead of relying only on status codes.
- Protect credentials, cookies, and sensitive response data.
- Record scan configuration and tool versions.
- Produce clear, reproducible, and securely delivered reports.

---

## 17. References

- [Dirsearch — Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Web Security Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/README)

---

## Next Lesson

**24 — Real World Workflows**

The final course lesson combines the concepts covered throughout the academy into practical, structured Dirsearch assessment workflows.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>