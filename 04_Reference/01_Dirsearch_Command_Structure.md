# Dirsearch Command Structure

## 1. Overview

This reference explains the general command-line structure of Dirsearch, including its executable entry point, target arguments, optional parameters, and common command patterns.

Dirsearch is a command-line web path discovery tool. Its commands combine a target definition with optional wordlist, extension, request, filtering, and execution settings.

Understanding the command structure makes it easier to construct commands, interpret options, and troubleshoot incorrect configurations.

## 2. General Command Syntax

The general structure is:

```bash
python3 dirsearch.py [TARGET INPUT] [OPTIONS]
```

When Dirsearch is installed as a command-line application:

```bash
dirsearch [TARGET INPUT] [OPTIONS]
```

A more descriptive representation is:

```text
dirsearch
    [target specification]
    [wordlist configuration]
    [extension configuration]
    [HTTP request options]
    [filtering options]
    [execution options]
    [output options]
```

Not every command requires every category.

## 3. Command Components

### 3.1 Executable

The executable identifies how Dirsearch is launched.

| Execution method | Example |
|---|---|
| Python source entry point | `python3 dirsearch.py` |
| Installed command | `dirsearch` |
| Windows Python launcher | `py dirsearch.py` |

The appropriate method depends on the installation method and operating system.

### 3.2 Target Input

The target input tells Dirsearch which destination or targets to scan.

| Option | Description |
|---|---|
| `-u`, `--url` | Specify a target URL |
| `-l`, `--url-list` | Read targets from a file |
| `--stdin` | Read targets from standard input |
| `--cidr` | Specify a CIDR network range |
| `--raw` | Load a raw HTTP request from a file |

Examples:

```bash
python3 dirsearch.py -u https://example.com
```

```bash
python3 dirsearch.py -l targets.txt
```

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

```bash
python3 dirsearch.py --cidr 192.0.2.0/24
```

```bash
python3 dirsearch.py --raw request.txt --scheme https
```

Target input methods are covered in:

- `02_Target_Input_Reference.md`

### 3.3 Wordlist Configuration

Wordlists provide the candidate paths that Dirsearch tests against a target.

| Option | Description |
|---|---|
| `-w`, `--wordlists` | Specify wordlist files |
| `--wordlist-categories` | Select bundled wordlist categories |
| `--wordlist-status` | Display wordlist processing information |
| `--wordlist-max-size` | Set the generated wordlist entry limit |

Example:

```bash
python3 dirsearch.py -u https://example.com -w wordlist.txt
```

### 3.4 Extension Configuration

Extensions allow Dirsearch to test filenames with selected suffixes.

| Option | Description |
|---|---|
| `-e`, `--extensions` | Specify extensions |
| `-X`, `--exclude-extensions` | Exclude selected extensions |
| `-f`, `--force-extensions` | Force extensions onto wordlist entries |
| `--overwrite-extensions` | Replace existing extensions |
| `--prefixes` | Add prefixes |
| `--suffixes` | Add suffixes |
| `-L` | Convert wordlist entries to lowercase |
| `-U` | Convert wordlist entries to uppercase |
| `-C` | Capitalize wordlist entries |

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js
```

### 3.5 HTTP Request Configuration

Request options control how Dirsearch communicates with the target.

| Option | Description |
|---|---|
| `-m`, `--http-method` | Select the HTTP method |
| `-d`, `--data` | Specify request body data |
| `--data-file` | Read request body data from a file |
| `-H`, `--header` | Add a custom HTTP header |
| `--headers-file` | Load headers from a file |
| `--cookie` | Specify cookies |
| `--auth` | Configure authentication credentials |
| `--auth-type` | Select an authentication type |
| `-F`, `--follow-redirects` | Follow HTTP redirects |

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m GET \
  -H "Accept: application/json"
```

### 3.6 Filtering Configuration

Filtering options control which responses are displayed or retained.

| Option | Description |
|---|---|
| `-i`, `--include-status` | Include selected status codes |
| `-x`, `--exclude-status` | Exclude selected status codes |
| `--exclude-sizes` | Exclude responses by size |
| `--min-response-size` | Set minimum response size |
| `--max-response-size` | Set maximum response size |
| `--exclude-text` | Exclude responses containing text |
| `--exclude-regex` | Exclude responses matching a regular expression |
| `--exclude-redirect` | Exclude matching redirects |
| `--exclude-response` | Exclude responses matching a specified response pattern |
| `--auto-calibration` | Perform additional wildcard calibration |
| `--match-status` | Match responses by status |
| `--filter-regex` | Filter responses using a regular expression |

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200,301,302 \
  --exclude-sizes 0B
```

### 3.7 Execution and Performance Configuration

Execution options influence how the scan operates.

| Option | Description |
|---|---|
| `-t`, `--threads` | Configure separate brute-force processes |
| `--max-rate` | Limit request rate |
| `--delay` | Add a delay between requests |
| `--timeout` | Configure request timeout |
| `--retries` | Configure retry attempts |
| `--max-time` | Set a maximum scan duration |
| `--sync` | Use the synchronous Python stack |
| `--request-backend` | Select the request backend |

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --max-rate 10 \
  --timeout 10 \
  --retries 1
```

Performance settings should be chosen according to the authorized testing scope and the target's capacity.

### 3.8 Output Configuration

Output options control how scan results are presented and saved.

| Option | Description |
|---|---|
| `-o`, `--output-file` | Specify an output file |
| `-O`, `--output-formats` | Select report formats |
| `--log` | Specify a log file |
| `--full-url` | Display full URLs |
| `--no-color` | Disable colored output |
| `-q`, `--quiet` | Reduce terminal output |
| `-v`, `--verbose` | Increase output detail |
| `--disable-cli` | Disable interactive CLI display |

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -O json \
  -o results.json
```

## 4. Command Construction Examples

The following examples demonstrate how different command components can be combined.

### 4.1 Basic Target Scan

```bash
python3 dirsearch.py -u https://example.com
```

Components:

- Executable: `python3 dirsearch.py`
- Target option: `-u`
- Target value: `https://example.com`

### 4.2 Target with Extensions and Wordlist

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html,js
```

Components:

- Target: `https://example.com`
- Wordlist: `wordlist.txt`
- Extensions: `php`, `html`, `js`

### 4.3 Target with Request Configuration

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  -d "action=search" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

Components:

- HTTP method: `POST`
- Request body: `action=search`
- Custom header: `Content-Type`

### 4.4 Target with Recursion

```bash
python3 dirsearch.py \
  -u https://example.com \
  -r \
  --max-recursion-depth 2
```

Components:

- Target: `https://example.com`
- Recursion: enabled
- Maximum recursion depth: `2`

### 4.5 Target with Filtering and Reporting

```bash
python3 dirsearch.py \
  -u https://example.com \
  -i 200,301,302 \
  --exclude-sizes 0B \
  -O json \
  -o results.json
```

Components:

- Included status codes: `200`, `301`, `302`
- Excluded response size: `0B`
- Output format: JSON
- Output file: `results.json`

## 5. Understanding Option Syntax

Command-line options generally follow one of these patterns.

### 5.1 Short Option

```bash
-u https://example.com
```

A short option usually uses one or two characters.

### 5.2 Long Option

```bash
--url https://example.com
```

A long option uses a descriptive name.

### 5.3 Option with a Value

```bash
-t 20
```

The option is followed by its value.

### 5.4 Option with a Comma-Separated Value

```bash
-e php,html,js
```

Multiple values are supplied in a comma-separated list.

### 5.5 Boolean Option

```bash
-r
```

A boolean-style option enables a behavior without requiring a separate value.

### 5.6 Option with a File Path

```bash
-w /path/to/wordlist.txt
```

The option receives a path to a file or directory, depending on the option's documented behavior.

## 6. Help and Version Commands

Use the built-in help to verify available options for the installed version.

| Command | Purpose |
|---|---|
| `python3 dirsearch.py -h` | Display common help |
| `python3 dirsearch.py --help` | Display common help |
| `python3 dirsearch.py -hh` | Display complete help |
| `python3 dirsearch.py --help-all` | Display complete help |
| `python3 dirsearch.py --version` | Display version information |

The exact options available can change between releases. The installed version's help output is an important reference.

## 7. Command Formatting Best Practices

### Use Line Breaks for Long Commands

Long commands are easier to read when split across multiple lines.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html,js \
  --timeout 10 \
  --retries 1 \
  -O json \
  -o results.json
```

### Keep Related Options Together

Group options by purpose:

1. Target input.
2. Wordlist configuration.
3. Extensions.
4. HTTP request configuration.
5. Filtering.
6. Execution settings.
7. Output.

This is a readability convention, not a requirement that Dirsearch process options in that order.

### Verify Paths

Check that referenced files exist and that the executing user can read them.

```bash
ls -l wordlist.txt
```

### Verify the Installed Version

Before relying on an option, inspect the help output and documentation corresponding to the installed version.

## 8. Quick Reference

| Category | Common options |
|---|---|
| Target | `-u`, `-l`, `--stdin`, `--cidr`, `--raw` |
| Wordlist | `-w`, `--wordlist-categories` |
| Extensions | `-e`, `-X`, `-f`, `--overwrite-extensions` |
| Transformations | `--prefixes`, `--suffixes`, `-L`, `-U`, `-C` |
| HTTP requests | `-m`, `-d`, `--data-file`, `-H`, `--headers-file` |
| Authentication | `--auth`, `--auth-type`, `--cookie` |
| Recursion | `-r`, `--max-recursion-depth`, `--deep-recursive` |
| Filtering | `-i`, `-x`, `--exclude-sizes`, `--exclude-text` |
| Proxy | `--proxy`, `--proxies-file`, `--proxy-auth` |
| Performance | `-t`, `--max-rate`, `--delay`, `--timeout`, `--retries` |
| Output | `-o`, `-O`, `--log`, `--full-url` |
| Sessions | `--session`, `--list-sessions`, `--sessions-dir` |

This table is a quick orientation guide, not a complete list of all supported options.

## 9. Important Notes

- The order of options is generally flexible, but each option must be supplied with the correct arguments.
- Short and long option names are alternative forms when both are documented.
- Some options accept multiple values, while others accept a single value.
- Some options interact with other settings or request backends.
- A syntactically valid command does not guarantee that the target is reachable or that the scan will produce useful results.
- Always consult the complete help output and official documentation for version-specific details.

## 10. Official References

- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)
- [Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>