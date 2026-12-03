# Dirsearch Master Academy — Reference Library

The `04_Reference/` directory contains a centralized technical reference library for Dirsearch.

Unlike the lesson-based documentation in the academy, these documents are designed for quick lookup. They provide concise explanations of command-line options, input methods, wordlist processing, HTTP behavior, filtering, configuration, and common web file extensions.

Use this directory whenever you need to verify an option, understand a parameter, or quickly find a technical detail without revisiting an entire lesson.

---

## 1. Reference Library

### 1.1 Command Structure and Input

| Document | Description |
|---|---|
| [01 — Dirsearch Command Structure](01_Dirsearch_Command_Structure.md) | General command syntax, command components, and option organization |
| [02 — Target Input Reference](02_Target_Input_Reference.md) | Single targets, multiple targets, URL lists, STDIN, CIDR, and raw HTTP requests |

### 1.2 Wordlists and Extensions

| Document | Description |
|---|---|
| [03 — Wordlist Reference](03_Wordlist_Reference.md) | Wordlist selection, categories, templates, placeholders, and processing backends |
| [04 — Extension Handling Reference](04_Extension_Handling_Reference.md) | Extension selection, forced extensions, overwrite behavior, exclusions, and backup discovery |
| [15 — Common Web File Extensions](15_Common_Web_File_Extensions.md) | Common server-side, client-side, configuration, backup, archive, database, and security-related extensions |

### 1.3 HTTP Requests and Authentication

| Document | Description |
|---|---|
| [05 — HTTP Methods and Request Options](05_HTTP_Methods_and_Request_Options.md) | HTTP methods, request bodies, request files, headers, and redirect handling |
| [06 — Headers, Cookies, and Authentication](06_Headers_Cookies_and_Authentication.md) | Custom headers, cookies, authentication types, user agents, and client certificates |

### 1.4 Recursion and Response Filtering

| Document | Description |
|---|---|
| [07 — Recursion and Subdirectory Options](07_Recursion_and_Subdirectory_Options.md) | Recursive scanning, recursion depth, recursion status codes, and subdirectory controls |
| [08 — Status and Response Filters](08_Status_and_Response_Filters.md) | HTTP status filters, response-size filters, text and regex filters, and wildcard calibration |
| [14 — Common HTTP Status Codes](14_Common_HTTP_Status_Codes.md) | HTTP status code classes, common responses, and their relevance to directory discovery |

### 1.5 Network and Execution

| Document | Description |
|---|---|
| [09 — Proxy and Network Options](09_Proxy_and_Network_Options.md) | Proxy configuration, proxy authentication, Tor, network interfaces, and routing-related options |
| [10 — Threads, Rate Limits, and Timeouts](10_Threads_Rate_Limits_and_Timeouts.md) | Execution modes, concurrency, request rates, delays, retries, and timeout controls |

### 1.6 Output, Configuration, and Sessions

| Document | Description |
|---|---|
| [11 — Output Formats and Report Options](11_Output_Formats_and_Report_Options.md) | Report formats, output files, logging, response saving, and terminal output controls |
| [12 — Configuration Reference](12_Configuration_Reference.md) | Configuration file structure, sections, configuration paths, and environment variables |
| [13 — Session Management Reference](13_Session_Management_Reference.md) | Session creation, session restoration, session identifiers, and session storage |

---

## 2. How to Use This Directory

The reference library is organized around practical tasks.

| If You Need To... | Start With |
|---|---|
| Understand the general Dirsearch command | `01_Dirsearch_Command_Structure.md` |
| Choose a target input method | `02_Target_Input_Reference.md` |
| Select or customize a wordlist | `03_Wordlist_Reference.md` |
| Understand extension processing | `04_Extension_Handling_Reference.md` |
| Configure an HTTP request | `05_HTTP_Methods_and_Request_Options.md` |
| Configure cookies or authentication | `06_Headers_Cookies_and_Authentication.md` |
| Enable recursive discovery | `07_Recursion_and_Subdirectory_Options.md` |
| Filter unwanted responses | `08_Status_and_Response_Filters.md` |
| Configure proxies | `09_Proxy_and_Network_Options.md` |
| Adjust execution and request limits | `10_Threads_Rate_Limits_and_Timeouts.md` |
| Save or export scan results | `11_Output_Formats_and_Report_Options.md` |
| Configure Dirsearch globally | `12_Configuration_Reference.md` |
| Resume a previous scan | `13_Session_Management_Reference.md` |
| Interpret an HTTP status code | `14_Common_HTTP_Status_Codes.md` |
| Identify common web file extensions | `15_Common_Web_File_Extensions.md` |

---

## 3. Recommended Learning Order

For learners who are new to Dirsearch, the following order provides a practical introduction to the reference material:

1. Command structure and target input.
2. Wordlist selection and extension handling.
3. HTTP methods, headers, and authentication.
4. Recursion and response filtering.
5. Proxy and network configuration.
6. Threads, rate limits, and timeouts.
7. Output formats and configuration.
8. Session management.
9. HTTP status codes and common web file extensions.

This order complements the main academy lessons and can be used as a quick revision path.

---

## 4. Important Notes

- These documents are reference materials, not replacements for the main lessons.
- Command-line options and defaults may change between Dirsearch versions.
- Always check the installed version's help output when an option behaves differently.
- Use `python3 dirsearch.py -h` for basic help.
- Use `python3 dirsearch.py -hh` for extended help.
- Consult the official documentation for the latest supported behavior.
- Perform scanning only against systems you own or have explicit authorization to assess.

---

## 5. Official Resources

| Resource | Description |
|---|---|
| [Dirsearch GitHub Repository](https://github.com/maurosoria/dirsearch) | Official source code and project information |
| [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md) | Usage instructions and practical examples |
| [Dirsearch Options Reference](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md) | Command-line option reference |
| [Dirsearch Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md) | Wordlist configuration and processing |
| [Dirsearch Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md) | Configuration file details |
| [Dirsearch Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md) | Version history and changes |

---

## 6. Directory Structure

```text
04_Reference/
├── 01_Dirsearch_Command_Structure.md
├── 02_Target_Input_Reference.md
├── 03_Wordlist_Reference.md
├── 04_Extension_Handling_Reference.md
├── 05_HTTP_Methods_and_Request_Options.md
├── 06_Headers_Cookies_and_Authentication.md
├── 07_Recursion_and_Subdirectory_Options.md
├── 08_Status_and_Response_Filters.md
├── 09_Proxy_and_Network_Options.md
├── 10_Threads_Rate_Limits_and_Timeouts.md
├── 11_Output_Formats_and_Report_Options.md
├── 12_Configuration_Reference.md
├── 13_Session_Management_Reference.md
├── 14_Common_HTTP_Status_Codes.md
├── 15_Common_Web_File_Extensions.md
└── README.md
```

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>