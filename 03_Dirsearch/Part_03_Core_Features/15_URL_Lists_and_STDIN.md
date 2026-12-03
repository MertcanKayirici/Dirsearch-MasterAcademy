# 15 — URL Lists and STDIN

## 1. Overview

Dirsearch supports multiple ways to receive target URLs.

When working with several authorized web applications, manually entering each target can become repetitive. URL lists and standard input (STDIN) provide more flexible alternatives.

This lesson focuses on:

- Preparing URL list files.
- Loading targets with `-l` and `--url-list`.
- Passing URLs through STDIN.
- Building command-line pipelines.
- Handling target-specific rate limiting.
- Organizing multi-target workflows.

### Learning Objectives

By the end of this lesson, you should be able to:

- Create and use a URL list.
- Understand how Dirsearch reads targets from STDIN.
- Connect command-line tools through pipelines.
- Select between file-based and stream-based input.
- Organize multi-target scan results.
- Use `--skip-on-status` in URL-list workflows.

---

## 2. Understanding URL Lists

A URL list is a text file containing target URLs.

Instead of supplying one URL with `-u`, you can provide a file containing multiple targets.

Example file:

```text
targets.txt
```

Contents:

```text
https://example.com
https://dev.example.com
https://staging.example.com
```

Each line represents a target URL.

### Why Use a URL List?

URL lists are useful when:

- You have several authorized targets.
- You want to reuse a predefined target inventory.
- You receive URLs from another assessment tool.
- You want to separate target definitions from scan commands.
- You need a repeatable assessment workflow.

A URL list also makes it easier to review the intended scope before launching a scan.

---

## 3. Loading a URL List with Dirsearch

Dirsearch provides two equivalent options for loading a URL list:

```bash
-l
```

and:

```bash
--url-list
```

### Short Option

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

### Long Option

```bash
python3 dirsearch.py \
  --url-list targets.txt \
  -w wordlist.txt
```

Both commands load target URLs from the specified file.

### Adding Extensions

You can combine URL list input with extension selection:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  -e php,html,js
```

In this example:

| Option | Purpose |
|---|---|
| `-l` | Loads target URLs from a file |
| `-w` | Selects the wordlist |
| `-e` | Specifies extensions |

The target list and wordlist have different responsibilities:

- The target list determines where Dirsearch scans.
- The wordlist determines which candidate paths are tested.

---

## 4. Organizing URL List Files

A structured directory makes target management easier.

Example:

```text
assessment/
├── targets/
│   ├── production.txt
│   ├── staging.txt
│   └── development.txt
│
├── wordlists/
│   ├── common.txt
│   └── extended.txt
│
└── results/
```

### Production Targets

`targets/production.txt`

```text
https://example.com
https://api.example.com
```

### Staging Targets

`targets/staging.txt`

```text
https://staging.example.com
https://staging-api.example.com
```

### Development Targets

`targets/development.txt`

```text
https://dev.example.com
https://dev-api.example.com
```

You can select an environment without modifying the scan command's other parameters.

Example:

```bash
python3 dirsearch.py \
  -l targets/staging.txt \
  -w wordlists/common.txt
```

This organization helps prevent accidental mixing of environments.

### Target Inventory Checklist

Before using a URL list:

- Confirm that each URL is authorized.
- Verify that the URLs point to the intended environment.
- Remove targets that are outside the assessment scope.
- Check that the target file path is correct.
- Keep the inventory updated.

---

## 5. Understanding STDIN

STDIN stands for **Standard Input**.

It is a stream through which a process receives input from another process or from an input source.

Dirsearch supports receiving target URLs through STDIN with:

```bash
--stdin
```

Basic example:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

Conceptually:

```text
targets.txt
     |
     v
    cat
     |
     v
   STDIN
     |
     v
 Dirsearch
     |
     v
 Scan Results
```

The `cat` command writes the file contents to standard output.

The pipe operator (`|`) connects that output to Dirsearch's standard input.

Dirsearch receives the target URLs through `--stdin`.

### Why Use STDIN?

STDIN is especially useful when:

- A command generates target URLs.
- A script produces targets dynamically.
- You want to connect several command-line tools.
- You do not need to create an intermediate target file.

---

## 6. URL List vs. STDIN

Both methods can provide multiple target URLs, but their input sources differ.

| Feature | URL List | STDIN |
|---|---|---|
| Option | `-l` / `--url-list` | `--stdin` |
| Input source | File path | Input stream |
| Reusable inventory | Directly stored in a file | Depends on the upstream source |
| Pipeline integration | Possible through other commands | Designed for stream-based input |
| Example | `-l targets.txt` | `cat targets.txt \| ...` |

### URL List Example

```bash
python3 dirsearch.py -l targets.txt
```

### STDIN Example

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

The first command tells Dirsearch which file to read.

The second command sends the file's contents through a pipeline.

Neither method is universally better. The appropriate choice depends on how the targets are obtained and managed.

---

## 7. Building Command-Line Pipelines

A pipeline connects commands so that the output of one command becomes the input of another.

The general structure is:

```text
Command A | Command B | Command C
```

For target discovery workflows:

```text
Target Source
      |
      v
URL Processing
      |
      v
   STDIN
      |
      v
  Dirsearch
```

### Example 1 — Passing a File Through STDIN

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

This is the simplest pipeline example.

### Example 2 — Filtering a Target List

Suppose you have a file containing authorized URLs and want to select entries containing `staging`.

You can use:

```bash
grep "staging" targets.txt | python3 dirsearch.py --stdin
```

Here:

1. `grep` selects matching lines.
2. The pipe forwards those lines.
3. Dirsearch receives the resulting URLs through STDIN.

This example assumes the selected lines are valid target URLs and are within the authorized scope.

### Example 3 — Generating URLs with printf

You do not always need a physical target file.

```bash
printf '%s\n' \
  'http://127.0.0.1:8080' \
  'http://127.0.0.1:8081' \
  | python3 dirsearch.py --stdin
```

The `printf` command generates the input stream.

Dirsearch receives the generated URLs through STDIN.

---

## 8. Target Filtering Before Scanning

In larger workflows, the target source may contain URLs that should not all be scanned together.

Filtering before passing the data to Dirsearch can help define the intended scope.

For example:

```bash
grep "example.com" targets.txt
```

This displays lines containing `example.com`.

To pass matching lines to Dirsearch:

```bash
grep "example.com" targets.txt \
  | python3 dirsearch.py --stdin
```

### Important Considerations

Text matching is not a complete URL validation mechanism.

For example, a line containing `example.com` could also refer to an unrelated hostname:

```text
https://example.com.attacker.invalid
```

Therefore, do not rely on simple substring matching as the only authorization or scope check.

Review the resulting target list before scanning.

---

## 9. Handling Rate-Limited Targets

When scanning multiple URLs, some applications may impose request limits.

A common response is:

```http
HTTP/1.1 429 Too Many Requests
```

Dirsearch supports:

```bash
--skip-on-status
```

This option can skip URLs in URL-list scans after a specified response status is encountered.

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --skip-on-status 429
```

### Why Is This Useful?

Imagine a target inventory:

```text
https://example.com
https://dev.example.com
https://staging.example.com
```

Suppose the development environment starts returning HTTP 429 responses.

The skip option can prevent continued scanning of that URL-list target after the specified status is encountered.

### Important

`--skip-on-status` is not a general-purpose mechanism for bypassing rate limits.

Respect the assessment's agreed request limits. If a system begins rejecting requests, coordinate with its owner before continuing.

---

## 10. Saving Multi-Target Results

When scanning multiple targets, saving results makes later analysis easier.

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --output-formats plain \
  --output-file results.txt
```

This selects plain-text output and writes the report to `results.txt`.

You can also select JSON:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --output-formats json \
  --output-file results.json
```

### Why Save Results?

Saved reports make it easier to:

- Review findings after the scan.
- Compare different assessment runs.
- Keep a record of the target inventory.
- Process results with scripts.
- Share findings with an authorized assessment team.

Output formats and machine-readable report processing are covered in later lessons.

---

## 11. Common Mistakes

### Mistake 1 — Forgetting `--stdin`

Incorrect:

```bash
cat targets.txt | python3 dirsearch.py
```

When supplying target URLs through standard input, use:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

### Mistake 2 — Confusing Input Files

A target list:

```text
https://example.com
https://dev.example.com
```

A wordlist:

```text
admin
login
backup
```

These files contain different types of information.

### Mistake 3 — Incorrect File Paths

Example:

```bash
python3 dirsearch.py -l targets.txt
```

If the file is stored elsewhere, specify its correct path:

```bash
python3 dirsearch.py -l /home/user/assessment/targets.txt
```

### Mistake 4 — Blindly Trusting Filtered Input

A command such as:

```bash
grep "example.com" targets.txt
```

does not guarantee that every resulting URL belongs to the intended domain.

Review the selected targets.

### Mistake 5 — Ignoring HTTP 429

Continuing to send requests to a rate-limited application may create unnecessary traffic.

Use appropriate limits and follow the assessment rules.

### Mistake 6 — Mixing Unrelated Environments

Production, staging, and development targets may have different authorization boundaries.

Keep their inventories separate when appropriate.

---

## 12. Practical Exercises

Perform these exercises only against a local lab or systems explicitly authorized for testing.

### Exercise 1 — Create a URL List

Create:

```text
targets.txt
```

Add two or more authorized local lab URLs.

Run:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt
```

Identify which argument loads the target file.

### Exercise 2 — Use the Long Option

Run:

```bash
python3 dirsearch.py \
  --url-list targets.txt \
  -w wordlist.txt
```

Explain why this is equivalent to Exercise 1.

### Exercise 3 — Pass Targets Through STDIN

Run:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

Explain the role of `cat`, the pipe operator, and `--stdin`.

### Exercise 4 — Filter Before Scanning

Run:

```bash
grep "staging" targets.txt
```

Review the output.

Then, if the resulting URLs are within your authorized scope, pass them to Dirsearch:

```bash
grep "staging" targets.txt \
  | python3 dirsearch.py --stdin
```

Explain why reviewing the filtered targets is important.

### Exercise 5 — Save Results

Run:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  --output-formats json \
  --output-file results.json
```

Identify the output format and destination file.

### Exercise 6 — Rate-Limit Handling

Explain what the following option does in a URL-list scan:

```bash
--skip-on-status 429
```

---

## 13. Knowledge Check

**Question 1**

Which option loads a URL list from a file?

**Question 2**

What is STDIN?

**Question 3**

Which option tells Dirsearch to receive target URLs through standard input?

**Question 4**

What does the pipe operator (`|`) do in a shell pipeline?

**Question 5**

What is the difference between `-l targets.txt` and `cat targets.txt | python3 dirsearch.py --stdin`?

**Question 6**

Why is substring filtering not sufficient to validate a target's authorization scope?

**Question 7**

What does `--skip-on-status 429` do in a URL-list workflow?

**Question 8**

Which option selects the JSON output format?

### Answer Key

1. `-l` or `--url-list`.
2. Standard Input: a stream through which a process receives input.
3. `--stdin`.
4. It connects the standard output of one command to the standard input of another.
5. The first method tells Dirsearch to read a file directly; the second sends the file contents through standard input.
6. A matching substring does not prove that the complete hostname belongs to the authorized scope.
7. It can skip a URL-list target after receiving HTTP 429.
8. `--output-formats json`.

---

## 14. Key Takeaways

- URL lists make multi-target workflows easier to organize.
- `-l` and `--url-list` load target URLs from a file.
- `--stdin` receives target URLs through standard input.
- The pipe operator connects command-line tools.
- Filtering can prepare target input before scanning.
- Text matching alone does not validate authorization scope.
- `--skip-on-status` can skip URL-list targets after a specified status.
- Output files help preserve multi-target scan results.
- Always verify the target inventory before starting a scan.

---

## 15. References

- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)
- [GNU Coreutils — cat](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html)
- [GNU Grep Manual](https://www.gnu.org/software/grep/manual/grep.html)
- [Bash Reference Manual — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>