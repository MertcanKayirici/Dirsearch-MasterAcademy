# Dirsearch Master Academy — Labs

## Overview

Welcome to the practical laboratory section of Dirsearch Master Academy.

This section provides hands-on exercises designed to help you understand and apply Dirsearch in controlled environments.

The labs follow a progressive learning path, starting with installation and basic content discovery, then moving through advanced configuration, HTTP behavior, authentication, recursion, filtering, performance, reporting, and automation.

Each lab focuses on practical execution, technical understanding, result interpretation, and independent problem-solving.

## Learning Objectives

By completing all labs, you will be able to:

- Install and configure Dirsearch.
- Perform basic and advanced content discovery.
- Work with custom wordlists and extensions.
- Understand HTTP methods, headers, cookies, and authentication.
- Configure recursive scanning.
- Apply status-code and response-based filters.
- Manage request rates, timeouts, and proxies.
- Generate and interpret scan reports.
- Perform controlled web application assessments.
- Use Dirsearch in CTF and training environments.
- Automate scans with Bash.
- Process results with Python.
- Build repeatable assessment pipelines.

## Lab Structure

The practical curriculum is divided into eight parts.

| Part | Section | Labs | Focus |
|---|---|---:|---|
| 01 | [Basics](Part_01_Basics/README.md) | 01–05 | Environment, installation, first scans, target URLs, and wordlists |
| 02 | [Wordlists and Extensions](Part_02_Wordlists_and_Extensions/README.md) | 06–10 | Custom wordlists, extensions, prefixes, suffixes, and multiple wordlists |
| 03 | [HTTP and Authentication](Part_03_HTTP_and_Authentication/README.md) | 11–15 | HTTP methods, headers, cookies, authentication, and raw requests |
| 04 | [Recursive Discovery and Filters](Part_04_Recursive_Discovery_and_Filters/README.md) | 16–21 | Recursive scanning, subdirectories, status codes, response filters, and soft 404s |
| 05 | [Performance and Proxy](Part_05_Performance_and_Proxy/README.md) | 22–25 | Threads, rate limits, retries, timeouts, and proxies |
| 06 | [Output and Real World](Part_06_Output_and_Real_World/README.md) | 26–31 | Reports, sessions, backup discovery, application assessment, and multiple targets |
| 07 | [CTF and Training Applications](Part_07_CTF_and_Training_Applications/README.md) | 32–36 | Local applications, DVWA, Mutillidae, TryHackMe, and HTB workflows |
| 08 | [Automation](Part_08_Automation/README.md) | 37–39 | Bash automation, Python processing, and repeatable assessment pipelines |

**Total: 39 practical labs across 8 parts.**

---

## Part 01 — Basics

**Labs 01–05**

Learn the fundamentals of the Dirsearch environment and perform your first content discovery scans.

| Lab | Title |
|---|---|
| 01 | [Lab Environment](Part_01_Basics/01_Lab_Environment.md) |
| 02 | [Dirsearch Installation](Part_01_Basics/02_Dirsearch_Installation.md) |
| 03 | [First Dirsearch Scan](Part_01_Basics/03_First_Dirsearch_Scan.md) |
| 04 | [Target URL and Base Path](Part_01_Basics/04_Target_URL_and_Base_Path.md) |
| 05 | [Basic Wordlist Usage](Part_01_Basics/05_Basic_Wordlist_Usage.md) |

**Expected Outcome:** Understand the environment, install Dirsearch, configure a target, and perform basic scans.

---

## Part 02 — Wordlists and Extensions

**Labs 06–10**

Explore how wordlists and extension handling affect content discovery.

| Lab | Title |
|---|---|
| 06 | [Custom Wordlists](Part_02_Wordlists_and_Extensions/06_Custom_Wordlists.md) |
| 07 | [Extension Discovery](Part_02_Wordlists_and_Extensions/07_Extension_Discovery.md) |
| 08 | [EXT Token and Force Extensions](Part_02_Wordlists_and_Extensions/08_EXT_Token_and_Force_Extensions.md) |
| 09 | [Prefixes, Suffixes, and Case](Part_02_Wordlists_and_Extensions/09_Prefixes_Suffixes_and_Case.md) |
| 10 | [Multiple Wordlists](Part_02_Wordlists_and_Extensions/10_Multiple_Wordlists.md) |

**Expected Outcome:** Build effective wordlist configurations and understand how Dirsearch generates candidate paths.

---

## Part 03 — HTTP and Authentication

**Labs 11–15**

Understand how HTTP request configuration and authentication influence discovery results.

| Lab | Title |
|---|---|
| 11 | [HTTP Method Selection](Part_03_HTTP_and_Authentication/11_HTTP_Method_Selection.md) |
| 12 | [Custom Headers](Part_03_HTTP_and_Authentication/12_Custom_Headers.md) |
| 13 | [Cookie-Based Authentication](Part_03_HTTP_and_Authentication/13_Cookie_Based_Authentication.md) |
| 14 | [Authenticated Scan with Test Account](Part_03_HTTP_and_Authentication/14_Authenticated_Scan_with_Test_Account.md) |
| 15 | [Raw Request File](Part_03_HTTP_and_Authentication/15_Raw_Request_File.md) |

**Expected Outcome:** Configure HTTP requests and perform authorized content discovery with test authentication.

---

## Part 04 — Recursive Discovery and Filters

**Labs 16–21**

Learn how recursive scanning and response filtering improve the discovery process.

| Lab | Title |
|---|---|
| 16 | [Recursive Scanning](Part_04_Recursive_Discovery_and_Filters/16_Recursive_Scanning.md) |
| 17 | [Recursion Depth and Status](Part_04_Recursive_Discovery_and_Filters/17_Recursion_Depth_and_Status.md) |
| 18 | [Subdirectory Scanning](Part_04_Recursive_Discovery_and_Filters/18_Subdirectory_Scanning.md) |
| 19 | [Status Code Filtering](Part_04_Recursive_Discovery_and_Filters/19_Status_Code_Filtering.md) |
| 20 | [Response Size and Text Filters](Part_04_Recursive_Discovery_and_Filters/20_Response_Size_and_Text_Filters.md) |
| 21 | [Soft 404 and Wildcard Responses](Part_04_Recursive_Discovery_and_Filters/21_Soft_404_and_Wildcard_Responses.md) |

**Expected Outcome:** Configure recursive discovery and distinguish meaningful responses from misleading results.

---

## Part 05 — Performance and Proxy

**Labs 22–25**

Explore request performance, network behavior, and proxy configuration.

| Lab | Title |
|---|---|
| 22 | [Thread Configuration](Part_05_Performance_and_Proxy/22_Thread_Configuration.md) |
| 23 | [Rate Limit and Retry Handling](Part_05_Performance_and_Proxy/23_Rate_Limit_and_Retry_Handling.md) |
| 24 | [Timeout and Connection Errors](Part_05_Performance_and_Proxy/24_Timeout_and_Connection_Errors.md) |
| 25 | [HTTP and SOCKS Proxy](Part_05_Performance_and_Proxy/25_HTTP_and_SOCKS_Proxy.md) |

**Expected Outcome:** Configure controlled scanning behavior and troubleshoot common network issues.

---

## Part 06 — Output and Real World

**Labs 26–31**

Learn how to preserve scan results and apply Dirsearch to practical assessment scenarios.

| Lab | Title |
|---|---|
| 26 | [Save and Interpret Reports](Part_06_Output_and_Real_World/26_Save_and_Interpret_Reports.md) |
| 27 | [JSON and CSV Results](Part_06_Output_and_Real_World/27_JSON_and_CSV_Results.md) |
| 28 | [Scan Session Save and Resume](Part_06_Output_and_Real_World/28_Scan_Session_Save_and_Resume.md) |
| 29 | [Backup File Discovery](Part_06_Output_and_Real_World/29_Backup_File_Discovery.md) |
| 30 | [Web Application Content Assessment](Part_06_Output_and_Real_World/30_Web_Application_Content_Assessment.md) |
| 31 | [Multi-Target Assessment](Part_06_Output_and_Real_World/31_Multi_Target_Assessment.md) |

**Expected Outcome:** Save, interpret, and organize assessment results across different scenarios.

---

## Part 07 — CTF and Training Applications

**Labs 32–36**

Apply Dirsearch knowledge in local training applications and authorized cybersecurity learning environments.

| Lab | Title |
|---|---|
| 32 | [Local Web Application](Part_07_CTF_and_Training_Applications/32_Local_Web_Application.md) |
| 33 | [DVWA Content Discovery](Part_07_CTF_and_Training_Applications/33_DVWA_Content_Discovery.md) |
| 34 | [Mutillidae Content Discovery](Part_07_CTF_and_Training_Applications/34_Mutillidae_Content_Discovery.md) |
| 35 | [TryHackMe Dirsearch Workflow](Part_07_CTF_and_Training_Applications/35_TryHackMe_Dirsearch_Workflow.md) |
| 36 | [HTB Web Enumeration Workflow](Part_07_CTF_and_Training_Applications/36_HTB_Web_Enumeration_Workflow.md) |

**Expected Outcome:** Apply Dirsearch in practical training environments and interpret discovery results in context.

---

## Part 08 — Automation

**Labs 37–39**

Combine Bash and Python to automate and organize repeatable assessments.

| Lab | Title |
|---|---|
| 37 | [Bash Batch Scanning](Part_08_Automation/37_Bash_Batch_Scanning.md) |
| 38 | [Python Result Processing](Part_08_Automation/38_Python_Result_Processing.md) |
| 39 | [Repeatable Assessment Pipeline](Part_08_Automation/39_Repeatable_Assessment_Pipeline.md) |

**Expected Outcome:** Build reusable assessment workflows that execute scans, process results, and generate consolidated reports.

---

## Recommended Learning Path

Follow the parts in order:

```text
Part 01 — Basics
       |
       v
Part 02 — Wordlists and Extensions
       |
       v
Part 03 — HTTP and Authentication
       |
       v
Part 04 — Recursive Discovery and Filters
       |
       v
Part 05 — Performance and Proxy
       |
       v
Part 06 — Output and Real World
       |
       v
Part 07 — CTF and Training Applications
       |
       v
Part 08 — Automation
```

Each part builds on the knowledge and practical experience developed in previous sections.

## Lab Completion Tracking

Use this checklist to track your progress.

- [ ] Part 01 — Basics
- [ ] Part 02 — Wordlists and Extensions
- [ ] Part 03 — HTTP and Authentication
- [ ] Part 04 — Recursive Discovery and Filters
- [ ] Part 05 — Performance and Proxy
- [ ] Part 06 — Output and Real World
- [ ] Part 07 — CTF and Training Applications
- [ ] Part 08 — Automation

## General Lab Guidelines

### Authorization

Only perform scans against:

- Systems you own.
- Local training applications.
- CTF environments where testing is permitted.
- Systems for which you have explicit authorization.

### Practical Approach

For each lab:

1. Read the objectives.
2. Prepare the required environment.
3. Understand the relevant Dirsearch options.
4. Execute the practical exercises.
5. Inspect the generated results.
6. Complete the knowledge check.
7. Verify the completion checklist.
8. Document important findings.

### Documentation

Keep notes about:

- Commands you used.
- Important options.
- Unexpected behavior.
- Errors and troubleshooting steps.
- Findings and their verification.
- Lessons learned.

Do not treat every discovered path as a security vulnerability. Discovery is only the beginning of analysis.

---

## Final Goal

After completing all 39 labs, you should be able to use Dirsearch confidently in controlled web content discovery assessments.

You should understand not only how to execute commands, but also how to configure scans, interpret responses, troubleshoot issues, preserve results, and automate repeatable workflows.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>