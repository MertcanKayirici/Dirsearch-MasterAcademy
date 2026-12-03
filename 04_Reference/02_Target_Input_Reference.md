# Target Input Reference

## 1. Overview

Dirsearch supports several methods for defining scan targets. Depending on the assessment scope and workflow, targets can be supplied individually, through a file, from standard input, as a CIDR range, or through a raw HTTP request.

This reference describes the available target input methods, their syntax, practical examples, and important considerations.

Only scan systems that you own or have explicit authorization to test.

## 2. Target Input Options

| Option | Description |
|---|---|
| `-u`, `--url` | Specify one or more target URLs |
| `-l`, `--url-list` | Read target URLs from a file |
| `--stdin` | Read target URLs from standard input |
| `--cidr` | Specify a CIDR network range |
| `--raw` | Load a raw HTTP request from a file |
| `--scheme` | Specify the URI scheme when needed for raw requests |

The available options and their exact behavior should be verified against the installed Dirsearch version.

## 3. Single URL Input

### Syntax

```bash
python3 dirsearch.py -u URL
```

Alternative long form:

```bash
python3 dirsearch.py --url URL
```

### Example

```bash
python3 dirsearch.py -u https://example.com
```

### With Additional Options

```bash
python3 dirsearch.py \
  -u https://example.com \
  -w wordlist.txt \
  -e php,html,js
```

### Notes

- The URL identifies the web target.
- Dirsearch can automatically detect the URI scheme in supported versions.
- A target can include a specific path.
- Additional options can be combined with the target argument.

Example with a base path:

```bash
python3 dirsearch.py -u https://example.com/application/
```

## 4. Multiple URL Inputs

Dirsearch supports specifying multiple targets using repeated URL arguments.

### Syntax

```bash
python3 dirsearch.py \
  -u URL_1 \
  -u URL_2
```

### Example

```bash
python3 dirsearch.py \
  -u https://example.com \
  -u https://test.example.com
```

### With Shared Options

```bash
python3 dirsearch.py \
  -u https://example.com \
  -u https://test.example.com \
  -w wordlist.txt \
  -e php,html
```

### Notes

- Each `-u` argument specifies another target.
- Shared command-line options configure the scan.
- Make sure every target is included in the authorized scope.

## 5. URL List Input

The URL-list option reads targets from a file.

### Syntax

```bash
python3 dirsearch.py -l FILE
```

Alternative long form:

```bash
python3 dirsearch.py --url-list FILE
```

### Example File

`targets.txt`:

```text
https://example.com
https://test.example.com
https://dev.example.com
```

### Execution

```bash
python3 dirsearch.py -l targets.txt
```

### With Additional Options

```bash
python3 dirsearch.py \
  -l targets.txt \
  -w wordlist.txt \
  -e php,html
```

### Recommended File Organization

```text
project/
├── targets.txt
├── wordlists/
│   └── common.txt
└── results/
```

### Notes

- Keep one target URL per line.
- Verify that the file exists and is readable.
- Remove accidental entries outside the authorized scope.
- Use absolute paths when relative paths create ambiguity.

## 6. Standard Input (STDIN)

Standard input allows Dirsearch to receive targets from another command or process.

### Syntax

```bash
command | python3 dirsearch.py --stdin
```

### Example

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

### With Additional Options

```bash
cat targets.txt | python3 dirsearch.py \
  --stdin \
  -w wordlist.txt \
  -e php,html
```

### Using Another Command

```bash
printf '%s\n' \
  'https://example.com' \
  'https://test.example.com' \
  | python3 dirsearch.py --stdin
```

### Notes

- STDIN is useful in shell pipelines.
- The input is supplied by the preceding command.
- Each input line should represent a target.
- Verify the data produced by the preceding command before passing it to Dirsearch.

## 7. CIDR Input

CIDR notation specifies an IP network range.

### Syntax

```bash
python3 dirsearch.py --cidr NETWORK/PREFIX
```

### Example

```bash
python3 dirsearch.py --cidr 192.0.2.0/24
```

The example uses the documentation-only IPv4 range `192.0.2.0/24`.

### Understanding CIDR

CIDR stands for Classless Inter-Domain Routing.

A CIDR address combines:

- A network address.
- A prefix length.
- A range of addresses represented by that prefix.

Example:

```text
192.0.2.0/24
```

The `/24` prefix identifies the network portion of the address.

### Important Considerations

- CIDR input is different from a normal URL target.
- A network range does not guarantee that every address hosts a web service.
- Network reachability and web service availability affect the results.
- Use CIDR scanning only within explicitly authorized network ranges.

## 8. Raw HTTP Request Input

Dirsearch can load a complete HTTP request from a file.

This is useful when the request needs custom headers, cookies, or a particular request structure.

### Syntax

```bash
python3 dirsearch.py --raw FILE
```

### Example Request File

`request.txt`:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: */*
Connection: close
```

### Execution

```bash
python3 dirsearch.py --raw request.txt
```

### Specifying the Scheme

If Dirsearch cannot infer the URI scheme, specify it explicitly:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

### Raw Request vs. Request Body File

These options serve different purposes:

| Input method | Purpose |
|---|---|
| `--raw` | Loads a complete HTTP request |
| `--data-file` | Loads request body data only |

Example using a request body:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -m POST \
  --data-file body.txt
```

Example using a complete request:

```bash
python3 dirsearch.py --raw request.txt --scheme https
```

Do not confuse these two input methods.

## 9. Target Input Comparison

| Input method | Best suited for | Input source |
|---|---|---|
| `-u` | Individual targets | Command line |
| Multiple `-u` | A small number of targets | Command line |
| `-l` | Predefined target collections | Text file |
| `--stdin` | Automated pipelines | Standard input |
| `--cidr` | Authorized network ranges | CIDR notation |
| `--raw` | Custom HTTP requests | Request file |

## 10. Common Errors and Troubleshooting

### 10.1 Invalid URL

**Possible cause:** The supplied URL is malformed or incomplete.

Check:

- The hostname.
- The URI scheme.
- Special characters.
- Accidental whitespace.

Example:

```bash
python3 dirsearch.py -u https://example.com
```

### 10.2 URL List File Not Found

**Possible cause:** The supplied file path is incorrect.

Check:

```bash
ls -l targets.txt
```

Use an absolute path if necessary:

```bash
python3 dirsearch.py -l /home/user/project/targets.txt
```

### 10.3 Empty STDIN

**Possible cause:** The preceding command did not produce target URLs.

Check the input independently:

```bash
cat targets.txt
```

Then execute:

```bash
cat targets.txt | python3 dirsearch.py --stdin
```

### 10.4 Raw Request Scheme Problem

**Possible cause:** Dirsearch cannot determine whether the request should use HTTP or HTTPS.

Specify the scheme:

```bash
python3 dirsearch.py \
  --raw request.txt \
  --scheme https
```

### 10.5 Unexpected CIDR Results

**Possible cause:** The specified range contains addresses without reachable web services.

Check:

- Whether the network range is correct.
- Whether the addresses are within the authorized scope.
- Whether web services are available.
- Whether network access is restricted.

## 11. Quick Reference

```bash
# Single target
python3 dirsearch.py -u https://example.com

# Multiple targets
python3 dirsearch.py -u https://example.com -u https://test.example.com

# URL list
python3 dirsearch.py -l targets.txt

# Standard input
cat targets.txt | python3 dirsearch.py --stdin

# CIDR range
python3 dirsearch.py --cidr 192.0.2.0/24

# Raw HTTP request
python3 dirsearch.py --raw request.txt

# Raw request with explicit scheme
python3 dirsearch.py --raw request.txt --scheme https
```

## 12. Official References

- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>