# Configuration File

## 1. Overview

Dirsearch supports a configuration file that allows users to define default scanning behavior without repeatedly entering the same command-line options.

Instead of specifying every setting for every scan, you can store frequently used values in `config.ini`.

For example, you might want to use:

- A preferred request timeout.
- A default wordlist.
- Specific file extensions.
- A consistent output format.
- A preferred request backend.
- Default response filters.

A configuration file makes repeated workflows easier to manage and helps keep scan commands shorter.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Locate Dirsearch's default configuration file.
- Understand the INI file structure.
- Identify the main configuration sections.
- Modify common configuration values.
- Select a custom configuration file.
- Use the `DIRSEARCH_CONFIG` environment variable.
- Understand how configuration settings relate to command-line options.
- Troubleshoot configuration problems.

## 3. What Is a Configuration File?

A configuration file is a text file containing settings that control how an application behaves.

Dirsearch uses an INI-style configuration file.

The default filename is:

```text
config.ini
```

By default, Dirsearch uses the `config.ini` file inside its project directory.

The configuration file is divided into sections. Each section groups related settings.

Example:

```ini
[general]
threads = 25
recursive = False

[connection]
timeout = 7.5
max-rate = 0

[output]
output-formats = plain
```

The structure consists of:

- Section names inside square brackets.
- Setting names.
- Values assigned using `=`.
- Optional comments beginning with `#`.

## 4. Locating the Default Configuration File

If you installed Dirsearch by cloning its repository, navigate to the project directory:

```bash
cd dirsearch
```

List the directory contents:

```bash
ls -la
```

Look for:

```text
config.ini
```

A simplified project layout:

```text
dirsearch/
├── config.ini
├── dirsearch.py
├── db/
├── docs/
├── lib/
└── requirements.txt
```

The exact repository structure can change between versions.

The important point is that the default configuration file is located in the Dirsearch project directory.

### 4.1 Inspecting the Configuration

You can inspect the file with:

```bash
cat config.ini
```

Or open it using a text editor:

```bash
nano config.ini
```

You can also edit it using Visual Studio Code:

```bash
code config.ini
```

Before modifying the configuration, it is good practice to keep a backup.

For example:

```bash
cp config.ini config.ini.backup
```

This allows you to restore the original settings if an experiment causes unexpected behavior.

## 5. Understanding the INI Structure

Dirsearch organizes configuration settings into sections.

The current configuration reference includes sections such as:

| Section | Purpose |
|---|---|
| `[general]` | General scanning behavior and recursion |
| `[advanced-filtering]` | Advanced response matchers and filters |
| `[dictionary]` | Wordlists and wordlist transformations |
| `[request]` | HTTP methods, headers, and request backend |
| `[connection]` | Timeout, retries, rate control, and proxy settings |
| `[advanced]` | Additional scanning features |
| `[view]` | Terminal output and display preferences |
| `[output]` | Reports, database output, and logging |

Each section contains settings related to a particular part of Dirsearch.

The exact available options depend on the installed version. The `config.ini` shipped with your version is the authoritative reference for its available settings and defaults.

## 6. The `[general]` Section

The `[general]` section contains general scanning settings.

Example:

```ini
[general]
threads = 25
async = True
recursive = False
deep-recursive = False
force-recursive = False
recursion-status = 200-399,401,403
max-recursion-depth = 0
random-user-agents = False
max-time = 0
exit-on-error = False
auto-calibration = False
```

Some important settings:

| Setting | Purpose |
|---|---|
| `threads` | Thread-related execution configuration |
| `async` | Asynchronous execution setting |
| `recursive` | Enables recursive scanning |
| `deep-recursive` | Enables deep recursive scanning |
| `force-recursive` | Forces recursive scanning behavior |
| `recursion-status` | Status codes used for recursion decisions |
| `max-recursion-depth` | Maximum recursion depth |
| `random-user-agents` | Enables random User-Agent selection |
| `max-time` | Maximum scan duration setting |
| `exit-on-error` | Controls whether errors cause an early exit |
| `auto-calibration` | Forces additional wildcard calibration from the beginning |

These settings let you define general scanning behavior without repeatedly supplying every option on the command line.

## 7. The `[dictionary]` Section

The `[dictionary]` section controls wordlist-related behavior.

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

Important settings:

| Setting | Purpose |
|---|---|
| `default-extensions` | Default extensions used for wordlist processing |
| `force-extensions` | Adds extensions to wordlist entries |
| `overwrite-extensions` | Replaces existing extensions |
| `lowercase` | Converts entries to lowercase |
| `uppercase` | Converts entries to uppercase |
| `capital` | Applies capitalization transformation |
| `wordlist-backend` | Selects the wordlist processing backend |
| `wordlist-max-size` | Sets the maximum generated wordlist size |

You can also define custom wordlists:

```ini
[dictionary]
wordlists = /path/to/wordlist.txt
```

For multiple wordlists, use the comma-separated format supported by the configuration reference.

## 8. The `[request]` Section

The `[request]` section contains settings related to HTTP requests.

Example:

```ini
[request]
http-method = get
request-backend = python
follow-redirects = False
```

Important settings:

| Setting | Purpose |
|---|---|
| `http-method` | Default HTTP request method |
| `request-backend` | Selects the request backend |
| `follow-redirects` | Controls redirect following |
| `headers` | Defines custom request headers |
| `headers-file` | Loads request headers from a file |
| `user-agent` | Sets a custom User-Agent |
| `cookie` | Defines a cookie value |

For example, you can configure a custom User-Agent:

```ini
[request]
user-agent = Dirsearch-Lab
```

You can also define custom headers:

```ini
[request]
headers = [
    "Accept: text/html",
    "X-Lab-Client: Dirsearch"
]
```

Only use request headers and credentials appropriate for your authorized testing environment.

## 9. The `[connection]` Section

The `[connection]` section controls connection-related behavior.

Example:

```ini
[connection]
timeout = 7.5
delay = 0
max-rate = 0
max-retries = 1
```

Important settings:

| Setting | Purpose |
|---|---|
| `timeout` | Connection timeout |
| `delay` | Delay between requests |
| `max-rate` | Maximum requests per second |
| `max-retries` | Number of retries for failed requests |
| `proxies` | Proxy configuration |
| `proxies-file` | File containing proxy servers |
| `replay-proxy` | Proxy used to replay discovered paths |
| `scheme` | Scheme setting for applicable target input modes |

### 9.1 Example: Conservative Connection Settings

For a local test environment, you might configure:

```ini
[connection]
timeout = 5
delay = 0.5
max-rate = 2
max-retries = 1
```

This provides:

- A five-second timeout.
- A half-second request delay.
- A maximum rate of two requests per second.
- One retry for failed requests.

These are example values, not universal recommendations.

## 10. The `[advanced-filtering]` Section

Dirsearch supports advanced response matchers and filters.

These settings allow you to define more detailed conditions for deciding which responses should be included or excluded.

Example:

```ini
[advanced-filtering]
matcher-mode = or
filter-mode = or

# match-status = 200-299,401,403
# filter-status = 500-599
# match-size = 100-2000
# filter-size = 0
# match-words = 10-100
# filter-words = 0
# match-lines = 2-50
# filter-lines = 0
# match-regex = "admin"
# filter-regex = "not found"
```

The `matcher-mode` and `filter-mode` settings control how multiple advanced conditions are combined.

For example, an `or` mode combines conditions so that a response can satisfy any applicable condition.

Advanced filtering is useful when normal status-code and response-size filtering is insufficient.

Do not enable filters without understanding their effect. An overly restrictive configuration can hide legitimate findings.

## 11. The `[advanced]` Section

The `[advanced]` section contains additional scanning features.

Example:

```ini
[advanced]
crawl = False
```

The `crawl` setting controls Dirsearch's crawling functionality.

This is separate from ordinary wordlist-based path discovery.

Keep the setting disabled unless you specifically need the additional behavior and understand its impact on the scan.

## 12. The `[view]` Section

The `[view]` section controls how information is displayed.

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

Important settings:

| Setting | Purpose |
|---|---|
| `full-url` | Displays full URLs |
| `quiet-mode` | Reduces terminal output |
| `color` | Enables or disables colored output |
| `show-redirects-history` | Displays redirect history |
| `disable-cli` | Disables command-line output |
| `verbose` | Enables more detailed output |

These settings affect presentation rather than the fundamental path-discovery process.

## 13. The `[output]` Section

The `[output]` section controls report generation and related output settings.

Example:

```ini
[output]
output-formats = plain
output-sql-table = {scheme}_{host}:{port}
```

You can also configure output paths:

```ini
[output]
output-formats = html
output-file = reports/{host}/{date}.{extension}
```

This allows report files to be organized automatically using target information and scan dates.

Database-related settings include:

```ini
[output]
mysql-url = mysql://user:password@localhost/dirsearch
postgres-url = postgres://user:password@localhost/dirsearch
```

Avoid storing real credentials in configuration files that might be committed to a public repository.

The output section can also contain logging and response-saving settings, depending on the installed version.

## 14. Selecting a Custom Configuration File

You are not limited to the default `config.ini`.

Dirsearch provides:

```bash
--config PATH
```

This lets you select another configuration file.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --config ./lab-config.ini
```

Dirsearch will use the specified configuration file.

### 14.1 Why Use Multiple Configuration Files?

Different testing environments may require different settings.

For example:

```text
dirsearch/
├── config.ini
├── lab-config.ini
├── development-config.ini
└── low-rate-config.ini
```

Possible purposes:

| File | Purpose |
|---|---|
| `config.ini` | General default configuration |
| `lab-config.ini` | Local learning environment |
| `development-config.ini` | Development testing |
| `low-rate-config.ini` | Conservative request-rate configuration |

This makes it easier to switch between known configurations without repeatedly editing the same file.

## 15. Using the `DIRSEARCH_CONFIG` Environment Variable

Dirsearch also supports selecting a configuration file through the environment variable:

```text
DIRSEARCH_CONFIG
```

This is useful when you want a custom configuration to be selected without adding `--config` to every command.

### 15.1 Linux

For the current terminal session:

```bash
export DIRSEARCH_CONFIG="$HOME/dirsearch-config.ini"
```

Run Dirsearch:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

To inspect the variable:

```bash
echo "$DIRSEARCH_CONFIG"
```

To remove it from the current shell:

```bash
unset DIRSEARCH_CONFIG
```

### 15.2 Windows PowerShell

For the current PowerShell session:

```powershell
$env:DIRSEARCH_CONFIG = "C:\Dirsearch\dirsearch-config.ini"
```

Run Dirsearch:

```powershell
python .\dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt
```

To inspect the variable:

```powershell
$env:DIRSEARCH_CONFIG
```

To remove it:

```powershell
Remove-Item Env:DIRSEARCH_CONFIG
```

The environment variable is useful for repeatable workflows, scripts, and automated environments.

## 16. Configuration Values and Command-Line Options

Many configuration settings correspond to command-line options.

For example:

| Configuration setting | CLI option |
|---|---|
| `threads` | `--threads` |
| `recursive` | `--recursive` |
| `timeout` | `--timeout` |
| `delay` | `--delay` |
| `max-rate` | `--max-rate` |
| `max-retries` | `--retries` |
| `http-method` | `--http-method` |
| `user-agent` | `--user-agent` |
| `output-formats` | `--output-formats` |
| `output-file` | `--output-file` |

This relationship allows you to use a configuration file for recurring defaults and command-line arguments for individual scans.

### 16.1 Example

Suppose your configuration contains:

```ini
[connection]
timeout = 5
max-rate = 2
```

For a particular authorized local test, you may want a different timeout.

You can provide the command-line option:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 10
```

This is a convenient way to specify a per-run value.

For complex workflows involving saved sessions, inspect the session documentation as well: session-restored settings introduce another configuration source that should not be confused with ordinary defaults.

## 17. Important Configuration Practices

A configuration file can save time, but poor configuration management can cause confusing results.

Follow these practices:

### 17.1 Keep a Backup

Before changing the default configuration:

```bash
cp config.ini config.ini.backup
```

### 17.2 Use Comments

Comments help explain why a setting exists.

Example:

```ini
[connection]

# Conservative request rate for local testing
max-rate = 2

# Retry temporary failures once
max-retries = 1
```

### 17.3 Avoid Unnecessary Settings

Do not configure every available option just because it exists.

Start with the settings you actually need.

### 17.4 Keep Credentials Private

Do not commit real passwords, authentication tokens, cookies, or database credentials to public repositories.

### 17.5 Validate Configuration Changes

After modifying a configuration file:

1. Run Dirsearch with a small local test.
2. Check the terminal output.
3. Confirm that the expected settings are being applied.
4. Inspect the generated report if output settings were changed.

### 17.6 Consult the Installed Version

Configuration options and defaults can change between releases.

Use the `config.ini` shipped with your installed version and the corresponding official documentation rather than copying an old configuration from an unrelated tutorial.

## 18. Practical Lab

Perform all exercises against your own local application.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A local web application.
- A small wordlist.
- Access to the Dirsearch project directory.

### Exercise 1 — Inspect the Default Configuration

Navigate to the project directory:

```bash
cd dirsearch
```

Inspect the configuration:

```bash
cat config.ini
```

Identify these sections:

- `[general]`
- `[dictionary]`
- `[request]`
- `[connection]`
- `[output]`

**Questions:**

1. Which section contains the timeout setting?
2. Which section contains wordlist settings?
3. Which section controls report output?

### Exercise 2 — Create a Custom Configuration

Create a new file:

```text
lab-config.ini
```

Add:

```ini
[connection]
timeout = 5
delay = 0.5
max-rate = 2
max-retries = 1

[output]
output-formats = plain
output-file = lab-report.txt
```

Save the file.

### Exercise 3 — Run Dirsearch with the Custom Configuration

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --config ./lab-config.ini
```

Observe:

- Whether the scan starts.
- Whether the configured connection settings are used.
- Whether the report is generated at the configured location.

### Exercise 4 — Use an Environment Variable

On Linux:

```bash
export DIRSEARCH_CONFIG="$PWD/lab-config.ini"
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Then inspect:

```bash
echo "$DIRSEARCH_CONFIG"
```

Remove the variable:

```bash
unset DIRSEARCH_CONFIG
```

**Questions:**

1. What does `DIRSEARCH_CONFIG` control?
2. How is it different from `--config`?
3. Why might an environment variable be useful in automation?

### Exercise 5 — Modify a General Setting

Add the following to your custom configuration:

```ini
[general]
recursive = False
```

Run the scan again.

Observe the behavior and explain why defining recurring settings in one configuration file can make command-line commands easier to maintain.

## 19. Knowledge Check

### Questions

**1. What is Dirsearch's default configuration filename?**

A. `settings.json`

B. `config.ini`

C. `dirsearch.yaml`

D. `options.xml`

**2. Which option selects a custom configuration file?**

A. `--wordlist`

B. `--config`

C. `--output-file`

D. `--timeout`

**3. What does `DIRSEARCH_CONFIG` do?**

A. Selects a configuration file through an environment variable.

B. Changes the target hostname.

C. Creates a new wordlist.

D. Enables recursive scanning automatically.

**4. Which section contains connection-related settings?**

A. `[dictionary]`

B. `[view]`

C. `[connection]`

D. `[output]`

**5. Where would you configure the default HTTP method?**

A. `[request]`

B. `[output]`

C. `[advanced]`

D. `[view]`

**6. Which section controls report generation?**

A. `[general]`

B. `[output]`

C. `[dictionary]`

D. `[advanced-filtering]`

**7. Why should you keep credentials out of public configuration files?**

A. They increase the wordlist size.

B. They can expose sensitive authentication information.

C. They disable HTTP requests.

D. They prevent report generation.

### Answer Key

1. **B** — Dirsearch uses `config.ini` by default.
2. **B** — `--config` selects a custom configuration file.
3. **A** — The environment variable specifies a configuration file.
4. **C** — Connection settings belong to `[connection]`.
5. **A** — HTTP request settings belong to `[request]`.
6. **B** — Report settings belong to `[output]`.
7. **B** — Public configuration files can expose credentials and other secrets.

## 20. Key Takeaways

- Dirsearch uses an INI-style configuration file.
- The default configuration file is `config.ini` in the project directory.
- Configuration sections group related settings.
- `--config` selects a custom configuration file.
- `DIRSEARCH_CONFIG` selects a configuration file through an environment variable.
- The `[general]` section controls general scanning behavior.
- The `[dictionary]` section controls wordlist processing.
- The `[request]` section controls HTTP request settings.
- The `[connection]` section controls connection behavior.
- The `[output]` section controls report generation.
- Configuration files are useful for repeatable workflows.
- Keep credentials private and validate configuration changes.

## 21. References

- [Dirsearch — Official Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch — Official Configuration File](https://github.com/maurosoria/dirsearch/blob/master/config.ini)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>