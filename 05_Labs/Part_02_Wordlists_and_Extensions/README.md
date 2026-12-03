# Part 02 — Wordlists and Extensions

## Overview

This part focuses on controlling and customizing the wordlists used during directory and file discovery with Dirsearch.

Wordlists determine which paths Dirsearch tests against a target. Understanding how to organize, combine, and transform these entries is essential for building effective content discovery workflows.

Throughout this part, you will work with custom dictionaries, file extensions, prefixes, suffixes, case transformations, and multiple wordlists.

All practical exercises use the local training environment established in Part 01.

## Learning Objectives

By completing this part, you will be able to:

- Create and organize custom wordlists.
- Select dictionaries based on application context.
- Discover files using extension-based variations.
- Understand the `%EXT%` placeholder.
- Use forced extension generation.
- Control extension overwriting.
- Add prefixes and suffixes to wordlist entries.
- Transform wordlist entries using case options.
- Combine multiple wordlists in a single scan.
- Preview and manage generated wordlist entries.
- Understand how wordlist size affects scan coverage and execution time.

## Lab Structure

| Lab | Title | Main Topics |
|---|---|---|
| 06 | Custom Wordlists | Creating, organizing, and managing dictionaries |
| 07 | Extension Discovery | File extension discovery with `-e` |
| 08 | EXT Token and Force Extensions | `%EXT%`, `-f`, `%NOFORCE%`, `--overwrite-extensions` |
| 09 | Prefixes, Suffixes and Case | `--prefixes`, `--suffixes`, `-L`, `-U`, `-C` |
| 10 | Multiple Wordlists | Combining dictionaries and built-in categories |

## Prerequisites

Before starting this part, make sure you have completed:

- Part 01 — Basics
- Lab 01 — Lab Environment
- Lab 02 — Dirsearch Installation
- Lab 03 — First Dirsearch Scan
- Lab 04 — Target URL and Base Path
- Lab 05 — Basic Wordlist Usage

You should have:

- A working Dirsearch installation.
- Python 3.11 or newer.
- Git.
- The local training web server from Part 01.
- A dedicated directory for custom wordlists.

## Important Commands and Options

| Option | Purpose |
|---|---|
| `-w` | Specify wordlist files |
| `-e` | Specify file extensions |
| `-f` | Force extension variations |
| `--overwrite-extensions` | Apply selected extensions to eligible entries that already have extensions |
| `--prefixes` | Add prefixes to wordlist entries |
| `--suffixes` | Add suffixes to eligible wordlist entries |
| `-L` | Convert entries to lowercase |
| `-U` | Convert entries to uppercase |
| `-C` | Capitalize entries |
| `--wordlist-categories` | Select built-in wordlist categories |
| `--wordlist-status` | Preview resolved wordlists and generated entry counts |
| `--wordlist-max-size` | Limit generated wordlist size |

Refer to the individual labs and the official Dirsearch documentation for detailed usage and examples.

## Recommended Workflow

Follow this workflow when preparing wordlists for an authorized assessment:

1. Identify the target application's purpose and technology.
2. Select relevant wordlists.
3. Review and remove unnecessary entries.
4. Add application-specific candidates.
5. Select relevant file extensions.
6. Apply prefixes, suffixes, or case transformations when justified.
7. Combine dictionaries when they provide complementary coverage.
8. Preview the generated wordlist.
9. Estimate the candidate count before scanning.
10. Perform the scan and review the results.

Avoid enabling every possible transformation without considering its impact on scan size and relevance.

## Practical Environment

The recommended workspace is:

```text
~/dirsearch-labs/
├── lab-webroot/
├── wordlists/
│   ├── general.txt
│   ├── admin.txt
│   ├── api.txt
│   ├── backup.txt
│   ├── static.txt
│   └── combined-clean.txt
└── ...
```

Keep custom training dictionaries separate from Dirsearch's built-in wordlists.

This makes your exercises easier to reproduce and your custom collections easier to maintain.

## Completion Criteria

Part 02 is complete when you can:

- [ ] Create and maintain custom wordlists.
- [ ] Select wordlists according to the target context.
- [ ] Use extension-based discovery.
- [ ] Explain `%EXT%` and forced extension generation.
- [ ] Configure prefixes and suffixes.
- [ ] Apply lowercase, uppercase, and capitalization transformations.
- [ ] Combine multiple wordlists.
- [ ] Inspect generated wordlist counts.
- [ ] Explain the trade-off between wordlist size and scan efficiency.

## Knowledge Review

Before moving to Part 03, make sure you can answer these questions:

1. Why should wordlists be selected according to the target application?
2. What is the difference between `%EXT%` and `-f`?
3. When would you use `--overwrite-extensions`?
4. How do prefixes and suffixes change candidate paths?
5. What is the difference between `-L`, `-U`, and `-C`?
6. How do you provide multiple wordlists to Dirsearch?
7. Why should you inspect generated wordlist counts before scanning?
8. Why is a larger wordlist not always more effective?

## Next Part

**Part 03 — HTTP and Authentication**

In the next part, you will explore how Dirsearch constructs HTTP requests and interacts with web applications.

Topics include:

- HTTP method selection.
- Custom request headers.
- Cookie-based authentication.
- Authenticated content discovery.
- Raw HTTP request files.

Start with:

**Lab 11 — HTTP Method Selection**

---

## Official References

- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)