# Configuration Reference

## 1. Overview

Dirsearch supports configuration files for managing default scan settings.

Instead of specifying every option through command-line arguments, you can define frequently used settings in a configuration file.

The configuration system is useful for:

- Maintaining consistent scan settings.
- Reusing common request configurations.
- Managing wordlist and extension defaults.
- Controlling connection behavior.
- Defining output preferences.
- Separating configurations for different testing environments.

The default configuration file is:

```text
config.ini
```

It is located in the Dirsearch project directory.

---

## 2. Configuration File Selection

Dirsearch supports three ways to select a configuration file.

| Method | Description |
|---|---|
| Default `config.ini` | Uses the configuration file inside the project directory |
| `--config` | Selects a custom configuration file |
| `DIRSEARCH_CONFIG` | Selects a configuration file through an environment variable |

### 2.1 Default Configuration

When no custom configuration is specified, Dirsearch uses its default `config.ini`.

```bash
python3 dirsearch.py -u https://example.com
```

### 2.2 Custom Configuration

Use `--config` to select another configuration file.

```bash
python3 dirsearch.py \
  -u https://example.com \
  --config /path/to/custom.ini
```

This is useful when maintaining separate configurations for different environments.

### 2.3 Environment Variable

You can also specify the configuration file through `DIRSEARCH_CONFIG`.

Linux:

```bash
export DIRSEARCH_CONFIG=/path/to/custom.ini
```

Windows PowerShell:

```powershell
$env:DIRSEARCH_CONFIG = "C:\Dirsearch\custom.ini"
```

Then run Dirsearch normally:

```bash
python3 dirsearch.py -u https://example.com
```

The selected configuration file is used instead of the default project configuration.

---

## 3. Configuration File Structure

Dirsearch uses INI-style configuration sections.

A configuration file contains:

- Section names enclosed in square brackets.
- Key-value pairs.
- Optional comments beginning with `#`.

Example:

```ini
[general]
threads = 25
recursive = False

[request]
http-method = get
follow-redirects = False

[connection]
timeout = 7.5
delay = 0
```

### 3.1 Sections

A section groups related configuration settings.

For example:

```ini
[connection]
timeout = 7.5
delay = 0
max-rate = 0
```

All three settings belong to the connection section.

### 3.2 Comments

Lines beginning with `#` are comments.

```ini
[general]

# Number of brute-force processes
threads = 25
```

Comments are useful for documenting custom configurations.

### 3.3 Boolean Values

Boolean settings commonly use:

```ini
recursive = True
```

or:

```ini
recursive = False
```

Use the format shown in the official configuration template.

---

## 4. General Section

The `[general]` section contains scan-level settings.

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
exclude-subdirs = %%ff/,.;/,..;/,;/,./,../,%%2e/,%%2e%%2e/
random-user-agents = False
max-time = 0
target-max-time = 0
exit-on-error = False
skip-on-status = 429
auto-calibration = False
```

### General Settings Reference

| Setting | Description |
|---|---|
| `threads` | Number of brute-force processes |
| `async` | Enables asynchronous execution |
| `recursive` | Enables recursive scanning |
| `deep-recursive` | Enables recursive scanning at every directory depth |
| `force-recursive` | Forces recursive scanning for discovered paths |
| `recursion-status` | Status codes that trigger recursive scanning |
| `max-recursion-depth` | Maximum recursion depth |
| `exclude-subdirs` | Subdirectories excluded from scanning |
| `random-user-agents` | Enables random User-Agent selection |
| `max-time` | Maximum scan runtime |
| `target-max-time` | Maximum runtime for an individual target |
| `exit-on-error` | Controls termination after errors |
| `skip-on-status` | Skips targets returning configured status codes |
| `auto-calibration` | Enables additional wildcard calibration behavior |

Additional settings can be defined in this section, including status-code and response filters.

---

## 5. Advanced Filtering Section

The `[advanced-filtering]` section contains advanced matching and filtering configuration.

Example:

```ini
[advanced-filtering]
matcher-mode = or
filter-mode = or

#match-status = 200-299,401,403
#filter-status = 500-599

#match-size = 100-2000
#filter-size = 0

#match-words = 10-100
#filter-words = 0

#match-lines = 2-50
#filter-lines = 0

#match-regex = "admin"
#filter-regex = "not found"

#match-header = etag: w/
#filter-header = x-cache: fallback

#match-header-regex = "etag: .+"
#filter-header-regex = "x-cache: fallback-[0-9]+"

#match-time = >100
#filter-time = >2000
```

### Advanced Filtering Settings

| Setting | Description |
|---|---|
| `matcher-mode` | Controls how multiple match conditions are combined |
| `filter-mode` | Controls how multiple filter conditions are combined |
| `match-status` | Matches responses by status code |
| `filter-status` | Filters responses by status code |
| `match-size` | Matches responses by size |
| `filter-size` | Filters responses by size |
| `match-words` | Matches responses by word count |
| `filter-words` | Filters responses by word count |
| `match-lines` | Matches responses by line count |
| `filter-lines` | Filters responses by line count |
| `match-regex` | Matches response content using regular expressions |
| `filter-regex` | Filters response content using regular expressions |
| `match-header` | Matches response headers |
| `filter-header` | Filters responses using header values |
| `match-header-regex` | Matches headers using regular expressions |
| `filter-header-regex` | Filters headers using regular expressions |
| `match-time` | Matches responses based on response time |
| `filter-time` | Filters responses based on response time |

These settings are advanced and are not required for ordinary directory discovery workflows.

---

## 6. Dictionary Section

The `[dictionary]` section controls wordlist processing and extension behavior.

Example:

```ini
[dictionary]
default-extensions = php,asp,aspx,jsp,html,htm
force-extensions = False
overwrite-extensions = False
lowercase = False
uppercase = False
capital = False

#exclude-extensions = old,log
#prefixes = .,admin
#suffixes = ~,.bak
#wordlists = /path/to/wordlist1.txt,/path/to/wordlist2.txt
#wordlist-categories = common,conf,web

wordlist-backend = auto
wordlist-max-size = 500000
```

### Dictionary Settings Reference

| Setting | Description |
|---|---|
| `default-extensions` | Default extensions used for wordlist processing |
| `force-extensions` | Forces extensions to be appended to entries |
| `overwrite-extensions` | Replaces existing extensions with selected extensions |
| `lowercase` | Converts wordlist entries to lowercase |
| `uppercase` | Converts wordlist entries to uppercase |
| `capital` | Capitalizes wordlist entries |
| `exclude-extensions` | Excludes selected extensions |
| `prefixes` | Adds prefixes to wordlist entries |
| `suffixes` | Adds suffixes to wordlist entries |
| `wordlists` | Defines custom wordlist paths |
| `wordlist-categories` | Selects bundled wordlist categories |
| `wordlist-backend` | Selects the wordlist generation backend |
| `wordlist-max-size` | Limits the maximum number of generated entries |

### Example: Custom Dictionary Settings

```ini
[dictionary]
default-extensions = php,html,js
force-extensions = False
overwrite-extensions = False
lowercase = True
uppercase = False
capital = False
wordlist-backend = auto
wordlist-max-size = 100000
```

This configuration defines the default extension list and wordlist transformation behavior.

---

## 7. Request Section

The `[request]` section defines HTTP request behavior.

Example:

```ini
[request]
http-method = get
request-backend = python
follow-redirects = False

#headers = [
#  "Header1: Value",
#  "Header2: Value"
#]

#headers-file = /path/to/headers.txt
#user-agent = MyUserAgent
#cookie = SESSIONID=123
```

### Request Settings Reference

| Setting | Description |
|---|---|
| `http-method` | HTTP method used for requests |
| `request-backend` | Selects the request backend |
| `follow-redirects` | Enables HTTP redirect following |
| `headers` | Defines custom HTTP headers |
| `headers-file` | Loads HTTP headers from a file |
| `user-agent` | Defines a custom User-Agent |
| `cookie` | Defines HTTP cookies |

### Example: Custom Request Configuration

```ini
[request]
http-method = get
request-backend = python
follow-redirects = True
user-agent = Dirsearch-Academy-Lab
cookie = SESSIONID=example
```

This example configures request behavior for an authorized lab environment.

---

## 8. Connection Section

The `[connection]` section controls network and connection behavior.

Example:

```ini
[connection]
timeout = 7.5
delay = 0
max-rate = 0
max-retries = 1

#scheme = http
#proxies = ["localhost:8080"]
#proxies-file = /path/to/proxies.txt
#replay-proxy = localhost:8000
#network-interface = eth0
```

### Connection Settings Reference

| Setting | Description |
|---|---|
| `timeout` | Request timeout in seconds |
| `delay` | Delay between requests |
| `max-rate` | Maximum request rate |
| `max-retries` | Number of retries for failed requests |
| `scheme` | Default URI scheme |
| `proxies` | Proxy configuration |
| `proxies-file` | File containing proxy servers |
| `replay-proxy` | Proxy used to replay discovered paths |
| `network-interface` | Network interface used for connections |

### Example: Conservative Connection Settings

```ini
[connection]
timeout = 10
delay = 0.5
max-rate = 3
max-retries = 1
```

These settings provide a conservative request configuration.

---

## 9. Advanced Section

The `[advanced]` section contains additional scanning behavior.

Example:

```ini
[advanced]
crawl = False
```

| Setting | Description |
|---|---|
| `crawl` | Enables crawling for new paths discovered in responses |

Crawling and dictionary-based path discovery are different techniques. Crawling discovers links from responses, while wordlist-based scanning tests generated paths.

---

## 10. View Section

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

### View Settings Reference

| Setting | Description |
|---|---|
| `full-url` | Displays complete URLs |
| `quiet-mode` | Reduces terminal output |
| `color` | Enables colored output |
| `show-redirects-history` | Displays redirect history |
| `disable-cli` | Disables command-line output |
| `verbose` | Enables additional output details |

These settings affect how scan information is presented, not the target's application behavior.

---

## 11. Output Section

The `[output]` section defines report generation and output destinations.

Example:

```ini
[output]
output-formats = plain

#output-file = reports/{host}/{scheme}_{port}.{extension}
#mysql-url = mysql://user:password@localhost/database
#postgres-url = postgres://user:password@localhost/database

output-sql-table = {scheme}_{host}:{port}

#log-file = /path/to/dirsearch.log
#log-file-size = 50000000

#save-response = responses/
```

### Output Settings Reference

| Setting | Description |
|---|---|
| `output-formats` | Selects report formats |
| `output-file` | Defines the report output path |
| `mysql-url` | MySQL database connection URL |
| `postgres-url` | PostgreSQL database connection URL |
| `output-sql-table` | Defines the SQL output table name |
| `log-file` | Defines the log file path |
| `log-file-size` | Configures the log file size limit |
| `save-response` | Defines a directory for matched response bodies |

The command-line option `--save-response-jsonl` is also available for JSONL response capture.

### Supported Output Formats

```ini
[output]
output-formats = plain
```

Available formats include:

- `simple`
- `plain`
- `json`
- `xml`
- `md`
- `csv`
- `html`
- `sqlite`

MySQL and PostgreSQL are configured through their respective database connection settings.

---

## 12. Output Path Variables

Dirsearch supports variables for organizing report filenames and SQL table names.

| Variable | Description |
|---|---|
| `{extension}` | Report file extension |
| `{format}` | Report format |
| `{host}` | Target hostname or IP |
| `{scheme}` | URI scheme |
| `{port}` | Target port |
| `{date}` | Scan date in `DD-MM-YYYY` format |
| `{datetime}` | Scan date and time |

Example:

```ini
[output]
output-formats = json,html
output-file = reports/{host}/{scheme}_{port}.{extension}
```

For a target such as `https://example.com`, these variables help generate organized report paths.

---

## 13. Complete Configuration Example

The following is an illustrative configuration combining the documented sections.

It is not a replacement for the official `config.ini` distributed with your installed version.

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
target-max-time = 0
exit-on-error = False
skip-on-status = 429
auto-calibration = False

[advanced-filtering]
matcher-mode = or
filter-mode = or

[dictionary]
default-extensions = php,html,js
force-extensions = False
overwrite-extensions = False
lowercase = False
uppercase = False
capital = False
wordlist-backend = auto
wordlist-max-size = 500000

[request]
http-method = get
request-backend = python
follow-redirects = False

[connection]
timeout = 10
delay = 0
max-rate = 3
max-retries = 1

[advanced]
crawl = False

[view]
full-url = False
quiet-mode = False
color = True
show-redirects-history = False
disable-cli = False
verbose = False

[output]
output-formats = plain
output-sql-table = {scheme}_{host}:{port}
```

Before using a custom configuration, compare it with the official `config.ini` from the same Dirsearch version.

---

## 14. Configuration Precedence

Configuration values and command-line arguments can both define scan behavior.

For example:

Configuration file:

```ini
[connection]
timeout = 10
```

Command line:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --timeout 20
```

When an option is explicitly supplied on the command line, it can override the corresponding configuration value.

For reliable behavior:

1. Inspect the active configuration file.
2. Check the command-line arguments.
3. Inspect the installed version's help output.
4. Test important settings in an authorized lab.

Do not assume that every configuration key is available in every historical Dirsearch release.

---

## 15. Configuration Management Best Practices

### 15.1 Keep a Backup

Before modifying the default configuration:

```bash
cp config.ini config.ini.backup
```

### 15.2 Use Separate Configurations

For example:

```text
configs/
├── lab.ini
├── internal-test.ini
└── conservative.ini
```

Run a specific configuration:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --config configs/lab.ini
```

### 15.3 Avoid Storing Sensitive Information

Do not commit configurations containing:

- Real authentication tokens.
- Session cookies.
- Database passwords.
- Private proxy credentials.
- Sensitive internal target information.

Use environment-specific files and appropriate access permissions.

### 15.4 Document Custom Settings

Add comments explaining why important values were changed.

```ini
[connection]

# Conservative request rate for the lab environment
max-rate = 3
```

### 15.5 Verify Configuration Changes

After modifying a configuration file, inspect the available CLI options:

```bash
python3 dirsearch.py -hh
```

Test the configuration against a controlled lab target before using it in a larger workflow.

---

## 16. Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Editing the wrong `config.ini` | Dirsearch may load another configuration file |
| Using an unsupported configuration key | The setting may not have the expected effect |
| Mixing settings from different Dirsearch versions | Configuration formats can change |
| Forgetting to quote complex values | Special characters can cause parsing problems |
| Storing credentials in a public configuration | Can expose sensitive information |
| Assuming CLI and configuration settings are identical | Some settings may have different interfaces |
| Replacing the official configuration without a backup | Makes recovery and comparison harder |
| Assuming a custom configuration is automatically active | Verify the selected file using `--config` or `DIRSEARCH_CONFIG` |

---

## 17. Quick Reference

| Task | Method |
|---|---|
| Use default configuration | `config.ini` |
| Select a custom configuration | `--config PATH` |
| Select configuration through environment | `DIRSEARCH_CONFIG` |
| Configure scan behavior | `[general]` |
| Configure advanced filters | `[advanced-filtering]` |
| Configure wordlists | `[dictionary]` |
| Configure HTTP requests | `[request]` |
| Configure network behavior | `[connection]` |
| Configure crawling | `[advanced]` |
| Configure terminal output | `[view]` |
| Configure reports | `[output]` |
| Inspect available CLI settings | `python3 dirsearch.py -hh` |

---

## 18. Important Notes

1. The installed version's `config.ini` is the authoritative reference for available settings and their defaults.
2. Use `--config` or `DIRSEARCH_CONFIG` when you need a separate configuration.
3. Configuration settings are grouped by function.
4. Command-line arguments can override corresponding configuration values.
5. Keep sensitive values out of public repositories.
6. Back up the original configuration before modifying it.
7. Verify configuration behavior against the exact Dirsearch version you are using.

---

## 19. Official References

- [Dirsearch Configuration Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>