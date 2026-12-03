# Dirsearch Master Academy

<p align="center">
  <strong>A Structured Learning Path for Dirsearch</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

<p align="center">
  An open-source educational resource for learning Dirsearch, from fundamental concepts to advanced usage, internal architecture, and contributing to the project.
</p>

---

## About the Academy

**Dirsearch Master Academy** is a structured educational project designed to help learners understand and use [Dirsearch](https://github.com/maurosoria/dirsearch) effectively.

The academy goes beyond command examples. It explores how Dirsearch works, how HTTP requests are generated and processed, how results are classified, how advanced scanning workflows are designed, and how the project can be inspected and extended.

The learning material is organized into five parts, containing 58 lessons.

Whether you are new to web content discovery or interested in understanding Dirsearch's internal implementation, this academy provides a progressive learning path.

## Learning Objectives

By completing this academy, you will learn how to:

- Understand the purpose and history of Dirsearch.
- Explain its architecture and request lifecycle.
- Configure targets, wordlists, HTTP requests, and scanning behavior.
- Apply filtering, recursion, and response analysis techniques.
- Build automation workflows using Bash and Python.
- Process and validate machine-readable results.
- Understand the source code and public Python API.
- Debug, test, and contribute to the project.

---

## Academy Structure

<details open>
<summary><strong>Part 01 — Introduction</strong> (4 Lessons)</summary>

Introduces Dirsearch, its purpose, background, and evolution.

| # | Lesson |
|---|---|
| 01 | [Introduction to Dirsearch](Part_01_Introduction/01_Introduction_to_Dirsearch.md) |
| 02 | [What Is Dirsearch?](Part_01_Introduction/02_What_is_Dirsearch.md) |
| 03 | [Why Dirsearch Was Created](Part_01_Introduction/03_Why_Dirsearch_Was_Created.md) |
| 04 | [History and Evolution](Part_01_Introduction/04_History_and_Evolution.md) |

</details>

<details>
<summary><strong>Part 02 — Architecture and Request Lifecycle</strong> (8 Lessons)</summary>

Explores the internal architecture and the sequence of operations performed during a scan.

| # | Lesson |
|---|---|
| 05 | [Dirsearch Architecture](Part_02_Architecture_and_Request_Lifecycle/05_Dirsearch_Architecture.md) |
| 06 | [How Dirsearch Works](Part_02_Architecture_and_Request_Lifecycle/06_How_Dirsearch_Works.md) |
| 07 | [Request Lifecycle](Part_02_Architecture_and_Request_Lifecycle/07_Request_Lifecycle.md) |
| 08 | [URL and Target Parsing](Part_02_Architecture_and_Request_Lifecycle/08_URL_and_Target_Parsing.md) |
| 09 | [Wordlist Processing](Part_02_Architecture_and_Request_Lifecycle/09_Wordlist_Processing.md) |
| 10 | [Request Generation and Dispatch](Part_02_Architecture_and_Request_Lifecycle/10_Request_Generation_and_Dispatch.md) |
| 11 | [Response Processing](Part_02_Architecture_and_Request_Lifecycle/11_Response_Processing.md) |
| 12 | [Result Classification and Queueing](Part_02_Architecture_and_Request_Lifecycle/12_Result_Classification_and_Queueing.md) |

</details>

<details>
<summary><strong>Part 03 — Core Features</strong> (26 Lessons)</summary>

Covers the main Dirsearch features, configuration options, scanning controls, and reporting capabilities.

| # | Lesson |
|---|---|
| 13 | [Target Input Methods](Part_03_Core_Features/13_Target_Input_Methods.md) |
| 14 | [Single and Multiple Targets](Part_03_Core_Features/14_Single_and_Multiple_Targets.md) |
| 15 | [URL Lists and STDIN](Part_03_Core_Features/15_URL_Lists_and_STDIN.md) |
| 16 | [CIDR and Raw Request Input](Part_03_Core_Features/16_CIDR_and_Raw_Request_Input.md) |
| 17 | [Wordlist Selection](Part_03_Core_Features/17_Wordlist_Selection.md) |
| 18 | [Wordlist Templates and EXT](Part_03_Core_Features/18_Wordlist_Templates_and_EXT.md) |
| 19 | [Wordlist Prefixes and Suffixes](Part_03_Core_Features/19_Wordlist_Prefixes_and_Suffixes.md) |
| 20 | [Wordlist Case Transformations](Part_03_Core_Features/20_Wordlist_Case_Transformations.md) |
| 21 | [Extension Handling](Part_03_Core_Features/21_Extension_Handling.md) |
| 22 | [Forced and Overwritten Extensions](Part_03_Core_Features/22_Forced_and_Overwritten_Extensions.md) |
| 23 | [HTTP Methods and Request Body](Part_03_Core_Features/23_HTTP_Methods_and_Request_Body.md) |
| 24 | [Custom Headers and Cookies](Part_03_Core_Features/24_Custom_Headers_and_Cookies.md) |
| 25 | [User Agent and Randomization](Part_03_Core_Features/25_User_Agent_and_Randomization.md) |
| 26 | [Authentication and Proxy Support](Part_03_Core_Features/26_Authentication_and_Proxy_Support.md) |
| 27 | [Recursive and Deep Recursive Scanning](Part_03_Core_Features/27_Recursive_and_Deep_Recursive_Scanning.md) |
| 28 | [Subdirectory Inclusion and Exclusion](Part_03_Core_Features/28_Subdirectory_Inclusion_and_Exclusion.md) |
| 29 | [Status Code Filters](Part_03_Core_Features/29_Status_Code_Filters.md) |
| 30 | [Response Size and Content Filters](Part_03_Core_Features/30_Response_Size_and_Content_Filters.md) |
| 31 | [Wildcard and Soft-404 Calibration](Part_03_Core_Features/31_Wildcard_and_Soft_404_Calibration.md) |
| 32 | [Threads, Retries and Rate Control](Part_03_Core_Features/32_Threads_Retries_and_Rate_Control.md) |
| 33 | [Timeouts and Error Handling](Part_03_Core_Features/33_Timeouts_and_Error_Handling.md) |
| 34 | [Output Formats and Reports](Part_03_Core_Features/34_Output_Formats_and_Reports.md) |
| 35 | [Configuration File](Part_03_Core_Features/35_Configuration_File.md) |
| 36 | [Scan Sessions and Resume](Part_03_Core_Features/36_Scan_Sessions_and_Resume.md) |
| 37 | [Backup File Discovery](Part_03_Core_Features/37_Backup_File_Discovery.md) |
| 38 | [Advanced Dirsearch Workflows](Part_03_Core_Features/38_Advanced_Dirsearch_Workflows.md) |

</details>

<details>
<summary><strong>Part 04 — Advanced Usage and Automation</strong> (12 Lessons)</summary>

Focuses on advanced workflows, scripting, automation, result validation, and troubleshooting.

| # | Lesson |
|---|---|
| 39 | [Advanced Filtering Strategies](Part_04_Advanced_Usage_and_Automation/39_Advanced_Filtering_Strategies.md) |
| 40 | [Raw HTTP Request Workflows](Part_04_Advanced_Usage_and_Automation/40_Raw_HTTP_Request_Workflows.md) |
| 41 | [Authenticated Content Discovery](Part_04_Advanced_Usage_and_Automation/41_Authenticated_Content_Discovery.md) |
| 42 | [Virtual Host and Host Header Testing](Part_04_Advanced_Usage_and_Automation/42_Virtual_Host_and_Host_Header_Testing.md) |
| 43 | [Proxy Chaining and Intercepting Proxies](Part_04_Advanced_Usage_and_Automation/43_Proxy_Chaining_and_Intercepting_Proxies.md) |
| 44 | [Multi-Target Workflows](Part_04_Advanced_Usage_and_Automation/44_Multi_Target_Workflows.md) |
| 45 | [Bash Automation](Part_04_Advanced_Usage_and_Automation/45_Bash_Automation.md) |
| 46 | [Python Automation](Part_04_Advanced_Usage_and_Automation/46_Python_Automation.md) |
| 47 | [JSON and Machine-Readable Output](Part_04_Advanced_Usage_and_Automation/47_JSON_and_Machine_Readable_Output.md) |
| 48 | [Result Validation and Deduplication](Part_04_Advanced_Usage_and_Automation/48_Result_Validation_and_Deduplication.md) |
| 49 | [Troubleshooting Complex Scans](Part_04_Advanced_Usage_and_Automation/49_Troubleshooting_Complex_Scans.md) |
| 50 | [Advanced Operational Workflows](Part_04_Advanced_Usage_and_Automation/50_Advanced_Operational_Workflows.md) |

</details>

<details>
<summary><strong>Part 05 — Internals and Extensibility</strong> (8 Lessons)</summary>

Explores the source code, configuration internals, request backends, Python API, debugging, and contribution workflow.

| # | Lesson |
|---|---|
| 51 | [Project Source Code Layout](Part_05_Internals_and_Extensibility/51_Project_Source_Code_Layout.md) |
| 52 | [Configuration and Defaults Internals](Part_05_Internals_and_Extensibility/52_Configuration_and_Defaults_Internals.md) |
| 53 | [Request Backends and Concurrency](Part_05_Internals_and_Extensibility/53_Request_Backends_and_Concurrency.md) |
| 54 | [Result Handling and Reporting Internals](Part_05_Internals_and_Extensibility/54_Result_Handling_and_Reporting_Internals.md) |
| 55 | [Python API Overview](Part_05_Internals_and_Extensibility/55_Python_API_Overview.md) |
| 56 | [Extending Dirsearch](Part_05_Internals_and_Extensibility/56_Extending_Dirsearch.md) |
| 57 | [Debugging and Testing](Part_05_Internals_and_Extensibility/57_Debugging_and_Testing.md) |
| 58 | [Contributing and Code Review](Part_05_Internals_and_Extensibility/58_Contributing_and_Code_Review.md) |

</details>

---

## Recommended Learning Path

The academy is designed to be followed sequentially.

| Stage | Recommended focus |
|---|---|
| Beginner | Part 01 — Understand Dirsearch |
| Foundation | Part 02 — Understand the architecture |
| Practitioner | Part 03 — Learn the core features |
| Advanced | Part 04 — Build automation workflows |
| Developer | Part 05 — Explore internals and extensibility |

### Recommended Study Method

For each lesson:

1. Read the explanations carefully.
2. Understand the command-line options and examples.
3. Reproduce examples in an authorized environment.
4. Complete the practical exercises.
5. Answer the knowledge-check questions.
6. Review the answer key.
7. Move to the next lesson when you understand the material.

Do not focus only on memorizing commands. Understand what each option changes and how it affects the scanning workflow.

---

## Requirements

The requirements depend on the lesson and the exercises being performed.

Recommended environment:

| Component | Requirement |
|---|---|
| Python | Python 3.11 or newer |
| Dirsearch | Current official release or repository version |
| Operating System | Linux, Windows, or macOS |
| Terminal | Bash, PowerShell, or compatible shell |
| Git | Recommended for source-code lessons |
| Text Editor | VS Code or another editor |
| Python Environment | Virtual environment recommended |

For installation instructions and current dependencies, consult the official [Dirsearch repository](https://github.com/maurosoria/dirsearch) and its documentation.

---

## Installation

The following is a basic source-based setup.

### Clone the Repository

```bash
git clone https://github.com/maurosoria/dirsearch.git
cd dirsearch
```

### Check Python

```bash
python --version
```

### Run Dirsearch

```bash
python3 dirsearch.py -h
```

For the full command-line help:

```bash
python3 dirsearch.py -hh
```

Refer to the official installation documentation for supported installation methods and dependencies.

---

## Responsible Use

Dirsearch is a web content discovery tool. Its use must comply with applicable laws, authorization requirements, and the target owner's rules.

**Only scan systems that you own or have explicit permission to assess.**

Before running a scan:

- Confirm the authorized target.
- Understand the permitted scope.
- Respect rate limits and testing windows.
- Avoid disrupting services.
- Protect authentication credentials and discovered data.
- Follow the applicable disclosure and reporting process.

The academy is intended for educational purposes and authorized security testing.

---

## Documentation Standards

The academy aims to maintain consistent educational material.

Lessons are designed to include:

- A clear overview.
- Learning objectives.
- Technical explanations.
- Command-line examples.
- Practical workflows.
- Hands-on exercises.
- Knowledge-check questions.
- Answer keys.
- Key takeaways.
- References to relevant documentation.

Technical behavior and command-line options should be checked against current official Dirsearch documentation whenever possible.

Because Dirsearch evolves, some implementation details and supported options may change between releases.

Always verify version-sensitive behavior against the version you are using.

---

## Project Information

| Field | Description |
|---|---|
| Project | Dirsearch Master Academy |
| Subject | Dirsearch |
| Content | 58 educational lessons |
| Structure | 5 learning parts |
| Primary Language | English |
| Format | Markdown |
| Official Tool | [Dirsearch](https://github.com/maurosoria/dirsearch) |

---

## Contributing

Contributions that improve the academy are welcome.

Possible contributions include:

- Fixing documentation errors.
- Improving explanations.
- Updating outdated command examples.
- Adding useful practical exercises.
- Improving lesson organization.
- Correcting broken references.

When proposing changes:

1. Explain the problem.
2. Identify the affected lesson.
3. Keep changes focused.
4. Verify technical accuracy.
5. Review Markdown formatting.
6. Submit a clear pull request.

For contributions to the Dirsearch software itself, follow the official project's contribution guidelines.

---

## Official Resources

- [Dirsearch — GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Official Documentation](https://github.com/maurosoria/dirsearch/tree/master/docs)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch — Python API](https://github.com/maurosoria/dirsearch/blob/master/docs/python-api.md)
- [Dirsearch — Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Dirsearch — Issues](https://github.com/maurosoria/dirsearch/issues)
- [Dirsearch — Pull Requests](https://github.com/maurosoria/dirsearch/pulls)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>