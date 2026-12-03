# Dirsearch Master Academy

## Dirsearch Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** Current Dirsearch releases

---

### Description

This cheat sheet provides a practical reference to commonly used Dirsearch commands, options, wordlist configurations, web path discovery techniques, and reporting capabilities.

It is designed for cybersecurity students, penetration testers, web application security researchers, and security professionals who need a quick reference during authorized assessments.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Syntax

The following commands demonstrate the most common ways to execute a Dirsearch scan.

| Command | Description |
|---|---|
| `python3 dirsearch.py -u https://example.com` | Perform a basic web path discovery scan. |
| `python3 dirsearch.py -u https://example.com -e php` | Search for PHP-related resources. |
| `python3 dirsearch.py -u https://example.com -e php,html,js` | Search using multiple extensions. |
| `python3 dirsearch.py -u https://example.com -w wordlist.txt` | Use a custom wordlist. |
| `python3 dirsearch.py -u https://example.com -r` | Enable recursive discovery. |
| `python3 dirsearch.py -u https://example.com -t 20` | Configure the number of threads. |

### Syntax

```bash
python3 dirsearch.py [OPTIONS]
```

### General Structure

```bash
python3 dirsearch.py -u <TARGET_URL> [WORDLIST_OPTIONS] [EXTENSION_OPTIONS] [SCAN_OPTIONS] [FILTER_OPTIONS] [OUTPUT_OPTIONS]
```

### Alternative Executable

When Dirsearch is installed as a command-line application:

```bash
dirsearch -u https://example.com
```

### Example Commands

```bash
# Basic discovery
python3 dirsearch.py -u https://example.com

# Specify extensions
python3 dirsearch.py -u https://example.com -e php,html,js

# Use a custom wordlist
python3 dirsearch.py -u https://example.com -w wordlist.txt

# Recursive discovery
python3 dirsearch.py -u https://example.com -r

# Save results
python3 dirsearch.py -u https://example.com --json-report report.json
```

### Notes

- `-u` specifies the target URL.
- `-e` specifies file extensions.
- `-w` specifies custom wordlists.
- Dirsearch performs web path discovery using HTTP requests.
- The exact available options depend on the installed version.
- Use `python3 dirsearch.py -hh` to inspect the complete help output.

---

# 2. Target Specification

Target specification determines which web application or systems Dirsearch will assess.

## Single Target

| Command | Description |
|---|---|
| `-u https://example.com` | Specify a target URL. |
| `-u https://example.com/admin` | Specify a target with a base path. |

Example:

```bash
python3 dirsearch.py -u https://example.com
```

## Multiple Targets

```bash
python3 dirsearch.py -u https://example.com -u https://test.example.com
```

Specify multiple URLs using repeated target arguments.

## URL List

```bash
python3 dirsearch.py -l targets.txt
```

Example `targets.txt`:

```text
https://example.com
https://test.example.com
http://localhost:8080
```

## Standard Input

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

Read target URLs from standard input.

## CIDR Target

```bash
python3 dirsearch.py --cidr 192.168.1.0/24
```

Specify an authorized network range for web path discovery.

## Raw HTTP Request

```bash
python3 dirsearch.py --raw request.txt
```

Use a raw HTTP request stored in a file.

Example `request.txt`:

```http
GET / HTTP/1.1
Host: localhost:8080
User-Agent: Mozilla/5.0
Accept: */*
```

## Target Specification Summary

| Target Type | Option |
|---|---|
| Single URL | `-u` |
| Multiple URLs | Repeated `-u` |
| URL List | `-l` |
| Standard Input | `--stdin` |
| CIDR | `--cidr` |
| Raw Request | `--raw` |

### Best Practices

- Verify target URLs before scanning.
- Use URL lists for multiple authorized applications.
- Specify the correct base path when assessing a particular application section.
- Use raw requests when custom HTTP request details are required.
- Keep target scope limited to explicitly authorized systems.

---

# 3. Wordlist Selection

Wordlists contain the path candidates Dirsearch uses during discovery.

## Common Wordlist Options

| Option | Description |
|---|---|
| `-w WORDLIST` | Specify a custom wordlist. |
| `--wordlists WORDLISTS` | Specify one or more wordlists. |
| `--prefixes PREFIXES` | Add prefixes to wordlist entries. |
| `--suffixes SUFFIXES` | Add suffixes to wordlist entries. |
| `-U` | Convert entries to uppercase. |
| `-L` | Convert entries to lowercase. |
| `-C` | Capitalize wordlist entries. |

## Custom Wordlist

```bash
python3 dirsearch.py -u https://example.com -w wordlist.txt
```

## Multiple Wordlists

```bash
python3 dirsearch.py -u https://example.com -w common.txt,admin.txt
```

## Prefixes

```bash
python3 dirsearch.py -u https://example.com --prefixes dev_,test_
```

## Suffixes

```bash
python3 dirsearch.py -u https://example.com --suffixes .bak,.old
```

Suffixes are applied to file-like wordlist entries, not directory entries.

## Wordlist Transformations

```bash
# Uppercase
python3 dirsearch.py -u https://example.com -U

# Lowercase
python3 dirsearch.py -u https://example.com -L

# Capitalize
python3 dirsearch.py -u https://example.com -C
```

### Best Practices

- Select wordlists appropriate to the target technology.
- Prefer focused wordlists when possible.
- Avoid unnecessarily large dictionaries.
- Understand how prefixes, suffixes, and transformations affect generated paths.

---

# 4. Extension Specification

Extensions allow Dirsearch to search for resources with particular file types.

## Common Extension Options

| Option | Description |
|---|---|
| `-e EXTENSIONS` | Specify extensions. |
| `-X EXTENSIONS` | Exclude extensions. |
| `-f` | Force extensions onto every wordlist entry. |
| `--only-selected` | Remove paths with extensions outside the selected list while retaining extensionless entries. |
| `--remove-extensions` | Remove extensions from wordlist paths. |

## Common Web Extensions

| Extension | Typical Resource |
|---|---|
| `.php` | PHP application |
| `.html` | HTML document |
| `.htm` | HTML document |
| `.js` | JavaScript file |
| `.asp` | ASP application |
| `.aspx` | ASP.NET application |
| `.jsp` | Java web application |
| `.json` | JSON resource |
| `.xml` | XML resource |
| `.txt` | Text file |
| `.bak` | Backup file |
| `.zip` | Archive file |

## Specify Extensions

```bash
python3 dirsearch.py -u https://example.com -e php
```

## Multiple Extensions

```bash
python3 dirsearch.py -u https://example.com -e php,html,js,txt
```

## Exclude Extensions

```bash
python3 dirsearch.py -u https://example.com -X jpg,png,gif
```

## Force Extensions

```bash
python3 dirsearch.py -u https://example.com -e php,html -f
```

## Remove Extensions

```bash
python3 dirsearch.py -u https://example.com -e php --remove-extensions
```

### Important: Extension Behavior

Dirsearch supports different extension-processing behaviors.

| Behavior | Description |
|---|---|
| Normal extension handling | Replaces `%EXT%` placeholders in applicable wordlist entries. |
| Force extensions (`-f`) | Adds selected extensions to every wordlist entry. |
| Exclude extensions (`-X`) | Removes entries matching excluded extensions. |
| Remove extensions | Removes extensions from wordlist paths. |

These options should not be treated as interchangeable.

### Best Practices

- Select extensions based on the application's technology.
- Avoid scanning unnecessary file types.
- Understand the difference between normal and forced extension handling.
- Use backup-related discovery only within an authorized assessment.

---

# 5. Recursive Discovery

Recursive discovery allows Dirsearch to continue searching inside discovered directories.

## Common Options

| Option | Description |
|---|---|
| `-r` | Enable recursive discovery. |
| `--recursion-depth` | Set maximum recursion depth where supported by the installed version. |
| `--max-recursion-depth` | Maximum recursion depth in versions using this option name. |
| `--recursion-status` | Define status codes that trigger recursive scanning. |
| `--force-recursive` | Recursively scan all discovered paths. |
| `--deep-recursive` | Recursively examine different depths of discovered paths. |
| `--subdirs` | Specify subdirectories to scan. |
| `--exclude-subdirs` | Exclude specific subdirectories from recursive scanning. |

## Enable Recursion

```bash
python3 dirsearch.py -u https://example.com -r
```

## Limit Recursion Depth

```bash
python3 dirsearch.py -u https://example.com -r --max-recursion-depth 3
```

## Configure Recursion Status Codes

```bash
python3 dirsearch.py -u https://example.com -r --recursion-status 200-399
```

## Force Recursive Scanning

```bash
python3 dirsearch.py -u https://example.com -r --force-recursive
```

## Deep Recursive Scanning

```bash
python3 dirsearch.py -u https://example.com -r --deep-recursive
```

## Exclude Subdirectories

```bash
python3 dirsearch.py -u https://example.com -r --exclude-subdirs images/,css/,media/
```

## Specify Subdirectories

```bash
python3 dirsearch.py -u https://example.com --subdirs /,admin/,api/
```

### Best Practices

- Begin with a non-recursive scan to understand the application.
- Enable recursion when additional directory discovery is needed.
- Set a reasonable recursion depth.
- Exclude irrelevant directories.
- Monitor request volume during recursive assessments.

---

# 6. HTTP Request Configuration

Dirsearch supports customization of HTTP requests.

## Common Request Options

| Option | Description |
|---|---|
| `-m METHOD` | Specify the HTTP method. |
| `-d DATA` | Specify HTTP request data. |
| `--data-file FILE` | Read request data from a file. |
| `-H HEADER` | Add a custom HTTP header. |
| `--header-list FILE` | Read headers from a file. |
| `--user-agent USERAGENT` | Set a custom User-Agent. |
| `--random-agent` | Select a random User-Agent. |
| `--cookie COOKIE` | Specify cookies. |
| `-F` | Follow HTTP redirects. |

## HTTP Method

```bash
python3 dirsearch.py -u https://example.com -m GET
```

## POST Request

```bash
python3 dirsearch.py -u https://example.com -m POST -d "username=test"
```

## Custom Header

```bash
python3 dirsearch.py -u https://example.com -H "X-Test: value"
```

## Multiple Headers

```bash
python3 dirsearch.py -u https://example.com \
  -H "Accept: */*" \
  -H "Referer: https://example.com"
```

## Cookie

```bash
python3 dirsearch.py -u https://example.com --cookie "session=LAB_SESSION"
```

## Custom User-Agent

```bash
python3 dirsearch.py -u https://example.com --user-agent "Mozilla/5.0"
```

## Random User-Agent

```bash
python3 dirsearch.py -u https://example.com --random-agent
```

## Follow Redirects

```bash
python3 dirsearch.py -u https://example.com -F
```

### Best Practices

- Use the HTTP method required by the application.
- Keep test credentials and session cookies secure.
- Use custom headers only when needed.
- Understand how redirects affect discovered paths.

---

# 7. Authentication

Some web applications require authentication before protected paths can be accessed.

## Authentication Options

| Option | Description |
|---|---|
| `--auth` | Specify authentication credentials. |
| `--auth-type` | Select the supported authentication type. |
| `--cookie` | Provide session cookies. |

## Basic Authentication

```bash
python3 dirsearch.py -u https://example.com \
  --auth "labuser:labpassword" \
  --auth-type basic
```

## Cookie-Based Authentication

```bash
python3 dirsearch.py -u https://example.com \
  --cookie "session=LAB_SESSION"
```

### Notes

- Authentication support depends on the installed version and selected request backend.
- Use only authorized test accounts.
- Never commit real credentials or session tokens to GitHub.
- Successful authentication does not necessarily provide access to every application resource.

---

# 8. Response Filtering

Response filtering helps reduce irrelevant results and improve the quality of discovery.

## Common Filtering Options

| Option | Description |
|---|---|
| `-i CODES` | Include selected HTTP status codes. |
| `-x CODES` | Exclude selected HTTP status codes. |
| `--exclude-sizes` | Exclude responses by size. |
| `--exclude-texts` | Exclude responses containing specified text. |
| `--exclude-regexps` | Exclude responses matching regular expressions. |
| `--exclude-redirects` | Exclude matching redirect responses. |
| `--exclude-content` | Exclude responses matching content from a specified path. |
| `--skip-on-status` | Skip a target when specified status codes occur. |
| `--minimal` | Set minimum response length where supported. |
| `--maximal` | Set maximum response length where supported. |

## Include Status Codes

```bash
python3 dirsearch.py -u https://example.com -i 200,301,302
```

## Exclude Status Codes

```bash
python3 dirsearch.py -u https://example.com -x 404,500-599
```

## Exclude Response Sizes

```bash
python3 dirsearch.py -u https://example.com --exclude-sizes 123B,4KB
```

## Exclude Response Text

```bash
python3 dirsearch.py -u https://example.com --exclude-texts "Not Found","Access Denied"
```

## Exclude Regular Expressions

```bash
python3 dirsearch.py -u https://example.com --exclude-regexps "^Error$"
```

## Exclude Redirects

```bash
python3 dirsearch.py -u https://example.com --exclude-redirects "https://example.com/login"
```

### Important Notes

- HTTP status codes do not independently determine whether a resource is useful.
- Some applications return custom error pages with status code 200.
- Wildcard responses and soft-404 behavior can create false positives.
- Validate interesting findings manually.

---

# 9. Performance and Rate Control

Performance options control request concurrency, delays, timeouts, and retries.

## Common Options

| Option | Description |
|---|---|
| `-t THREADS` | Configure the number of threads. |
| `-s DELAY` | Set delay between requests. |
| `--timeout` | Configure connection timeout. |
| `--max-rate` | Limit requests per second. |
| `--retries` | Configure retries for failed requests. |
| `--max-time` | Set maximum scan runtime. |

## Thread Configuration

```bash
python3 dirsearch.py -u https://example.com -t 20
```

## Request Delay

```bash
python3 dirsearch.py -u https://example.com -s 0.5
```

## Connection Timeout

```bash
python3 dirsearch.py -u https://example.com --timeout 10
```

## Maximum Request Rate

```bash
python3 dirsearch.py -u https://example.com --max-rate 10
```

## Retry Configuration

```bash
python3 dirsearch.py -u https://example.com --retries 2
```

## Maximum Runtime

```bash
python3 dirsearch.py -u https://example.com --max-time 300
```

### Best Practices

- Start with conservative request settings.
- Monitor server responses.
- Respect application rate limits.
- Avoid excessive concurrency.
- Reduce request volume when encountering HTTP 429 responses.
- Remember that high request volume can affect service availability.

---

# 10. Proxy Configuration

Dirsearch supports HTTP and SOCKS proxy configurations.

## Common Options

| Option | Description |
|---|---|
| `--proxy` | Specify a proxy server. |
| `--proxy-list` | Specify a file containing proxy servers. |
| `--replay-proxy` | Replay discovered paths through a proxy. |

## HTTP Proxy

```bash
python3 dirsearch.py -u https://example.com --proxy 127.0.0.1:8080
```

## SOCKS5 Proxy

```bash
python3 dirsearch.py -u https://example.com --proxy socks5://127.0.0.1:9050
```

## Proxy List

```bash
python3 dirsearch.py -u https://example.com --proxy-list proxies.txt
```

### Best Practices

- Use proxies for authorized traffic inspection and routing.
- Verify proxy connectivity before scanning.
- Do not treat proxy usage as permission to bypass access restrictions.
- Be aware that supported proxy types depend on the request backend.

---

# 11. Backup File Discovery

Backup discovery helps identify potentially exposed backup and archived resources.

## Common Option

| Option | Description |
|---|---|
| `--find-backup` | Generate backup candidates after matching files. |

## Basic Example

```bash
python3 dirsearch.py -u https://example.com --find-backup
```

## Example Concept

If Dirsearch discovers:

```text
/config.php
```

Backup discovery may generate candidates such as:

```text
/config.php~
/config.php.bak
/config.bak
```

### Best Practices

- Use backup discovery only on authorized applications.
- Validate whether discovered files are accessible.
- Treat exposed configuration and backup files as potentially sensitive.
- Do not download or disclose sensitive data unnecessarily.

---

# 12. Output and Reporting

Dirsearch supports multiple reporting formats.

## Common Report Options

| Option | Description |
|---|---|
| `--simple-report` | Generate a simple report. |
| `--plain-text-report` | Generate a plain-text report. |
| `--json-report` | Generate a JSON report. |
| `--xml-report` | Generate an XML report. |
| `--markdown-report` | Generate a Markdown report. |
| `--csv-report` | Generate a CSV report. |

## JSON Report

```bash
python3 dirsearch.py -u https://example.com \
  --json-report report.json
```

## XML Report

```bash
python3 dirsearch.py -u https://example.com \
  --xml-report report.xml
```

## CSV Report

```bash
python3 dirsearch.py -u https://example.com \
  --csv-report report.csv
```

## Markdown Report

```bash
python3 dirsearch.py -u https://example.com \
  --markdown-report report.md
```

## Simple Report

```bash
python3 dirsearch.py -u https://example.com \
  --simple-report report.txt
```

### Output Format Comparison

| Format | Advantages | Best For |
|---|---|---|
| Simple | Minimal output | Quick review |
| Plain Text | Human-readable | Documentation |
| JSON | Structured data | Automation |
| XML | Structured data | Integration |
| Markdown | Readable documentation | Reports |
| CSV | Tabular data | Spreadsheet analysis |

### Best Practices

- Save important assessment results.
- Use descriptive filenames.
- Keep reports organized by target and assessment date.
- Prefer structured formats for automation.
- Review findings before including them in a report.

---

# 13. Sessions and Scan Management

Dirsearch supports session management and scan progress handling.

## Common Session Options

| Option | Description |
|---|---|
| `-s SESSION_FILE` | Specify a session file where supported. |
| `--list-sessions` | List available resumable sessions. |
| `--sessions-dir` | Specify the session directory. |

## Pause Scan

Press:

```text
CTRL + C
```

Dirsearch can present options for saving progress, continuing later, or skipping the current target or subdirectory.

## Session Management

```bash
python3 dirsearch.py --list-sessions
```

### Notes

- Session behavior depends on the installed release.
- Preserve session files when you intend to resume an assessment.
- Consult the installed version's help output for exact session commands.

---

# 14. Configuration

Dirsearch provides configuration support for managing default behavior.

## Configuration Option

| Option | Description |
|---|---|
| `--config` | Specify a configuration file. |

Example:

```bash
python3 dirsearch.py -u https://example.com --config config.ini
```

Configuration files can be used to customize supported settings such as:

- Default extensions.
- Wordlist paths.
- Thread settings.
- Timeout values.
- Output behavior.
- Request settings.

### Notes

- Configuration keys can change between releases.
- Check the configuration file included with your installed version.
- Avoid storing credentials in shared configuration files.

---

# 15. Troubleshooting

Common issues encountered during Dirsearch operations.

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Connection refused | Service unavailable | Verify the target service. |
| Connection timeout | Network or server delay | Review timeout and connectivity. |
| HTTP 403 | Access restrictions | Review application permissions. |
| HTTP 404 | Resource not found | Validate the discovered path. |
| HTTP 429 | Rate limiting | Reduce request rate. |
| SSL error | TLS configuration issue | Verify HTTPS connectivity. |
| No results | Incorrect wordlist or scope | Review target and dictionary. |
| Too many results | Wildcard or soft-404 responses | Validate filtering and calibration. |
| Invalid option | Version mismatch | Inspect `-hh` output. |

## Help Commands

```bash
# Version
python3 dirsearch.py --version

# Common help
python3 dirsearch.py -h

# Complete help
python3 dirsearch.py -hh
```

### Troubleshooting Checklist

- Verify the target URL.
- Confirm that the web application is reachable.
- Check the installed Dirsearch version.
- Verify the selected wordlist.
- Review the selected extensions.
- Check HTTP status codes.
- Review timeout and rate settings.
- Investigate wildcard and soft-404 responses.

---

# 16. Common Command Combinations

The following examples combine multiple Dirsearch options for common authorized assessment scenarios.

## Basic Web Discovery

```bash
python3 dirsearch.py -u https://example.com
```

## Technology-Specific Discovery

```bash
python3 dirsearch.py -u https://example.com -e php,html,js
```

## Custom Wordlist and Extensions

```bash
python3 dirsearch.py -u https://example.com \
  -w wordlist.txt \
  -e php,html,txt
```

## Recursive Discovery

```bash
python3 dirsearch.py -u https://example.com \
  -e php,html \
  -r \
  --max-recursion-depth 3
```

## Authenticated Discovery

```bash
python3 dirsearch.py -u https://example.com \
  --cookie "session=LAB_SESSION" \
  -e php,html
```

## Filtered Discovery

```bash
python3 dirsearch.py -u https://example.com \
  -e php,html \
  -x 404,500-599
```

## Rate-Controlled Discovery

```bash
python3 dirsearch.py -u https://example.com \
  -t 10 \
  --max-rate 10 \
  --timeout 10
```

## Save Assessment Results

```bash
python3 dirsearch.py -u https://example.com \
  -e php,html,js \
  --json-report assessment.json
```

## Backup Discovery

```bash
python3 dirsearch.py -u https://example.com \
  -e php \
  --find-backup
```

---

# 17. Typical Web Content Discovery Workflow

A structured workflow helps ensure that discovery activities are repeatable and findings are properly validated.

```text
Define Authorized Scope
          |
          v
Identify Target Application
          |
          v
Select Wordlist
          |
          v
Configure Extensions
          |
          v
Run Initial Discovery
          |
          v
Analyze HTTP Responses
          |
          v
Apply Appropriate Filters
          |
          v
Perform Recursive Discovery
          |
          v
Validate Interesting Findings
          |
          v
Save Results
          |
          v
Document Assessment
```

---

# 18. Best Practices

- Always verify authorization and assessment scope.
- Begin with a basic discovery scan.
- Choose wordlists according to the target application.
- Select relevant file extensions.
- Avoid unnecessarily high concurrency.
- Use rate limits when appropriate.
- Validate findings manually.
- Pay attention to wildcard and soft-404 responses.
- Save results in structured formats.
- Keep credentials and session tokens out of public repositories.
- Verify command-line options against the installed Dirsearch version.
- Document important findings with sufficient evidence.

---

# 19. Important Notes

- Dirsearch is a web path discovery tool, not a general-purpose network port scanner.
- A discovered path does not automatically indicate a vulnerability.
- HTTP status codes must be interpreted in application context.
- Wordlist quality directly influences discovery coverage.
- Recursive discovery can substantially increase request volume.
- Different releases may use different option names or reporting interfaces.
- The complete option list is available through `python3 dirsearch.py -hh`.
- All practical use must remain within authorized assessment boundaries.

---

# 20. References

- [Dirsearch Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Official Documentation](https://github.com/maurosoria/dirsearch/tree/master/docs)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>