# 21. Configuration and Sessions

## Introduction

Dirsearch provides several ways to configure scans and preserve their progress.

For simple scans, command-line arguments are usually sufficient. However, when performing repeated assessments, managing multiple targets, or working with consistent scanning requirements, manually entering every option becomes inefficient.

Dirsearch addresses this through two important capabilities:

- **Configuration files:** Store reusable settings and default behavior.
- **Scan sessions:** Preserve scan progress and resume interrupted work.

Configuration files help standardize how scans are executed, while sessions help ensure that long-running scans do not have to start from the beginning after an interruption.

This lesson explains how to configure Dirsearch, select custom configuration files, manage scan sessions, and resume interrupted scans.

## Learning Objectives

By the end of this lesson, you should be able to:

- Understand the purpose of `config.ini`.
- Identify the main configuration sections.
- Modify default scanning settings.
- Select a custom configuration file.
- Use the `DIRSEARCH_CONFIG` environment variable.
- Understand configuration and command-line options.
- Explain the purpose of scan sessions.
- Save an interrupted scan.
- List available sessions.
- Resume a previous scan.
- Understand the current JSON session format.
- Recognize legacy session compatibility limitations.
- Organize configuration files and session data.

---

## 1. Understanding Configuration Files

A configuration file stores settings that Dirsearch can load when it starts.

Instead of specifying every option manually, you can define reusable settings in a configuration file.

Dirsearch uses:

```text
config.ini
```

By default, it loads `config.ini` from the project directory.

The configuration file is the authoritative reference for available settings and their default values.

### 1.1 Why Use Configuration Files?

Consider a scan that requires:

- 10 threads.
- A custom timeout.
- A specific wordlist.
- Selected extensions.
- A request delay.
- A custom output format.

Without a configuration file, you may need to enter these settings every time.

A configuration file allows you to reuse the same settings across multiple scans.

### 1.2 Default Configuration Location

For a source installation:

```text
dirsearch/
├── config.ini
├── dirsearch.py
├── lib/
├── db/
├── wordlists/
└── sessions/
```

The configuration file is located in the project directory.

### 1.3 Configuration File Format

Dirsearch uses the INI configuration format.

Example:

```ini
[general]
threads = 10
recursive = False

[request]
http-method = get

[connection]
timeout = 10
delay = 0

[output]
output-formats = json
```

An INI file contains:

- Sections.
- Configuration keys.
- Assigned values.
- Optional comments.

A section name appears inside square brackets.

For example:

```ini
[general]
```

A setting is defined using:

```ini
threads = 10
```

---

## 2. Understanding Configuration Sections

The current `config.ini` contains multiple sections for different areas of Dirsearch.

| Section | Responsibility |
|---|---|
| `[general]` | General scan behavior |
| `[advanced-filtering]` | Advanced matching and filtering |
| `[dictionary]` | Wordlists and dictionary transformations |
| `[request]` | HTTP request configuration |
| `[connection]` | Network and connection settings |
| `[advanced]` | Advanced scanning features |
| `[view]` | Terminal display settings |
| `[output]` | Reports, response capture, and logging |

Each section groups related configuration options.

### 2.1 General Settings

The `[general]` section contains general scanning behavior.

Example:

```ini
[general]
threads = 25
async = True
recursive = False
max-recursion-depth = 0
skip-on-status = 429
```

Important settings include:

| Setting | Purpose |
|---|---|
| `threads` | Thread count |
| `async` | Enable asynchronous execution |
| `recursive` | Enable recursive discovery |
| `deep-recursive` | Enable deeper recursive discovery |
| `force-recursive` | Recursively scan discovered paths |
| `max-recursion-depth` | Maximum recursion depth |
| `skip-on-status` | Skip a target when a specified status is encountered |
| `max-time` | Maximum scan duration |
| `target-max-time` | Maximum duration for an individual target |

The exact defaults should be checked in the installed version's configuration file.

### 2.2 Advanced Filtering Settings

The `[advanced-filtering]` section controls advanced matching and filtering.

Example:

```ini
[advanced-filtering]
matcher-mode = or
filter-mode = or

#match-status = 200-299
#filter-status = 500-599
#match-size = 100-2000
#filter-size = 0
```

These settings are useful when you need more precise response selection.

Advanced filters are optional. Normal discovery workflows generally do not require them.

### 2.3 Dictionary Settings

The `[dictionary]` section controls wordlist behavior.

Example:

```ini
[dictionary]
default-extensions = php,asp,aspx,jsp,html,htm
force-extensions = False
overwrite-extensions = False
lowercase = False
uppercase = False
capital = False
wordlist-backend = auto
wordlist-max-size = 500000
```

This section can control:

- Default extensions.
- Extension transformations.
- Wordlist sources.
- Letter-case transformations.
- Wordlist generation limits.
- Wordlist execution backend.

### 2.4 Request Settings

The `[request]` section contains HTTP request configuration.

Example:

```ini
[request]
http-method = get
request-backend = python
follow-redirects = False
```

Other available request settings include:

- Headers.
- Header files.
- User-Agent.
- Cookies.

Example:

```ini
[request]
http-method = get
user-agent = AcademyTrainingAgent/1.0
```

Use custom request settings only when they are appropriate for the authorized testing environment.

### 2.5 Connection Settings

The `[connection]` section contains network-related configuration.

Example:

```ini
[connection]
timeout = 7.5
delay = 0
max-rate = 0
max-retries = 1
```

Important settings include:

| Setting | Purpose |
|---|---|
| `timeout` | Request timeout |
| `delay` | Delay between requests |
| `max-rate` | Maximum request rate |
| `max-retries` | Retry count |
| `proxies` | Proxy configuration |
| `proxies-file` | File containing proxy entries |
| `network-interface` | Network interface selection |

### 2.6 Advanced Settings

The `[advanced]` section contains additional scanning features.

Example:

```ini
[advanced]
crawl = False
find-backup = False
```

These settings control features such as crawling and backup discovery.

### 2.7 View Settings

The `[view]` section controls terminal presentation.

Example:

```ini
[view]
full-url = False
quiet-mode = False
color = True
show-redirects-history = False
disable-cli = False
verbose = False
```

This section affects how scan information is displayed.

### 2.8 Output Settings

The `[output]` section controls report generation and response storage.

Example:

```ini
[output]
output-formats = plain
output-sql-table = {scheme}_{host}:{port}
sqlite-commit-batch-size = 1
```

Additional settings include:

- Output file templates.
- MySQL connection URL.
- PostgreSQL connection URL.
- Response capture directory.
- JSONL response capture.
- Log file location.
- Log file size limit.

---

## 3. Editing the Default Configuration

You can edit the project's `config.ini` to change default settings.

For example, suppose you want to use:

- 10 threads.
- A 10-second timeout.
- A maximum request rate of 5 requests per second.
- JSON reports.

You could configure:

```ini
[general]
threads = 10

[connection]
timeout = 10
max-rate = 5

[output]
output-formats = json
```

Save the file and run Dirsearch normally:

```bash
python3 dirsearch.py -u https://lab.example
```

Dirsearch will load its default project configuration.

### 3.1 Why Modify Defaults?

This approach is useful when:

- You frequently use the same settings.
- You work with a consistent training environment.
- You want to avoid repeatedly entering options.
- You need standardized scanning behavior.

### 3.2 Keep a Backup

Before modifying the original configuration file, preserve a copy.

Example:

```bash
cp config.ini config.backup.ini
```

This allows you to restore the original configuration if necessary.

---

## 4. Using a Custom Configuration File

You do not have to modify the default `config.ini`.

Dirsearch provides:

```text
--config
```

This option selects a different configuration file.

### 4.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --config custom-config.ini
```

### 4.2 Example Custom Configuration

Create a file named:

```text
academy-config.ini
```

Example content:

```ini
[general]
threads = 5
recursive = False

[connection]
timeout = 10
delay = 0.5
max-rate = 3
max-retries = 1

[output]
output-formats = json,html
```

Use it:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  --config academy-config.ini
```

### 4.3 Why Use Separate Configurations?

Different environments may require different settings.

For example:

```text
configs/
├── local-lab.ini
├── conservative-scan.ini
└── reporting.ini
```

| Configuration | Purpose |
|---|---|
| `local-lab.ini` | Local training environment |
| `conservative-scan.ini` | Lower request rate and conservative settings |
| `reporting.ini` | Reusable report configuration |

This separation makes scan configurations easier to maintain.

---

## 5. Using the DIRSEARCH_CONFIG Environment Variable

Dirsearch also supports the environment variable:

```text
DIRSEARCH_CONFIG
```

This variable selects the configuration file.

### 5.1 Linux and macOS

Example:

```bash
export DIRSEARCH_CONFIG=/home/user/configs/academy.ini
```

Then run:

```bash
python3 dirsearch.py -u https://lab.example
```

### 5.2 Windows PowerShell

Example:

```powershell
$env:DIRSEARCH_CONFIG = "C:\Dirsearch\configs\academy.ini"
```

Then run:

```powershell
python dirsearch.py -u https://lab.example
```

### 5.3 Why Use an Environment Variable?

It is useful when:

- You want to select a configuration without editing the project.
- You work with multiple configurations.
- You automate scans.
- You want to keep environment-specific settings separate.

### 5.4 Important Consideration

The environment variable selects the configuration file. It does not mean that every scan option should be stored in environment variables.

Keep reusable Dirsearch settings in the configuration file itself.

---

## 6. Configuration and Command-Line Arguments

Configuration files and command-line arguments provide different ways to specify scan settings.

Configuration files are useful for reusable defaults.

Command-line arguments are useful for specifying settings for an individual run.

Example configuration:

```ini
[general]
threads = 10
recursive = False
```

Example command:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -t 5
```

The command explicitly provides a thread value for this run.

### 6.1 Session Options Are Different

When loading a saved session, Dirsearch displays a warning that loading the session will override current options.

This is important because a resumed scan uses its saved controller state and options.

Do not assume that supplying a new command-line option will change an existing session's original configuration.

### 6.2 Practical Rule

| Situation | Recommended approach |
|---|---|
| Reusable default settings | Configuration file |
| One-time scan adjustment | Command-line argument |
| Continue interrupted work | Saved session |
| Inspect current available defaults | `config.ini` |

---

## 7. Understanding Scan Sessions

A scan session preserves the state of an interrupted scan.

This allows Dirsearch to continue work without restarting the entire discovery process.

Consider a scan containing 10,000 candidate paths.

Suppose the scan is interrupted after processing 6,000 candidates.

Without session recovery, you may have to repeat the scan.

With a saved session, Dirsearch can resume from its saved progress.

### 7.1 Why Are Sessions Useful?

Sessions are particularly useful for:

- Large wordlists.
- Recursive discovery.
- Multiple targets.
- Long-running scans.
- Temporary network interruptions.
- Interrupted terminal sessions.

### 7.2 Session Data

The current session checkpoint stores information such as:

- Output history.
- Controller state.
- Wordlist position.
- Command-line options.
- Target progress.

The checkpoint also preserves the interrupted target and pending targets in their original order.

Completed targets are not repeated.

---

## 8. Saving a Session

Dirsearch supports pausing a scan with:

```text
CTRL+C
```

When the interruption is handled, Dirsearch prompts you to choose what to do.

### 8.1 Example Scan

Start a scan:

```bash
python3 dirsearch.py \
  -u https://lab.example \
  -e php,html,js
```

While the scan is running, press:

```text
CTRL+C
```

Dirsearch displays an interruption prompt.

Select the option to save the session and provide a session name.

### 8.2 Example Workflow

```text
Start scan
    |
    v
Requests are processed
    |
    v
CTRL+C
    |
    v
Interruption prompt
    |
    v
Select save
    |
    v
Enter session name
    |
    v
Session checkpoint saved
```

### 8.3 Important Consideration

Do not terminate the process forcefully before Dirsearch has an opportunity to handle the interruption.

Use the supported pause and save workflow.

---

## 9. Understanding the Current Session Format

The current Dirsearch session format uses a JSON checkpoint.

A session directory has a structure similar to:

```text
sessions/
└── my_session/
    └── dirsearch-session.json
```

The checkpoint contains the state needed to resume the scan.

### 9.1 Why JSON?

The current implementation uses a single JSON checkpoint to preserve the session state.

This allows the controller state, output history, wordlist position, and options to be stored together.

### 9.2 Atomic Checkpoint

The session documentation describes the checkpoint as an atomic snapshot.

This is important because replacing one combined checkpoint helps prevent inconsistent combinations of:

- New scan state.
- Old wordlist position.
- Different option sets.

### 9.3 Legacy Session Compatibility

The current version can still read the previous four-file JSON session format.

When that older session is successfully saved again, Dirsearch migrates it to the combined checkpoint format.

However, legacy Pickle session files are no longer supported.

Examples of unsupported legacy extensions:

```text
session.pickle
session.pkl
```

Do not assume that sessions created by much older Dirsearch versions can be resumed directly.

---

## 10. Listing Available Sessions

Dirsearch provides:

```text
--list-sessions
```

This displays available resumable sessions.

### 10.1 Basic Syntax

```bash
python3 dirsearch.py --list-sessions
```

### 10.2 Information Displayed

The session listing includes:

| Information | Description |
|---|---|
| Session path | Location of the session |
| Target URL | Target associated with the session |
| Remaining targets and directories | Pending scan work |
| Jobs processed | Previously processed jobs |
| Error count | Recorded errors |
| Last modified time | Most recent session update |

This makes it easier to identify the session you want to continue.

### 10.3 Custom Sessions Directory

You can specify a custom directory:

```bash
python3 dirsearch.py \
  --list-sessions \
  --sessions-dir /path/to/sessions
```

This is useful when you organize sessions outside the default directory.

---

## 11. Resuming a Session

Dirsearch provides:

- `-s`
- `--session`

These options load a saved session.

### 11.1 Basic Syntax

```bash
python3 dirsearch.py \
  --session sessions/my_session
```

The short form is:

```bash
python3 dirsearch.py \
  -s sessions/my_session
```

### 11.2 Resume Workflow

```text
Previous scan
    |
    v
Scan interrupted
    |
    v
Session saved
    |
    v
List available sessions
    |
    v
Select session
    |
    v
Resume session
    |
    v
Remaining work continues
```

### 11.3 Important Session Behavior

When loading a session, Dirsearch displays:

```text
Loading a session file will override current options.
```

The program asks for confirmation before continuing.

This protects against accidentally replacing the saved session's configuration with assumptions from a new command.

### 11.4 Output History

Sessions preserve output history from previous scan execution.

When a session is resumed, additional output is appended to the history with timestamps.

This helps retain information about interrupted and resumed work.

---

## 12. Default Session Locations

The default session directory depends on the installation method.

| Installation type | Default session location |
|---|---|
| Source installation | `<dirsearch>/sessions/` |
| Bundled binary | `$HOME/.dirsearch/sessions/` |

### 12.1 Source Installation

Example:

```text
dirsearch/
└── sessions/
    └── my_session/
        └── dirsearch-session.json
```

### 12.2 Bundled Binary

For bundled builds, sessions are stored under the user's home directory.

Example on Linux:

```text
/home/user/.dirsearch/sessions/
```

The exact home directory depends on the operating system and user account.

### 12.3 Why Does the Location Matter?

Knowing the session location helps when:

- Backing up sessions.
- Moving between environments.
- Troubleshooting missing sessions.
- Organizing long-running assessments.
- Managing multiple installations.

---

## 13. Configuration and Session Management Best Practices

Configuration files and sessions should be managed carefully.

### 13.1 Keep Configuration Files Organized

Example:

```text
dirsearch/
├── config.ini
├── configs/
│   ├── local-lab.ini
│   ├── conservative.ini
│   └── reporting.ini
├── sessions/
└── reports/
```

### 13.2 Use Descriptive Session Names

Prefer:

```text
local-lab-recursive
target-a-initial-scan
training-api-enumeration
```

Avoid names that do not identify the purpose of the session.

### 13.3 Back Up Important Sessions

A session may represent hours of work.

Preserve important session directories when necessary.

### 13.4 Avoid Editing Session Checkpoints Manually

The session JSON contains internal controller state.

Changing it manually may make the session inconsistent or unusable.

Use Dirsearch's supported session commands instead.

### 13.5 Protect Configuration Files

Configuration files may contain:

- Authentication credentials.
- Cookies.
- Proxy credentials.
- Custom headers.
- Internal target information.

Do not commit sensitive configuration values to a public repository.

Use placeholders or separate local configuration files.

### 13.6 Keep Sessions Out of Public Repositories

Session files may contain target information, scan history, and operational details.

Avoid publishing session directories unless they have been reviewed and intentionally prepared for public distribution.

---

## 14. Practical Exercise

**Lab objective:** Create a reusable configuration file, interrupt a scan, list the saved session, and resume it.

Use a local training application or another target for which you have explicit authorization.

### Exercise 1: Inspect the Default Configuration

Open:

```text
config.ini
```

Identify these sections:

- `[general]`
- `[dictionary]`
- `[request]`
- `[connection]`
- `[view]`
- `[output]`

Record the default values of:

- `threads`
- `timeout`
- `delay`
- `max-rate`
- `max-retries`
- `output-formats`

### Exercise 2: Create a Custom Configuration

Create:

```text
academy-config.ini
```

Add:

```ini
[general]
threads = 5
recursive = False

[connection]
timeout = 10
delay = 0.5
max-rate = 3
max-retries = 1

[output]
output-formats = json
```

### Exercise 3: Run Dirsearch with the Custom Configuration

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  --config academy-config.ini
```

Observe the scan behavior.

### Exercise 4: Test the Environment Variable

On Linux:

```bash
export DIRSEARCH_CONFIG=academy-config.ini
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000
```

Observe whether the selected configuration is loaded.

### Exercise 5: Start a Longer Scan

Use a suitable wordlist in your local lab:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

### Exercise 6: Save the Session

While the scan is running:

1. Press `CTRL+C`.
2. Select the save option.
3. Enter a descriptive session name.
4. Allow Dirsearch to save the session.

### Exercise 7: List Available Sessions

```bash
python3 dirsearch.py --list-sessions
```

Identify the session you just created.

### Exercise 8: Inspect the Session Directory

Locate:

```text
dirsearch-session.json
```

Inspect its structure without modifying it.

Identify the saved session information.

### Exercise 9: Resume the Session

```bash
python3 dirsearch.py \
  --session sessions/my_session
```

Replace the example path with the actual path displayed by your installation.

Confirm the resume prompt and observe the remaining scan progress.

### Exercise 10: Complete the Session Management Table

| Task | Expected result | Completed |
|---|---|---|
| Inspect default configuration | Identified configuration sections | |
| Create custom configuration | `academy-config.ini` | |
| Run custom configuration | Settings applied | |
| Use environment variable | Custom file selected | |
| Interrupt scan | Session prompt displayed | |
| Save session | Session checkpoint created | |
| List sessions | Saved session displayed | |
| Inspect checkpoint | JSON structure identified | |
| Resume session | Remaining work continued | |

---

## 15. Knowledge Check

**1. What is the default Dirsearch configuration filename?**

A. `settings.json`  
B. `config.ini`  
C. `dirsearch.xml`  
D. `session.ini`

**2. Which option selects a custom configuration file?**

A. `--session`  
B. `--config`  
C. `--output-file`  
D. `--wordlist`

**3. Which environment variable selects the configuration file?**

A. `DIRSEARCH_HOME`  
B. `DIRSEARCH_SESSION`  
C. `DIRSEARCH_CONFIG`  
D. `DIRSEARCH_OUTPUT`

**4. What is the purpose of a scan session?**

A. Generate a new wordlist  
B. Preserve scan progress and resume interrupted work  
C. Change the HTTP protocol  
D. Disable recursive scanning  

**5. Which keyboard shortcut is used to pause an active scan?**

A. `CTRL+C`  
B. `CTRL+Z`  
C. `ALT+F4`  
D. `CTRL+S`

**6. Which option lists available sessions?**

A. `--show-sessions`  
B. `--list-sessions`  
C. `--session-list`  
D. `--resume-all`

**7. Which option resumes a saved session?**

A. `--config`  
B. `--resume`  
C. `-s` / `--session`  
D. `--restore`

**8. What is the current session checkpoint format?**

A. XML  
B. Pickle  
C. JSON  
D. CSV  

**9. Are legacy `.pickle` and `.pkl` session files supported by the current implementation?**

A. Yes, all legacy formats are supported  
B. No, they are no longer supported  
C. Only on Windows  
D. Only with synchronous mode  

**10. What happens when Dirsearch loads a saved session?**

A. It always discards the saved scan progress  
B. It warns that loading the session will override current options  
C. It automatically changes the target URL  
D. It deletes the configuration file  

### Answer Key

<details>
<summary>Show answers</summary>

1. B  
2. B  
3. C  
4. B  
5. A  
6. B  
7. C  
8. C  
9. B  
10. B  

</details>

---

## 16. Key Takeaways

- Dirsearch uses `config.ini` as its default project configuration file.
- Configuration files use the INI format.
- Configuration settings are organized into sections.
- `--config` selects a custom configuration file.
- `DIRSEARCH_CONFIG` can select a configuration through an environment variable.
- The default configuration file documents available settings and their defaults.
- Sessions preserve scan progress and output history.
- `CTRL+C` allows a running scan to be paused.
- `--list-sessions` displays available resumable sessions.
- `--sessions-dir` selects a custom session directory for listing sessions.
- `-s` / `--session` loads a saved session.
- Current sessions use a combined JSON checkpoint.
- Older four-file JSON sessions have temporary migration compatibility.
- Legacy `.pickle` and `.pkl` sessions are no longer supported.
- Resuming a session restores its saved scan state and options.
- Session files and configuration files should be protected when they contain sensitive information.

## 17. References

- [Dirsearch Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch Official Sessions Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Default Configuration File](https://github.com/maurosoria/dirsearch/blob/master/config.ini)
- [Dirsearch Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

## Next Lesson

**Lesson 22 — Troubleshooting**

In the next lesson, we will investigate common Dirsearch errors, installation problems, network failures, SSL issues, permission problems, and practical debugging techniques.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>