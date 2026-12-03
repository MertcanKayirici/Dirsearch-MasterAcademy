# 52. Configuration and Defaults Internals

## 1. Overview

Dirsearch provides several ways to control its behavior:

- Default application settings.
- Configuration files.
- Command-line arguments.
- Environment variables for selected configuration mechanisms.

Understanding how these settings are represented and loaded is important when studying the source code.

For example, consider:

```bash
python3 dirsearch.py -u https://example.com --timeout 15
```

The `--timeout` argument tells Dirsearch to use a specific connection timeout.

But several questions arise:

- Where is the default timeout defined?
- Where is the CLI argument declared?
- How is the supplied value parsed?
- Where is the value stored?
- Which component eventually uses it?

This lesson explores those questions.

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand the role of `config.ini`.
- Identify configuration sections.
- Distinguish configuration values from CLI arguments.
- Understand the role of `default_options`.
- Locate option parsing logic.
- Investigate configuration loading.
- Trace a setting through the application.
- Understand how to test configuration-related changes.

---

## 2. Configuration Sources

Dirsearch uses different sources to determine how a scan should behave.

The main sources are:

| Source | Purpose |
|---|---|
| `config.ini` | Stores configurable default settings |
| CLI arguments | Allow users to customize individual executions |
| `DIRSEARCH_CONFIG` | Selects an alternative configuration file |
| Application defaults | Provide initial internal option values |

These sources serve different purposes.

### 2.1 Configuration File

The default configuration file is:

```text
config.ini
```

Dirsearch uses the configuration file from its project directory by default.

You can select another file with:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --config custom.ini
```

You can also select a configuration file through the environment variable:

```bash
export DIRSEARCH_CONFIG=/path/to/custom.ini
```

On Windows PowerShell:

```powershell
$env:DIRSEARCH_CONFIG = "C:\dirsearch\custom.ini"
```

The exact configuration file being used matters when debugging unexpected behavior.

### 2.2 Command-Line Arguments

CLI arguments allow users to change settings for a particular execution.

For example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --timeout 15 \
    --max-rate 10
```

This command supplies connection-related settings directly to the application.

### 2.3 Application Defaults

Dirsearch also initializes internal option values through application code.

The current CLI entry point imports:

```python
from lib.core.option_defaults import default_options
```

This is an important clue when exploring the source code.

It tells us that default option initialization is represented in a dedicated core module.

---

## 3. Understanding `config.ini`

The configuration file is divided into sections.

Each section groups settings according to their responsibilities.

The current configuration documentation describes sections such as:

```ini
[general]

[dictionary]

[request]

[connection]

[advanced]

[advanced-filtering]

[view]

[output]
```

Let's examine their purposes.

### 3.1 `[general]`

This section contains general scanning behavior.

Examples include:

```ini
[general]
threads = 25
async = True
recursive = False
deep-recursive = False
force-recursive = False
recursion-status = 200-399,401,403
max-recursion-depth = 0
max-time = 0
target-max-time = 0
```

These settings control aspects such as:

- Execution mode.
- Recursion.
- Recursion depth.
- Recursion status codes.
- Scan time limits.

The exact supported settings should always be checked against the configuration file in your current checkout.

### 3.2 `[dictionary]`

This section controls wordlist generation.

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

These settings influence:

- Default extensions.
- Extension handling.
- Word transformations.
- Wordlist processing backend.
- Maximum generated wordlist size.

### 3.3 `[request]`

This section contains HTTP request-related settings.

Example:

```ini
[request]
http-method = get
request-backend = python
follow-redirects = False
```

Other configurable request settings include headers, header files, cookies, and user-agent values.

### 3.4 `[connection]`

This section contains connection-related settings.

Example:

```ini
[connection]
timeout = 7.5
delay = 0
max-rate = 0
max-retries = 1
```

These settings control aspects such as:

- Connection timeout.
- Delay between requests.
- Maximum request rate.
- Retry behavior.
- Proxy configuration.
- Network interface selection.

For example:

```ini
timeout = 10
max-rate = 5
```

This configures a ten-second timeout and a maximum rate of five requests per second.

### 3.5 `[advanced]`

This section contains additional scanning capabilities.

An example is:

```ini
[advanced]
crawl = False
```

The section can contain settings that are not part of the most basic discovery workflow.

### 3.6 `[advanced-filtering]`

This section provides additional matching and filtering configuration.

Example:

```ini
[advanced-filtering]
matcher-mode = or
filter-mode = or
```

It also supports configurable matchers and filters, such as:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Regular expressions.
- Headers.
- Response times.

These settings allow more advanced result selection.

### 3.7 `[view]`

This section controls terminal presentation.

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

These settings influence how scan information is displayed.

### 3.8 `[output]`

This section controls report generation.

Example:

```ini
[output]
output-formats = plain
output-sql-table = {scheme}_{host}:{port}
```

Additional settings can configure output files, SQL destinations, and logging.

---

## 4. The `option_defaults.py` Module

One of the most important files for understanding internal configuration is:

```text
lib/core/option_defaults.py
```

The CLI entry point imports:

```python
from lib.core.option_defaults import default_options
```

The entry point then initializes options:

```python
options = default_options()
```

This establishes an initial application option state.

### 4.1 Why Separate Defaults?

Centralizing default values provides several advantages:

- Easier maintenance.
- Consistent initial settings.
- Better organization.
- Easier investigation of application behavior.
- Less duplicated initialization logic.

Imagine that several parts of the application need access to the same scan configuration.

A centralized option structure helps provide a consistent representation.

### 4.2 Inspecting Default Options

Navigate to the repository root and run:

```bash
grep -n "def default_options" \
    lib/core/option_defaults.py
```

To inspect the complete file:

```bash
cat lib/core/option_defaults.py
```

On PowerShell:

```powershell
Get-Content .\lib\core\option_defaults.py
```

Look for:

- The `default_options` function.
- The initial values it creates.
- The option names.
- The data types used by each option.

Do not assume that every value in `config.ini` is represented identically in the internal option structure.

The source code is the place to verify that relationship.

---

## 5. CLI Option Parsing

The current CLI entry point also imports:

```python
from lib.core.options import parse_options
```

This identifies another important source file:

```text
lib/core/options.py
```

The `parse_options()` function is responsible for processing command-line options.

For example:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --timeout 15
```

The application needs to interpret the supplied arguments and make their values available to the rest of the application.

### 5.1 Inspecting the Parser

Search for the parser function:

```bash
grep -n "def parse_options" \
    lib/core/options.py
```

You can also search for a specific option:

```bash
grep -n "timeout" lib/core/options.py
```

On PowerShell:

```powershell
Select-String `
    -Path .\lib\core\options.py `
    -Pattern "timeout"
```

### 5.2 Follow an Option Declaration

When investigating an option, identify:

1. Its CLI name.
2. Its argument type.
3. Whether it accepts a value.
4. Any validation applied to it.
5. Its internal option name.
6. Where its parsed value is consumed.

For example, an option might be exposed as:

```text
--timeout
```

while the internal option structure uses a key such as:

```python
options["timeout"]
```

The exact implementation should be confirmed in the source.

---

## 6. How the Entry Point Initializes Options

The current `dirsearch.py` entry point provides an important view of the initialization process.

The relevant code is:

```python
options = default_options()
options.update(parse_options())
```

Let's break it down.

### Step 1 — Initialize Defaults

```python
options = default_options()
```

This creates the initial options structure.

### Step 2 — Parse CLI Options

```python
parse_options()
```

This processes the arguments supplied when the program is executed.

### Step 3 — Update the Options Structure

```python
options.update(parse_options())
```

The parsed option mapping is applied to the existing options dictionary.

This shows how the entry point combines the initial option state with parsed CLI options.

**Important:** This code alone does not explain the complete configuration precedence mechanism. Configuration-file loading, parser defaults, and environment-variable handling must also be inspected before drawing conclusions about which value wins in every situation.

### Conceptual Overview

```text
             Application Start
                    |
                    v
             default_options()
                    |
                    v
            Initial Option State
                    |
                    v
              parse_options()
                    |
                    v
              Parsed Options
                    |
                    v
              options.update()
                    |
                    v
             Controller Setup
```

This is a simplified representation of the visible entry-point sequence.

---

## 7. Understanding Configuration Precedence

Configuration precedence describes what happens when the same setting is supplied through multiple sources.

For example:

```ini
[connection]
timeout = 7.5
```

The user then runs:

```bash
python3 dirsearch.py \
    -u https://example.com \
    --timeout 15
```

There are now two values to investigate:

- Configuration-file value: `7.5`.
- CLI-supplied value: `15`.

A common application design allows an explicit CLI argument to override a configuration-file value.

However, do not assume that this behavior applies to every Dirsearch setting without examining the current implementation.

### 7.1 How to Verify Precedence

Use this investigation process:

1. Open `config.ini`.
2. Find the setting.
3. Open `lib/core/option_defaults.py`.
4. Identify its internal default.
5. Open `lib/core/options.py`.
6. Find how the setting is declared.
7. Follow the configuration-file loading logic.
8. Follow the CLI parsing logic.
9. Check the resulting option value.

This process provides evidence for the actual behavior.

### 7.2 Why Precedence Matters

Incorrect assumptions about configuration precedence can cause:

- Unexpected scan behavior.
- Incorrect timeout values.
- Unintended request rates.
- Confusing debugging results.
- Different behavior between environments.

When debugging, always identify the effective value rather than relying only on the value you remember configuring.

---

## 8. Configuration Types and Validation

Configuration values are not all the same type.

Examples include:

| Setting | Typical value type |
|---|---|
| `threads` | Integer |
| `timeout` | Floating-point number |
| `recursive` | Boolean |
| `default-extensions` | Comma-separated string |
| `headers` | Structured list |
| `max-rate` | Numeric value |

The configuration parser must interpret these values appropriately.

### 8.1 Boolean Values

Example:

```ini
recursive = False
```

A boolean setting represents an enabled or disabled behavior.

Do not treat the text `"False"` as automatically equivalent to the Python boolean `False` in arbitrary application code.

The configuration parser is responsible for interpreting the value.

### 8.2 Numeric Values

Example:

```ini
timeout = 7.5
```

A timeout may require a floating-point representation.

A value such as:

```ini
timeout = invalid
```

should be investigated as a configuration validation problem.

### 8.3 Lists and Multiple Values

Example:

```ini
default-extensions = php,asp,aspx,jsp,html
```

Some settings contain multiple values in a single configuration entry.

The application must parse these values into the appropriate internal representation.

### 8.4 Validation

Validation prevents invalid configuration from silently producing unexpected behavior.

When inspecting a setting, look for:

- Type conversion.
- Allowed ranges.
- Empty-value handling.
- Invalid-value handling.
- Default fallback behavior.
- Error messages.

A setting's accepted values should be established from the current parser and validation logic, not guessed from its name.

---

## 9. Practical Example — Investigating the Timeout Setting

Let's follow one setting through the source code.

We will use:

```text
--timeout
```

### Step 1 — Inspect the Configuration

Open:

```text
config.ini
```

Find the connection section:

```ini
[connection]
timeout = 7.5
```

Record the configured value.

### Step 2 — Inspect Internal Defaults

Open:

```text
lib/core/option_defaults.py
```

Search for:

```text
timeout
```

Identify the corresponding internal default.

### Step 3 — Inspect CLI Parsing

Open:

```text
lib/core/options.py
```

Search for:

```text
timeout
```

Identify how the CLI argument is declared and parsed.

### Step 4 — Find Its Consumers

Search the repository:

```bash
grep -RIn '"timeout"' lib/
```

Also search for:

```bash
grep -RIn 'timeout' lib/connection/
```

Identify which components receive or use the value.

### Step 5 — Inspect Tests

Search:

```bash
grep -RIn 'timeout' tests/
```

Look for tests that verify timeout behavior or option validation.

### Step 6 — Document Your Findings

Write down:

```text
CLI option:
--timeout

Configuration section:
[connection]

Configuration key:
timeout

Internal option key:
Verify in source.

Default:
Verify in source.

Parser:
Verify in source.

Consumer:
Verify in source.

Related tests:
Verify in source.
```

The objective is to establish a complete path from user input to application behavior.

---

## 10. Practical Lab

<badge color="success">Hands-on exercise</badge>

### Lab 01 — Explore `config.ini`

**Objective:** Understand the configuration file structure.

Tasks:

1. Open `config.ini`.
2. Identify all section names.
3. Select three settings from different sections.
4. Record their configured values.
5. Identify whether each setting is boolean, numeric, or a collection of values.
6. Find the corresponding CLI option, if one exists.

Deliverable: A small configuration reference table.

### Lab 02 — Explore Internal Defaults

**Objective:** Understand how default options are initialized.

Tasks:

1. Open `lib/core/option_defaults.py`.
2. Find `default_options()`.
3. Inspect its returned structure.
4. Identify five option names.
5. Record their default values and data types.
6. Compare them with the relevant `config.ini` settings.

Deliverable: A comparison between configuration values and internal defaults.

### Lab 03 — Explore CLI Parsing

**Objective:** Understand how command-line arguments become application settings.

Tasks:

1. Open `lib/core/options.py`.
2. Find `parse_options()`.
3. Locate the declarations for `--timeout`, `--max-rate`, and `--recursive`.
4. Identify the internal names associated with these options.
5. Find relevant validation logic.
6. Record your observations.

Deliverable: A short CLI parsing explanation.

### Lab 04 — Investigate Configuration Precedence

**Objective:** Determine how Dirsearch resolves conflicting settings.

Tasks:

1. Create a test configuration file.
2. Set a recognizable timeout value.
3. Select the file using `--config`.
4. Run Dirsearch against an authorized local test service.
5. Supply a different timeout using `--timeout`.
6. Inspect the parser and configuration-loading code.
7. Establish which value becomes effective.

Example command:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8000 \
    --config custom.ini \
    --timeout 15
```

Do not use this example against a system without authorization.

Deliverable: A source-backed explanation of the observed precedence.

### Lab 05 — Trace Another Setting

Choose one:

```text
--max-rate
--recursive
--include-status
--output-formats
```

Trace it through:

```text
config.ini
    |
    v
option_defaults.py
    |
    v
options.py
    |
    v
Application Consumer
    |
    v
Related Tests
```

Document any differences between the actual implementation and this simplified conceptual flow.

---

## 11. Knowledge Check

**Question 1:** Which file is the default configuration file?

A. `settings.py`  
B. `config.ini`  
C. `requirements.txt`  
D. `README.md`

**Question 2:** Which module provides the `default_options` function imported by the CLI entry point?

A. `lib/core/option_defaults.py`  
B. `lib/report/json.py`  
C. `lib/connection/requester.py`  
D. `lib/view/output.py`

**Question 3:** Which module provides `parse_options()`?

A. `lib/controller/controller.py`  
B. `lib/core/options.py`  
C. `lib/utils/cli.py`  
D. `lib/report/`

**Question 4:** Which environment variable can select an alternative configuration file?

A. `DIRSEARCH_TIMEOUT`  
B. `PYTHON_CONFIG`  
C. `DIRSEARCH_CONFIG`  
D. `CONFIG_PATH`

**Question 5:** What does this code do?

```python
options = default_options()
options.update(parse_options())
```

A. Deletes the default options.  
B. Initializes an option structure and updates it with parsed options.  
C. Starts an HTTP request.  
D. Generates a report.

**Question 6:** Why should configuration precedence be verified in source code?

A. Every application uses identical precedence rules.  
B. The configuration file is never loaded.  
C. The effective value depends on the actual loading and parsing implementation.  
D. CLI arguments cannot contain values.

**Question 7:** Which section contains connection-related settings such as timeout and maximum request rate?

A. `[view]`  
B. `[dictionary]`  
C. `[connection]`  
D. `[output]`

---

## 12. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | `config.ini` is the default configuration file. |
| 2 | A | `default_options` is imported from `lib/core/option_defaults.py`. |
| 3 | B | `parse_options()` is imported from `lib/core/options.py`. |
| 4 | C | `DIRSEARCH_CONFIG` selects an alternative configuration file. |
| 5 | B | The code initializes options and updates them with parsed options. |
| 6 | C | The actual implementation determines the effective value. |
| 7 | C | Connection settings belong to `[connection]`. |

---

## 13. Key Takeaways

- `config.ini` is the default configuration file.
- `--config` and `DIRSEARCH_CONFIG` allow an alternative configuration file to be selected.
- Configuration settings are organized into sections.
- `lib/core/option_defaults.py` provides the `default_options()` function.
- `lib/core/options.py` provides `parse_options()`.
- The CLI entry point initializes defaults and updates them with parsed options.
- Configuration values must be converted into appropriate internal types.
- The effective value of a setting should be verified by inspecting the loading and parsing implementation.
- Following one option through its declaration, initialization, parsing, consumption, and tests is an effective source-code investigation technique.

---

## 14. References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Main Entry Point](https://github.com/maurosoria/dirsearch/blob/master/dirsearch.py)
- [Python — argparse](https://docs.python.org/3/library/argparse.html)
- [Python — configparser](https://docs.python.org/3/library/configparser.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>