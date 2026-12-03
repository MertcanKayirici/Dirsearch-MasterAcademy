# 14 — Single and Multiple Targets

## 1. Overview

Dirsearch can scan one target or process multiple targets as part of a single workflow.

The choice affects how an assessment is organized, how results are interpreted, and how request volume is distributed across the targets.

A single-target scan focuses on one application or base URL.

A multiple-target scan processes several target URLs, typically supplied through a URL list or standard input.

This lesson builds on the target input methods introduced in Lesson 13 and focuses on practical scanning workflows.

### Learning Objectives

By the end of this lesson, you should be able to:

- Configure a single-target scan.
- Organize multiple targets for scanning.
- Understand how URL lists and STDIN support multi-target workflows.
- Recognize the operational differences between scanning one and several targets.
- Organize output and interpret results from multiple targets.
- Apply sensible limits to multi-target assessments.

---

## 2. Single-Target Scanning

A single-target scan focuses on one URL.

Basic example:

```bash
python3 dirsearch.py -u https://example.com
```

The target is supplied with:

```bash
-u
```

You can add a wordlist and extensions:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html,js
```

The scan uses the selected wordlist to test candidate paths against the specified target.

### When to Use a Single Target

Single-target scanning is appropriate when:

- Investigating one web application.
- Learning how Dirsearch behaves.
- Testing a specific application endpoint.
- Troubleshooting response filtering.
- Comparing different wordlists or scan configurations.

### Example

Assume an authorized local application is available at:

```text
http://127.0.0.1:8080
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

The target remains the same throughout this scan unless additional discovery behavior, such as recursion, introduces paths beneath it.

---

## 3. Multiple-Target Scanning

Multiple-target scanning allows Dirsearch to process more than one target.

Instead of executing a separate command for every URL, you can provide a list of targets.

Example target inventory:

```text
targets.txt
```

Contents:

```text
https://example.com
https://dev.example.com
https://staging.example.com
```

Run:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

The `-l` option is equivalent to:

```bash
--url-list
```

Example using the long option:

```bash
python3 dirsearch.py \
  --url-list targets.txt \
  -w wordlist.txt
```

Both commands use the same target-list input method.

### Why Use Multiple Targets?

It is useful when:

- An assessment covers several authorized applications.
- Development and staging environments need comparison.
- A predefined target inventory is available.
- Repeated manual command execution would be inefficient.

### Important

A target list defines which destinations Dirsearch should process.

It does not automatically establish that every destination belongs to the same application, has the same configuration, or should receive identical scan settings.

---

## 4. Organizing a Target Inventory

A clean target inventory makes multi-target scanning easier to maintain.

Example project structure:

```text
assessment/
├── targets/
│   ├── production.txt
│   ├── staging.txt
│   └── development.txt
│
├── wordlists/
│   └── common.txt
│
└── results/
```

Example `staging.txt`:

```text
https://staging.example.com
https://staging-api.example.com
```

Example `development.txt`:

```text
https://dev.example.com
https://dev-api.example.com
```

This organization separates environments and helps prevent accidental mixing of target inventories.

### Scan One Environment

```bash
python3 dirsearch.py \
  -l targets/staging.txt \
  -w wordlists/common.txt
```

### Scan Another Environment

```bash
python3 dirsearch.py \
  -l targets/development.txt \
  -w wordlists/common.txt
```

This approach also makes it easier to maintain different assessment scopes.

---

## 5. Multiple Targets Through STDIN

Dirsearch can receive multiple targets through standard input.

Use:

```bash
--stdin
```

Example:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

This allows another command or script to supply the target URLs.

### Example with a Generated List

```bash
printf '%s\n' \
  'https://example.com' \
  'https://dev.example.com' \
  | python3 dirsearch.py --stdin
```

The URLs are passed to Dirsearch through the input stream.

### URL List vs. STDIN

| Feature | URL List | STDIN |
|---|---|---|
| Input option | `-l` | `--stdin` |
| Input source | File | Standard input |
| Suitable for | Saved target inventories | Pipelines and generated input |
| Requires a separate target file | Yes | Not necessarily |

Both methods support multi-target workflows.

---

## 6. Comparing Single and Multiple Targets

Consider two assessment scenarios.

### Scenario A — One Target

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt
```

Characteristics:

- One target URL.
- One target environment to investigate.
- Easier result interpretation.
- Simpler troubleshooting.

### Scenario B — Multiple Targets

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

Characteristics:

- Multiple target URLs.
- More results to interpret.
- Different applications may behave differently.
- Target-specific issues can affect individual results.
- Request volume can increase significantly.

### Comparison Table

| Aspect | Single Target | Multiple Targets |
|---|---|---|
| Input | `-u` | `-l` or `--stdin` |
| Scope | One target | Several targets |
| Result volume | Usually smaller | Potentially larger |
| Troubleshooting | More focused | Requires target-by-target analysis |
| Organization | Simple command | Target inventory recommended |
| Operational complexity | Lower | Higher |

---

## 7. Request Volume and Operational Planning

Multi-target scanning can increase the total number of HTTP requests.

A simplified estimate is:

\[
R = T \times W
\]

Where:

- \(R\) = approximate request count.
- \(T\) = number of targets.
- \(W\) = number of candidate requests per target.

For example:

```text
Targets: 3
Candidates per target: 500

Approximate requests:
3 × 500 = 1,500
```

This is only a simplified estimate.

Actual request counts can differ because of:

- Extensions.
- Prefixes and suffixes.
- Recursion.
- Additional dynamic candidates.
- Retries.
- Calibration requests.
- Other enabled features.

### Why Planning Matters

Scanning more targets can increase:

- Network traffic.
- Server load.
- Scan duration.
- Output size.
- The amount of data requiring manual review.

Use appropriate request limits and verify the scope before scanning.

---

## 8. Rate Limits and Multi-Target Scanning

Some applications impose request limits.

A server may respond with:

```http
HTTP/1.1 429 Too Many Requests
```

When processing URL lists, Dirsearch supports:

```bash
--skip-on-status
```

For example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --skip-on-status 429
```

This option can skip URLs in URL-list scans after the specified status is encountered.

It is useful when a target begins rate-limiting requests and continuing to scan it would produce unnecessary traffic.

### Important

Do not treat rate limiting as an obstacle to bypass automatically.

For authorized assessments, respect the agreed request limits and coordinate with the system owner when necessary.

---

## 9. Managing Results from Multiple Targets

When several targets are scanned, result organization becomes especially important.

For example, these findings belong to different destinations:

```text
https://example.com/admin
https://dev.example.com/admin
https://staging.example.com/admin
```

Although the path is identical, the resources may have different behavior and access controls.

### Recommended Organization

Use separate output files when conducting independent environment assessments.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -o results/production.txt
```

```bash
python3 dirsearch.py \
  -u https://dev.example.com \
  -w wordlist.txt \
  -o results/development.txt
```

For a URL-list scan, Dirsearch also supports selecting an output format and file:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --output-formats plain \
  --output-file results/multi-target.txt
```

The available output formats and reporting options are covered in Lesson 34.

### Why Separate Reports Can Help

Separate reports make it easier to:

- Compare environments.
- Identify environment-specific resources.
- Track findings.
- Investigate unexpected responses.
- Avoid mixing unrelated application results.

---

## 10. Common Multi-Target Mistakes

### Mistake 1 — Using a Wordlist as a Target List

A wordlist contains candidate paths.

A target list contains URLs.

These files serve different purposes.

### Mistake 2 — Assuming Every Target Behaves the Same Way

Different applications may have different:

- Authentication requirements.
- Response patterns.
- Redirect behavior.
- Rate limits.
- Web technologies.

A shared wordlist does not guarantee equally useful results.

### Mistake 3 — Ignoring Environment Boundaries

Development, staging, and production environments should not be mixed without understanding the assessment scope.

### Mistake 4 — Using Excessive Request Rates

More targets can result in more traffic.

Unnecessarily high request rates can disrupt applications or trigger protective systems.

### Mistake 5 — Mixing All Results Without Context

A path found on one target does not automatically exist on another.

Always preserve the target associated with each finding.

### Mistake 6 — Assuming URL Lists and STDIN Are Different Scanning Engines

They are different input methods.

Both provide target information to Dirsearch.

---

## 11. Practical Exercises

Perform these exercises only against a local lab or systems explicitly authorized for testing.

### Exercise 1 — Single Target

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Identify the target and the wordlist.

### Exercise 2 — Create a Target List

Create `targets.txt` containing multiple authorized local lab URLs.

Run:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

Observe how the target input differs from Exercise 1.

### Exercise 3 — Use STDIN

Run:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

Explain how the URLs reach Dirsearch.

### Exercise 4 — Save a Multi-Target Report

Run:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --output-formats plain \
  --output-file multi-target-results.txt
```

Inspect the resulting report.

### Exercise 5 — Plan Request Volume

Assume:

```text
Targets: 4
Wordlist candidates: 300
```

Calculate the simplified request estimate.

Then list three features that could increase the actual request count.

### Exercise 6 — Rate-Limit Handling

Explain why the following option may be useful when processing a URL list:

```bash
--skip-on-status 429
```

---

## 12. Knowledge Check

**Question 1**

Which option specifies a single target URL?

**Question 2**

Which option loads multiple targets from a file?

**Question 3**

How can Dirsearch receive multiple URLs through standard input?

**Question 4**

Why can multi-target scanning produce more network traffic?

**Question 5**

What is the purpose of `--skip-on-status` in a URL-list workflow?

**Question 6**

Why should results from different environments be organized carefully?

**Question 7**

If you have four targets and 250 candidate requests per target, what is the simplified request estimate?

### Answer Key

1. `-u` or `--url`.
2. `-l` or `--url-list`.
3. Use `--stdin`, for example `cat targets.txt | python3 dirsearch.py --stdin`.
4. Each target can generate its own set of candidate requests.
5. It can skip a URL-list target after the specified response status is encountered, such as HTTP 429.
6. Different environments may expose different resources and have different configurations or access controls.
7. \(4 \times 250 = 1,000\) approximate requests.

---

## 13. Key Takeaways

- Single-target scanning uses `-u`.
- Multiple-target scanning can use `-l` or `--stdin`.
- A target inventory helps organize larger assessments.
- Different targets may require different scanning configurations.
- Multi-target scanning can increase network traffic and result volume.
- `--skip-on-status` can help handle rate-limited targets in URL-list scans.
- Separate reports can simplify investigation.
- Always preserve the relationship between a finding and its target.

---

## 14. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>