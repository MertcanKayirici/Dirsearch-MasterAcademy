# Part 01 — Basics

## Overview

Welcome to **Part 01 — Basics** of Dirsearch Master Academy.

This section introduces the fundamental concepts and workflows required to use Dirsearch effectively.

You will prepare a local training environment, install Dirsearch, perform your first scan, understand target URLs, and learn how to work with wordlists.

All practical exercises in this section are designed for a local training environment.

## Learning Objectives

By completing this section, you will be able to:

- Prepare a controlled environment for Dirsearch practice.
- Install and verify Dirsearch.
- Execute a basic directory and file discovery scan.
- Understand target URLs and base paths.
- Create and select custom wordlists.
- Interpret basic scan results.
- Explain the relationship between candidate paths and HTTP requests.

## Lab Roadmap

| Lab | Title | Main Topic | Difficulty |
|---|---|---|---|
| 01 | Lab Environment | Preparing the local training environment | Beginner |
| 02 | Dirsearch Installation | Installing and verifying Dirsearch | Beginner |
| 03 | First Dirsearch Scan | Running your first discovery scan | Beginner |
| 04 | Target URL and Base Path | Understanding target URL structures | Beginner |
| 05 | Basic Wordlist Usage | Selecting and using wordlists | Beginner |

## Labs

### Lab 01 — Lab Environment

**File:** `01_Lab_Environment.md`

Learn how to prepare a controlled local web application environment for Dirsearch exercises.

Topics:
- Creating the lab workspace.
- Preparing sample web content.
- Starting a local HTTP server.
- Understanding the training target.
- Keeping exercises isolated from external systems.

### Lab 02 — Dirsearch Installation

**File:** `02_Dirsearch_Installation.md`

Install Dirsearch and verify that the application works correctly.

Topics:
- Python requirements.
- Git installation.
- Cloning the official repository.
- Installing dependencies.
- Using the command-line help.
- Verifying the installation.

### Lab 03 — First Dirsearch Scan

**File:** `03_First_Dirsearch_Scan.md`

Perform your first directory and file discovery scan against the local training application.

Topics:
- Understanding basic command syntax.
- Specifying a target URL.
- Selecting a wordlist.
- Executing a scan.
- Interpreting HTTP responses.
- Comparing discovered paths with the local webroot.

### Lab 04 — Target URL and Base Path

**File:** `04_Target_URL_and_Base_Path.md`

Understand how the target URL determines where Dirsearch performs discovery.

Topics:
- Root URL scanning.
- Base path selection.
- Nested application paths.
- URL path construction.
- Comparing scans against different application locations.

### Lab 05 — Basic Wordlist Usage

**File:** `05_Basic_Wordlist_Usage.md`

Learn how to select, create, inspect, and use wordlists.

Topics:
- Understanding wordlists.
- Using the `-w` option.
- Creating custom wordlists.
- Exploring bundled dictionaries.
- Selecting wordlist categories.
- Previewing generated wordlists.
- Comparing small and large wordlists.

---

## Recommended Learning Order

Complete the labs in numerical order.

```text
Lab 01 — Lab Environment
          |
          v
Lab 02 — Dirsearch Installation
          |
          v
Lab 03 — First Dirsearch Scan
          |
          v
Lab 04 — Target URL and Base Path
          |
          v
Lab 05 — Basic Wordlist Usage
          |
          v
Part 01 Completed
```

Each lab builds on concepts and files introduced in earlier exercises.

## Required Environment

| Component | Requirement |
|---|---|
| Operating System | Linux, Windows, or WSL |
| Python | 3.11 or newer |
| Git | Recommended |
| Dirsearch | Installed from the official repository |
| Web Server | Python HTTP server |
| Target | Localhost training application |
| Wordlists | Custom and bundled dictionaries |

## Completion Checklist

Use this checklist to track your progress.

- [ ] Lab 01 — Lab Environment
- [ ] Lab 02 — Dirsearch Installation
- [ ] Lab 03 — First Dirsearch Scan
- [ ] Lab 04 — Target URL and Base Path
- [ ] Lab 05 — Basic Wordlist Usage

## Knowledge Review

Before moving to Part 02, make sure you can answer these questions:

1. What is Dirsearch used for?
2. How does Dirsearch discover web paths?
3. What does the `-u` option specify?
4. What does the `-w` option specify?
5. What is the difference between a root URL and a base path?
6. Why are wordlists important?
7. Does Dirsearch directly inspect the target's filesystem?
8. Why should practical exercises use authorized targets?

If you cannot confidently answer these questions, revisit the relevant lab before continuing.

## Next Section

**Part 02 — Wordlists and Extensions**

In the next section, you will explore more advanced wordlist operations and extension discovery techniques.

You will learn how to:
- Build more targeted custom wordlists.
- Discover files with specific extensions.
- Use the `%EXT%` token.
- Force and overwrite extensions.
- Apply prefixes and suffixes.
- Change candidate capitalization.
- Combine multiple wordlists.

Continue with:

`Part_02_Wordlists_and_Extensions/06_Custom_Wordlists.md`

---

## Academy Navigation

- [Main Dirsearch Master Academy](../../README.md)
- [Part 01 — Basics](README.md)
- [Part 02 — Wordlists and Extensions](../Part_02_Wordlists_and_Extensions/README.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>