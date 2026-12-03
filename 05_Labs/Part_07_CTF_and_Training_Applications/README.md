# Part 07 — CTF and Training Applications

This section focuses on applying Dirsearch in practical Capture The Flag (CTF) and cybersecurity training environments.

You will move beyond isolated command examples and practice complete web content discovery workflows against intentionally vulnerable applications and authorized training targets.

The labs introduce different environments, application behaviors, and assessment scenarios. You will learn how to adapt your wordlists, extensions, request settings, and filtering techniques to each target.

## Learning Objectives

By completing this section, you will be able to:

- Prepare a local web application for content discovery.
- Perform structured discovery against intentionally vulnerable applications.
- Apply Dirsearch to DVWA and Mutillidae training environments.
- Understand the differences between local labs and hosted training platforms.
- Perform content discovery against assigned TryHackMe targets.
- Apply Dirsearch in authorized Hack The Box environments.
- Interpret application-specific HTTP responses.
- Verify discovered resources manually.
- Document findings from practical assessments.
- Follow scope restrictions in training environments.

## Lab List

| Lab | Title | Description |
|---|---|---|
| 32 | Local Web Application | Prepare a local web application and perform content discovery in a controlled environment. |
| 33 | DVWA Content Discovery | Explore directories and files in the Damn Vulnerable Web Application environment. |
| 34 | Mutillidae Content Discovery | Practice web content discovery against the OWASP Mutillidae training application. |
| 35 | TryHackMe Dirsearch Workflow | Apply Dirsearch in an authorized TryHackMe training environment. |
| 36 | HTB Web Enumeration Workflow | Perform structured content discovery against an assigned Hack The Box target. |

## Recommended Learning Order

Follow the labs in sequence:

1. **Lab 32 — Local Web Application:** Start with a controlled local environment.
2. **Lab 33 — DVWA Content Discovery:** Practice discovery against a deliberately vulnerable application.
3. **Lab 34 — Mutillidae Content Discovery:** Explore a different application structure and response behavior.
4. **Lab 35 — TryHackMe Dirsearch Workflow:** Apply your knowledge to a hosted training environment.
5. **Lab 36 — HTB Web Enumeration Workflow:** Complete a structured assessment in an HTB environment.

Each lab builds on techniques introduced in the previous exercises.

## Prerequisites

Before starting this section, you should understand:

- Basic Dirsearch command structure.
- Target URL and base path selection.
- Wordlist configuration.
- Extension discovery.
- HTTP methods and request headers.
- Cookie-based authentication.
- Recursive scanning.
- Status code filtering.
- Response-size and text filtering.
- Report generation.

If you need to review these topics, revisit the earlier lab sections.

## Required Tools

| Tool | Purpose |
|---|---|
| Dirsearch | Web content discovery |
| Python 3 | Running Dirsearch |
| Docker | Deploying local training applications where supported |
| Browser | Inspecting web applications |
| curl | Manual HTTP request inspection |
| Wordlists | Generating discovery candidates |
| TryHackMe | Hosted cybersecurity training |
| Hack The Box | Hosted cybersecurity training |

Tool availability and installation requirements may differ between local and hosted environments.

## Authorization and Scope

These labs are designed for controlled educational environments.

Follow these rules:

- Scan only applications you own or are explicitly authorized to test.
- Use the assigned target addresses provided by the training platform.
- Follow each room, machine, or module's specific instructions.
- Respect request-rate and automation restrictions.
- Do not scan unrelated infrastructure or other users' machines.
- Do not expose credentials, session cookies, or private configuration files.
- Stop the target environment when the exercise is complete.

A training platform account does not grant permission to scan every system operated by that platform.

## Expected Outcome

After completing Part 07, you should be able to apply Dirsearch in multiple practical environments.

You should understand how to:

- Prepare an assessment environment.
- Identify the correct target.
- Inspect application behavior.
- Select appropriate wordlists and extensions.
- Execute controlled discovery scans.
- Analyze HTTP responses.
- Identify potential false positives.
- Verify resources manually.
- Produce useful assessment reports.

The goal is not simply to execute Dirsearch commands. It is to understand the discovery process and interpret the results correctly.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>