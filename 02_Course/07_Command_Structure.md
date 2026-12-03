

# Dirsearch Command Structure

## 1. Introduction

Dirsearch is a command-line tool. This means that users interact with it by executing commands and supplying options that control its behavior.

Understanding command structure is essential because a discovery scan can involve several different settings:

- Target specification.
- Wordlist selection.
- File extensions.
- HTTP methods.
- Request headers.
- Connection settings.
- Filtering rules.
- Output configuration.

A correctly structured command allows you to control these settings without changing the application's source code.

In this lesson, you will learn:

- The general structure of a Dirsearch command.
- The difference between options and arguments.
- Short and long option formats.
- How to combine multiple options.
- How to use values with options.
- How to read and understand command examples.
- How to troubleshoot common command-line mistakes.

All practical exercises must be performed against systems you own or are explicitly authorized to test.

## 2. General Command Structure

A basic Dirsearch command follows this structure:

```bash
python3 dirsearch.py [options] [arguments]
```

When Dirsearch is installed as a command-line package, the structure becomes:

```bash
dirsearch [options] [arguments]
```

A simple example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

Let's break it down:

| Component | Description |
|---|---|
| `python3` | Starts the Python interpreter |
| `dirsearch.py` | Executes the Dirsearch application |
| `-u` | Specifies the target URL |
| `http://127.0.0.1:8000/` | Value supplied to the target option |

The command-line options determine how Dirsearch performs its operation.

## 3. What Are Command-Line Options?

An option is a command-line parameter that changes or configures application behavior.

For example:

```bash
-u
```

The `-u` option tells Dirsearch that the following value represents a target URL.

Another example:

```bash
-e php,html,js
```

The `-e` option specifies a list of extensions.

Options generally begin with one or two hyphens.

### 3.1 Short Options

Short options use a single hyphen followed by a character.

Examples:

```bash
-u
-e
-w
-t
-m
-H
```

Short options are convenient when writing commands quickly.

### 3.2 Long Options

Long options use two hyphens followed by a descriptive name.

Examples:

```bash
--url
--extensions
--wordlists
--threads
--http-method
--header
```

Long options are generally easier to understand because their names describe their purpose.

### 3.3 Short and Long Option Equivalents

Many Dirsearch options have both short and long forms.

| Short Option | Long Option | Purpose |
|---|---|---|
| `-u` | `--url` | Specify target URL |
| `-e` | `--extensions` | Specify file extensions |
| `-w` | `--wordlists` | Specify wordlist files |
| `-t` | `--threads` | Set thread count |
| `-m` | `--http-method` | Set HTTP method |
| `-H` | `--header` | Add HTTP request header |
| `-d` | `--data` | Provide request data |
| `-X` | `--exclude-extensions` | Exclude extensions |
| `-f` | `--force-extensions` | Force extension generation |
| `-r` | `--recursive` | Enable recursive scanning |

You can use either form.

For example, these commands express the same target:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

```bash
python3 dirsearch.py --url http://127.0.0.1:8000/
```

**Important:** Not every Dirsearch option has a short form. Some options are available only through their long names.

## 4. Options and Arguments

Understanding the difference between an option and its argument is important.

An option identifies a setting.

An argument supplies the value for that setting.

Consider:

```bash
python3 dirsearch.py -e php,html
```

In this example:

- `-e` is the option.
- `php,html` is its argument.

Another example:

```bash
python3 dirsearch.py -t 25
```

Here:

- `-t` is the option.
- `25` is the argument.

### 4.1 Options That Require Values

Some options require a value.

Examples:

```bash
-u http://127.0.0.1:8000/
```

```bash
-w wordlist.txt
```

```bash
-t 25
```

```bash
-m POST
```

The value determines how the option is applied.

### 4.2 Boolean Options

Some options enable or disable a feature simply by being present.

For example:

```bash
-r
```

This enables recursive scanning.

Another example:

```bash
-f
```

This enables forced extension handling.

These options do not require a separate value.

### 4.3 Understanding the Difference

| Command | Option | Argument | Type |
|---|---|---|---|
| `-u http://localhost/` | `-u` | URL | Value-based |
| `-e php,html` | `-e` | Extensions | Value-based |
| `-t 25` | `-t` | Number | Value-based |
| `-r` | `-r` | None | Boolean |
| `-f` | `-f` | None | Boolean |

## 5. Combining Multiple Options

A Dirsearch command can contain multiple options.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html,js \
  -w wordlist.txt \
  -t 20
```

This command combines four settings:

| Option | Value | Purpose |
|---|---|---|
| `-u` | Local target URL | Defines the target |
| `-e` | `php,html,js` | Specifies extensions |
| `-w` | `wordlist.txt` | Selects a wordlist |
| `-t` | `20` | Sets the thread count |

The order of independent options generally does not change their meaning.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html
```

And:

```bash
python3 dirsearch.py \
  -e php,html \
  -u http://127.0.0.1:8000/
```

Both specify the same target and extension list.

However, always follow the expected syntax for options that require values.

## 6. Writing Commands Across Multiple Lines

Long commands can become difficult to read.

You can split a command across multiple lines.

### 6.1 Linux and macOS

Use a backslash (`\`) at the end of each continued line:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html,js \
  -w wordlist.txt \
  -t 20
```

The backslash tells the shell that the command continues on the next line.

### 6.2 Windows PowerShell

Use the backtick character:

```powershell
python dirsearch.py `
  -u http://127.0.0.1:8000/ `
  -e php,html,js `
  -w wordlist.txt `
  -t 20
```

### 6.3 Windows Command Prompt

Use the caret character:

```cmd
python dirsearch.py ^
  -u http://127.0.0.1:8000/ ^
  -e php,html,js ^
  -w wordlist.txt ^
  -t 20
```

**Important:** These continuation characters belong to the shell, not to Dirsearch itself.

## 7. Understanding Common Command Patterns

Let's examine several common command structures.

### 7.1 Basic Target Command

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

Purpose:

- Defines the target.
- Uses the configured default scanning settings.
- Starts a basic discovery operation.

### 7.2 Target with Extensions

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html,js
```

Purpose:

- Defines the target.
- Specifies extensions for candidate generation.

### 7.3 Target with a Custom Wordlist

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt
```

Purpose:

- Defines the target.
- Uses a custom wordlist instead of relying on the configured default.

### 7.4 Target with Recursive Scanning

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -r
```

Purpose:

- Enables recursive discovery.
- Allows Dirsearch to continue scanning discovered directories.

### 7.5 Target with a Custom HTTP Method

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -m GET
```

Purpose:

- Defines the target.
- Explicitly selects the HTTP method.

The default HTTP method is `GET`, so specifying it is not necessary in this example.

### 7.6 Target with a Custom Header

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "X-Test: Academy"
```

Purpose:

- Defines the target.
- Adds a custom HTTP request header.

### 7.7 Target with a Report

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --json-report results.json
```

Purpose:

- Defines the target.
- Saves the scan results in JSON format.

## 8. Reading a Command Step by Step

Being able to read a command is just as important as being able to write one.

Consider this example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html \
  -w wordlist.txt \
  -t 20 \
  -r \
  --json-report results.json
```

Let's interpret it step by step.

| Part | Interpretation |
|---|---|
| `python3` | Starts Python |
| `dirsearch.py` | Runs Dirsearch |
| `-u` | Introduces the target URL |
| `http://127.0.0.1:8000/` | Local target |
| `-e` | Introduces the extension list |
| `php,html` | Selected extensions |
| `-w` | Introduces the wordlist |
| `wordlist.txt` | Custom wordlist |
| `-t` | Introduces the thread count |
| `20` | Configured thread count |
| `-r` | Enables recursive scanning |
| `--json-report` | Enables JSON report output |
| `results.json` | Report destination |

The complete command tells Dirsearch how to configure and execute the scan.

## 9. Getting Help from the Command Line

You do not need to memorize every available option.

Dirsearch provides built-in help.

### 9.1 Basic Help

```bash
python3 dirsearch.py -h
```

This displays commonly used options.

### 9.2 Full Help

```bash
python3 dirsearch.py -hh
```

This displays the complete option list.

### 9.3 Version Information

```bash
python3 dirsearch.py --version
```

This displays the installed version.

### 9.4 Why Help Matters

Command-line options can change between releases.

The help output from your installed version is an important reference when:

- An option is not recognized.
- An option behaves differently than expected.
- You are following an older tutorial.
- You need to verify an option's exact name.
- You are using a different Dirsearch release.

## 10. Common Command-Line Mistakes

Incorrect command construction can prevent Dirsearch from starting or produce unexpected behavior.

### 10.1 Missing Option Value

Incorrect:

```bash
python3 dirsearch.py -u
```

Problem:

The `-u` option requires a target URL.

Correct:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

### 10.2 Incorrect Extension Separator

Incorrect:

```bash
python3 dirsearch.py -e php html js
```

Problem:

The extension list is expected as a comma-separated value.

Correct:

```bash
python3 dirsearch.py -e php,html,js
```

### 10.3 Incorrect Wordlist Path

Incorrect:

```bash
python3 dirsearch.py -w missing-wordlist.txt
```

Problem:

The specified file does not exist at that location.

Correct:

```bash
python3 dirsearch.py -w /path/to/wordlist.txt
```

Use a real path to an existing wordlist.

### 10.4 Using an Unknown Option

Example:

```bash
python3 dirsearch.py --unknown-option
```

Problem:

Dirsearch does not recognize the supplied option.

Solution:

Check the installed version's help output:

```bash
python3 dirsearch.py -hh
```

### 10.5 Incorrect Quoting

A header containing spaces should be quoted:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -H "X-Test: Academy Header"
```

Quoting ensures that the shell passes the header as one argument.

### 10.6 Mixing Shell Syntax

A Linux command using `\` for line continuation may not work as expected in PowerShell.

Use the continuation syntax supported by your terminal.

## 11. Practical Exercise

Use your local Dirsearch installation.

### Exercise 1 — Inspect Help

Run:

```bash
python3 dirsearch.py -h
```

Then run:

```bash
python3 dirsearch.py -hh
```

Identify five options that appear in the full help output.

### Exercise 2 — Identify Options and Arguments

Analyze the following command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html \
  -w wordlist.txt \
  -t 15
```

Write down:

1. The target option.
2. The target value.
3. The extension option.
4. The extension value.
5. The wordlist option.
6. The wordlist value.
7. The thread option.
8. The thread value.

### Exercise 3 — Convert Short Options to Long Options

Rewrite the following command using long options wherever an equivalent exists:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e php,html \
  -w wordlist.txt \
  -t 20
```

### Exercise 4 — Build a Command

Construct a command with the following requirements:

- Target: `http://127.0.0.1:8000/`
- Extensions: `php,html,js`
- Wordlist: `wordlist.txt`
- Recursive scanning enabled.
- JSON report: `academy-results.json`

Write the complete command.

### Exercise 5 — Troubleshooting

Identify the problems in this command:

```bash
python3 dirsearch.py \
  -u \
  -e php html \
  -w missing.txt \
  --unknown-option
```

Explain what needs to be corrected.

## 12. Knowledge Check

**1. What does an option generally represent?**

A. A discovered web directory.

B. A setting that controls application behavior.

C. An HTTP response.

D. A wordlist entry.

**2. What is the long form of `-u`?**

A. `--user`

B. `--url`

C. `--upload`

D. `--update`

**3. Which option specifies file extensions?**

A. `-w`

B. `-t`

C. `-e`

D. `-m`

**4. What is the argument in `-t 20`?**

A. `-t`

B. `20`

C. `python3`

D. `dirsearch.py`

**5. Which option enables recursive scanning?**

A. `-r`

B. `-u`

C. `-e`

D. `-w`

**6. Which command displays the full help output?**

A. `python3 dirsearch.py -v`

B. `python3 dirsearch.py -hh`

C. `python3 dirsearch.py -install`

D. `python3 dirsearch.py -start`

**7. Which character is commonly used for line continuation in Linux shells?**

A. `^`

B. `&`

C. `\`

D. `@`

**8. What should you do if Dirsearch reports an unknown option?**

A. Randomly replace the option.

B. Remove Python.

C. Check the installed version's help output.

D. Increase the thread count.

## 13. Key Takeaways

- Dirsearch commands consist of an executable and command-line options.
- Options configure application behavior.
- Arguments provide values to options.
- Short options use one hyphen.
- Long options use two hyphens.
- Some options require values, while others act as switches.
- Multiple options can be combined in one command.
- Shells use different characters for multiline commands.
- `-h` displays common help information.
- `-hh` displays the complete option list.
- Always verify command syntax against your installed version.

## 14. References

- [Dirsearch Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Official README](https://github.com/maurosoria/dirsearch/blob/master/README.md)

## 15. Next Lesson

Continue to:

[08 — Target Specification](08_Target_Specification.md)

In the next lesson, you will learn how to specify targets in Dirsearch, work with different target input methods, and understand how target selection affects a discovery scan.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

