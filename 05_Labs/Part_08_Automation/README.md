# Part 08 — Automation

## Overview

This part focuses on automating Dirsearch workflows using Bash and Python.

Instead of executing every scan manually, you will learn how to create reusable scripts, process scan results programmatically, and build a repeatable assessment pipeline.

The goal is to move from individual command execution to structured and maintainable automation.

## Learning Objectives

By completing this part, you will be able to:

- Automate Dirsearch scans with Bash.
- Process scan results using Python.
- Work with JSON and CSV reports programmatically.
- Build repeatable assessment workflows.
- Organize assessment outputs and execution logs.
- Generate consolidated reports.
- Compare results from different assessment runs.
- Handle errors and preserve assessment history.

## Labs

| Lab | Title | Description |
|---|---|---|
| 37 | [Bash Batch Scanning](37_Bash_Batch_Scanning.md) | Automate multiple authorized Dirsearch scans using Bash scripts and target lists. |
| 38 | [Python Result Processing](38_Python_Result_Processing.md) | Parse, normalize, filter, and export Dirsearch results using Python. |
| 39 | [Repeatable Assessment Pipeline](39_Repeatable_Assessment_Pipeline.md) | Combine Bash automation and Python processing into a repeatable assessment workflow. |

## Recommended Learning Order

Complete the labs in sequence:

1. **Lab 37 — Bash Batch Scanning:** Learn how to automate multiple scans.
2. **Lab 38 — Python Result Processing:** Learn how to analyze and transform scan reports.
3. **Lab 39 — Repeatable Assessment Pipeline:** Integrate scanning, processing, reporting, and comparison.

Each lab builds on concepts introduced in the previous labs.

## Practical Requirements

Before starting this part, make sure you have:

- A working Dirsearch installation.
- Python 3 installed.
- Basic Bash knowledge.
- Familiarity with Dirsearch command-line options.
- Experience generating JSON or CSV reports.
- A local or explicitly authorized testing environment.

## Expected Outcome

After completing this part, you should be able to create an automation workflow that:

- Accepts a predefined list of authorized targets.
- Executes controlled Dirsearch scans.
- Saves individual scan reports.
- Processes results with Python.
- Generates consolidated output.
- Preserves logs and assessment history.
- Compares results across assessment runs.

## Important Notes

All automated scans must remain within explicitly authorized assessment scope.

Automation does not remove the responsibility to verify target authorization, respect testing restrictions, and use appropriate request limits.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>