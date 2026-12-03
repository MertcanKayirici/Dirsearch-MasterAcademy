# Bash Automation

## 1. Overview

Bash is a command-line shell and scripting language commonly used on Linux and Unix-like systems.

It allows security professionals and system administrators to automate repetitive command-line tasks.

When working with Dirsearch, Bash can help you:

- Execute scans against multiple targets.
- Reuse consistent scan configurations.
- Organize output files.
- Validate input files.
- Handle command failures.
- Record execution logs.
- Build repeatable scanning workflows.

This lesson introduces practical Bash techniques for automating authorized Dirsearch scans.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain how Bash automation works.
- Create and execute Bash scripts.
- Store Dirsearch options in variables.
- Use loops to process target lists.
- Create reusable Bash functions.
- Validate files and target URLs.
- Handle command exit codes.
- Organize reports automatically.
- Build a basic multi-target scanning script.

## 3. What Is Bash Automation?

Bash automation means using shell scripts to execute commands and manage workflows automatically.

Without automation, you might run separate commands manually:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -w wordlist.txt

python3 dirsearch.py -u http://127.0.0.1:8081 -w wordlist.txt

python3 dirsearch.py -u http://127.0.0.1:8082 -w wordlist.txt
```

A Bash script can execute these commands using one reusable workflow.

### 3.1 Manual Workflow

```text
Start Terminal
     |
     v
Run Command 1
     |
     v
Run Command 2
     |
     v
Run Command 3
     |
     v
Organize Reports
```

### 3.2 Automated Workflow

```text
       Bash Script
            |
            v
      Read Targets
            |
            v
      Validate Input
            |
            v
      Execute Dirsearch
            |
            v
      Save Reports
            |
            v
      Record Results
```

Automation reduces repetitive work, but it does not remove the need to validate targets and scan configurations.

## 4. Preparing the Environment

For this lesson, use a Linux environment or WSL Ubuntu.

A possible project structure:

```text
dirsearch-automation/
├── dirsearch/
│   └── dirsearch.py
│
├── wordlists/
│   └── common.txt
│
├── targets/
│   └── targets.txt
│
├── scripts/
│   └── scan.sh
│
└── reports/
```

The example assumes that Dirsearch is available in the `dirsearch/` directory.

### 4.1 Check Bash

```bash
bash --version
```

### 4.2 Check Python

```bash
python3 --version
```

Dirsearch currently requires Python 3.11 or newer.

### 4.3 Check Dirsearch

```bash
cd dirsearch
python3 dirsearch.py -h
```

Use the help output from your installed version to verify available options.

## 5. Creating Your First Bash Script

Create:

```text
hello.sh
```

Contents:

```bash
#!/usr/bin/env bash

echo "Dirsearch automation started."
echo "Preparing the scanning environment..."
```

### 5.1 Understanding the Script

```bash
#!/usr/bin/env bash
```

This is called a shebang.

It tells the operating system to execute the script using Bash.

```bash
echo "Dirsearch automation started."
```

`echo` prints text to the terminal.

### 5.2 Execute the Script

You can execute it through Bash:

```bash
bash hello.sh
```

Or make it executable:

```bash
chmod +x hello.sh
./hello.sh
```

## 6. Using Variables

Variables store values that can be reused throughout a script.

Example:

```bash
#!/usr/bin/env bash

TARGET="http://127.0.0.1:8080"
WORDLIST="wordlists/common.txt"

echo "Target: $TARGET"
echo "Wordlist: $WORDLIST"
```

### 6.1 Dirsearch Configuration Variables

You can store common paths and options in variables.

```bash
DIRSEARCH="./dirsearch/dirsearch.py"
WORDLIST="./wordlists/common.txt"
REPORT_DIR="./reports"
```

This makes it easier to update the configuration without editing every command.

### 6.2 Variable Expansion

Use `$` to access a variable:

```bash
echo "$DIRSEARCH"
```

Use braces when a variable is directly followed by other characters:

```bash
echo "${REPORT_DIR}/results.json"
```

### 6.3 Quoting Variables

Prefer quoting variables when passing paths or values to commands:

```bash
python3 "$DIRSEARCH" -w "$WORDLIST"
```

Quoting helps prevent spaces in file paths from being interpreted as separate arguments.

## 7. Using Conditional Statements

Bash supports conditional statements through `if`, `elif`, and `else`.

Example:

```bash
#!/usr/bin/env bash

if [[ -f "targets.txt" ]]; then
    echo "Target file exists."
else
    echo "Target file was not found."
fi
```

### 7.1 Common File Tests

| Test | Meaning |
|---|---|
| `-f FILE` | File exists and is a regular file. |
| `-d PATH` | Directory exists. |
| `-e PATH` | Path exists. |
| `-r FILE` | File is readable. |
| `-x FILE` | File is executable. |

### 7.2 Validate the Wordlist

```bash
WORDLIST="wordlists/common.txt"

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist not found."
    exit 1
fi
```

`exit 1` terminates the script with a non-zero exit status.

A zero exit status conventionally indicates success.

## 8. Using Loops

Loops allow a script to repeat an operation for multiple values.

### 8.1 Basic For Loop

```bash
#!/usr/bin/env bash

for target in \
    "http://127.0.0.1:8080" \
    "http://127.0.0.1:8081" \
    "http://127.0.0.1:8082"
do
    echo "Processing: $target"
done
```

### 8.2 Reading Targets from a File

Create:

```text
targets/targets.txt
```

Example contents:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
http://127.0.0.1:8082
```

Read the file line by line:

```bash
#!/usr/bin/env bash

while IFS= read -r target || [[ -n "$target" ]]; do
    [[ -z "$target" ]] && continue

    echo "Processing: $target"

done < targets/targets.txt
```

### 8.3 Understanding the Loop

| Component | Purpose |
|---|---|
| `while` | Starts a loop. |
| `IFS=` | Prevents default whitespace splitting. |
| `read -r` | Reads a line without interpreting backslashes. |
| `target` | Stores the current line. |
| `continue` | Skips the current iteration. |
| `done` | Ends the loop. |

The additional `|| [[ -n "$target" ]]` condition allows the final line to be processed even if the file does not end with a newline.

## 9. Using Functions

Functions allow you to group reusable operations.

Example:

```bash
#!/usr/bin/env bash

show_banner() {
    echo "=============================="
    echo "     DIRSEARCH AUTOMATION"
    echo "=============================="
}

show_banner
```

### 9.1 A Target Validation Function

```bash
validate_target() {
    local target="$1"

    if [[ "$target" =~ ^https?:// ]]; then
        return 0
    fi

    return 1
}
```

Usage:

```bash
target="http://127.0.0.1:8080"

if validate_target "$target"; then
    echo "Target format accepted."
else
    echo "Invalid target format."
fi
```

This is a basic scheme check, not complete URL validation.

It does not establish that the server exists or that the target is authorized.

### 9.2 Why Use Functions?

Functions help you:

- Avoid repeating code.
- Separate validation from execution.
- Improve readability.
- Maintain larger scripts.
- Reuse common operations.

## 10. Executing Dirsearch from Bash

The main purpose of this lesson is to execute Dirsearch from a script.

A simple example:

```bash
#!/usr/bin/env bash

TARGET="http://127.0.0.1:8080"
DIRSEARCH="./dirsearch/dirsearch.py"
WORDLIST="./wordlists/common.txt"

python3 "$DIRSEARCH" \
    -u "$TARGET" \
    -w "$WORDLIST" \
    -e php,html,js
```

This script runs Dirsearch against one target.

### 10.1 Understanding the Command

| Argument | Purpose |
|---|---|
| `python3` | Starts the Python interpreter. |
| `$DIRSEARCH` | Points to the Dirsearch script. |
| `-u` | Defines the target URL. |
| `-w` | Defines the wordlist. |
| `-e` | Defines extensions. |

### 10.2 Using an Argument Array

Bash arrays are useful when a command contains several arguments.

```bash
COMMAND=(
    python3
    "$DIRSEARCH"
    -u "$TARGET"
    -w "$WORDLIST"
    -e php,html,js
)

"${COMMAND[@]}"
```

This approach preserves argument boundaries and is safer than constructing a command as one long string.

## 11. Handling Exit Codes

Commands return an exit status.

You can inspect the status using:

```bash
$?
```

Example:

```bash
python3 --version

if [[ $? -eq 0 ]]; then
    echo "Python is available."
else
    echo "Python check failed."
fi
```

A more direct approach is to put the command inside an `if` statement:

```bash
if python3 --version; then
    echo "Python is available."
else
    echo "Python check failed."
fi
```

### 11.1 Why Does This Matter?

A script should not assume every scan succeeds.

Possible problems include:

- Missing files.
- Invalid arguments.
- Connection failures.
- Permission problems.
- Unexpected runtime errors.

A useful automation script records failures instead of silently treating every execution as successful.

Note that a successful process exit does not prove that every target was reachable or that the scan discovered all relevant paths.

## 12. Logging

Logs help you understand what happened during an automated scan.

### 12.1 Redirect Output to a File

```bash
python3 "$DIRSEARCH" \
    -u "$TARGET" \
    -w "$WORDLIST" \
    > scan.log 2>&1
```

Explanation:

| Syntax | Purpose |
|---|---|
| `>` | Redirects standard output. |
| `2>` | Redirects standard error. |
| `2>&1` | Sends standard error to the same destination as standard output. |

### 12.2 Append to a Log

```bash
echo "Scan started" >> scan.log
```

`>>` appends content instead of replacing the existing file.

### 12.3 Display and Save Output

```bash
python3 "$DIRSEARCH" \
    -u "$TARGET" \
    -w "$WORDLIST" \
    2>&1 | tee scan.log
```

`tee` displays output in the terminal while saving it to a file.

When checking the exit status of a command inside a pipeline, remember that the pipeline's status may represent the final command. Bash's `PIPESTATUS` array can be used when the individual command statuses are needed.

## 13. Organizing Reports Automatically

A multi-target workflow should avoid mixing unrelated results.

One practical approach is to create a separate report for each target.

Example structure:

```text
reports/
├── run_20261203_120000/
│   ├── 001_127.0.0.1_8080.json
│   ├── 001_127.0.0.1_8080.log
│   ├── 002_127.0.0.1_8081.json
│   ├── 002_127.0.0.1_8081.log
│   └── 003_127.0.0.1_8082.json
│
└── run_20261203_130000/
```

The example timestamps are illustrative.

### 13.1 Create a Report Directory

```bash
mkdir -p reports
```

### 13.2 Generate a Unique Run Directory

```bash
RUN_DIR="reports/run_$(date +%Y%m%d_%H%M%S)"

mkdir -p "$RUN_DIR"
```

### 13.3 Select an Output Format

Dirsearch supports multiple report formats through `-O` / `--output-formats`.

Example:

```bash
python3 dirsearch.py \
    -u http://127.0.0.1:8080 \
    -w wordlist.txt \
    -O json \
    -o results.json
```

The report format and output path are separate settings.

## 14. Building a Multi-Target Automation Script

Now combine the techniques from this lesson.

The following script:

1. Checks the required files.
2. Creates a unique report directory.
3. Reads targets line by line.
4. Skips blank lines and comments.
5. Performs a basic URL scheme check.
6. Runs Dirsearch separately for each accepted target.
7. Saves a JSON report and execution log.
8. Records the command's exit status.

### 14.1 Create the Script

Create:

```text
scripts/scan.sh
```

Contents:

```bash
#!/usr/bin/env bash

set -u

# Configuration
DIRSEARCH="./dirsearch/dirsearch.py"
WORDLIST="./wordlists/common.txt"
TARGET_FILE="./targets/targets.txt"

# Validate required files
if [[ ! -f "$DIRSEARCH" ]]; then
    echo "Error: Dirsearch script not found."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist not found."
    exit 1
fi

if [[ ! -r "$TARGET_FILE" ]]; then
    echo "Error: Target file is missing or unreadable."
    exit 1
fi

# Create a unique report directory
RUN_DIR="./reports/run_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$RUN_DIR"

echo "Dirsearch multi-target scan"
echo "Reports: $RUN_DIR"

# Counters
target_number=0
success_count=0
failure_count=0
skipped_count=0

# Process targets
while IFS= read -r target || [[ -n "$target" ]]; do

    # Skip blank lines
    [[ -z "$target" ]] && continue

    # Skip comment lines
    [[ "$target" =~ ^[[:space:]]*# ]] && continue

    # Basic URL scheme validation
    if [[ ! "$target" =~ ^https?:// ]]; then
        echo "Skipping invalid target entry: $target"
        ((skipped_count += 1))
        continue
    fi

    ((target_number += 1))

    # Generate a safe report name
    safe_name=$(printf '%s' "$target" |
        sed -E 's#^[A-Za-z][A-Za-z0-9+.-]*://##;
                s#[^A-Za-z0-9._-]#_#g')

    report="$RUN_DIR/$(printf '%03d' "$target_number")_${safe_name}.json"
    log="$RUN_DIR/$(printf '%03d' "$target_number")_${safe_name}.log"

    echo
    echo "[$target_number] Scanning: $target"

    # Build the command as an array
    COMMAND=(
        python3
        "$DIRSEARCH"
        -u "$target"
        -w "$WORDLIST"
        -e php,html,js
        --max-rate 5
        -O json
        -o "$report"
    )

    # Execute and record the result
    if "${COMMAND[@]}" > "$log" 2>&1; then
        echo "Completed: $target"
        ((success_count += 1))
    else
        status=$?
        echo "Failed: $target (exit code: $status)"
        ((failure_count += 1))
    fi

done < "$TARGET_FILE"

# Summary
echo
echo "=============================="
echo "          SUMMARY"
echo "=============================="
echo "Processed: $target_number"
echo "Completed: $success_count"
echo "Failed:    $failure_count"
echo "Skipped:   $skipped_count"
echo "Reports:   $RUN_DIR"
```

### 14.2 Make It Executable

```bash
chmod +x scripts/scan.sh
```

### 14.3 Execute It

From the project root:

```bash
./scripts/scan.sh
```

### 14.4 Important Implementation Notes

- The script runs targets sequentially. It does not launch background jobs.
- `--max-rate 5` sets a request-rate limit for each Dirsearch execution; it is not a guaranteed aggregate limit across unrelated processes.
- The script creates a separate report and log for each accepted target.
- The basic URL check only checks for an HTTP or HTTPS scheme.
- The exit status records whether the Dirsearch process completed successfully according to its own exit behavior. It does not prove that every request succeeded.
- Review the target file before execution. The script does not determine whether a target is authorized.
- Report filenames are sanitized, and the numeric prefix helps distinguish repeated target entries.

This is a starting point for a maintainable automation workflow, not a replacement for assessment planning.

## 15. Improving the Script

Once the basic workflow works, you can extend it.

Possible improvements include:

### 15.1 Command-Line Arguments

Allow the user to specify:

- Target file.
- Wordlist.
- Output directory.
- Extensions.
- Request-rate limit.

Bash positional parameters such as `$1`, `$2`, and `$3` can be used for this purpose.

### 15.2 Configuration Files

Store reusable values in a separate configuration file.

For example:

```bash
WORDLIST="./wordlists/common.txt"
EXTENSIONS="php,html,js"
MAX_RATE=5
```

### 15.3 Better Input Validation

You could add:

- Duplicate target detection.
- URL parsing.
- Explicit scope allowlists.
- Scheme and hostname checks.
- Target grouping.

### 15.4 Summary Reports

You could generate a CSV summary containing:

```text
Target,Status,Report
http://127.0.0.1:8080,Completed,001_report.json
http://127.0.0.1:8081,Failed,002_report.json
```

### 15.5 Controlled Concurrency

Background jobs and tools such as `wait` can run multiple scans concurrently.

However, parallel execution increases total network activity.

Do not add concurrency until you understand the target limits and have a reliable way to control aggregate request volume.

## 16. Common Mistakes

### 16.1 Forgetting the Shebang

Problem:

A script does not specify which interpreter should execute it.

Solution:

```bash
#!/usr/bin/env bash
```

### 16.2 Forgetting Execute Permissions

Problem:

```bash
./scan.sh
```

returns a permission error.

Solution:

```bash
chmod +x scan.sh
```

Alternatively:

```bash
bash scan.sh
```

### 16.3 Not Quoting Variables

Problem:

```bash
python3 $DIRSEARCH -w $WORDLIST
```

Paths containing spaces can be split into multiple arguments.

Solution:

```bash
python3 "$DIRSEARCH" -w "$WORDLIST"
```

### 16.4 Using `eval` to Build Commands

Problem:

```bash
eval "$COMMAND"
```

This can interpret unintended shell syntax and introduce command-injection risks.

Solution:

Use Bash arrays:

```bash
COMMAND=(python3 "$DIRSEARCH" -u "$TARGET")
"${COMMAND[@]}"
```

### 16.5 Overwriting Reports

Problem:

Every target writes to the same report path.

Solution:

Generate unique filenames or separate output directories.

### 16.6 Ignoring Exit Codes

Problem:

A script reports success even when a command fails.

Solution:

Check the command's exit status and record failures.

### 16.7 Scanning Too Aggressively

Problem:

A script launches many scans without controlling request volume.

Solution:

Use conservative rate settings, sequential execution where appropriate, and approved testing limits.

## 17. Practical Lab

All exercises must use local applications or systems you own or have explicit permission to test.

### Lab Environment

Use the following structure:

```text
dirsearch-automation/
├── dirsearch/
│   └── dirsearch.py
├── wordlists/
│   └── common.txt
├── targets/
│   └── targets.txt
├── scripts/
└── reports/
```

Use local test services, for example:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
```

### Exercise 1 — Create a Bash Script

Create:

```text
scripts/hello.sh
```

Print:

```text
DIRSEARCH MASTER ACADEMY
Bash Automation Lab
```

Execute the script.

Questions:

1. What does the shebang do?
2. What does `chmod +x` do?
3. How can you execute a script without changing its permissions?

### Exercise 2 — Create Configuration Variables

Create variables for:

- Dirsearch path.
- Wordlist path.
- Target URL.
- Report directory.

Print their values.

### Exercise 3 — Validate Files

Write a script that checks whether:

```text
dirsearch/dirsearch.py
wordlists/common.txt
targets/targets.txt
```

exist.

If a required file is missing, print an error and terminate.

### Exercise 4 — Process a Target List

Create:

```text
targets/targets.txt
```

Add two local test targets.

Write a `while` loop that prints each target.

Also test the behavior with:

- An empty line.
- A comment line.
- A final line without a newline.

### Exercise 5 — Create a Validation Function

Write a function named:

```bash
validate_target
```

It should accept a URL and check whether it begins with `http://` or `https://`.

Test it with:

```text
http://127.0.0.1:8080
https://example.test
invalid-target
```

Remember that this is only a basic format check.

### Exercise 6 — Run Dirsearch Automatically

Create a script that:

1. Reads a target from a variable.
2. Executes Dirsearch.
3. Uses a wordlist.
4. Selects PHP and HTML extensions.
5. Saves a JSON report.

### Exercise 7 — Build a Multi-Target Script

Implement the complete workflow from Section 14.

Verify that:

- Blank lines are ignored.
- Comment lines are ignored.
- Invalid entries are skipped.
- Each target gets its own report.
- Logs are saved.
- Failures are counted.

### Exercise 8 — Add a Summary

Extend your script to print:

- Number of processed targets.
- Number of completed commands.
- Number of failed commands.
- Number of skipped entries.
- Report directory.

Explain why a summary is useful when a script processes many targets.

## 18. Knowledge Check

### Questions

**1. What is Bash automation?**

A. Using shell scripts to automate command-line tasks.

B. A Dirsearch wordlist format.

C. An HTTP authentication method.

D. A response filtering option.

**2. What does the shebang specify?**

A. The interpreter used to execute the script.

B. The target URL.

C. The report format.

D. The wordlist encoding.

**3. Which command makes a script executable?**

A. `chmod +x`

B. `mkdir -p`

C. `grep -v`

D. `touch -r`

**4. What does `$?` represent?**

A. The exit status of the most recently executed command.

B. The current target URL.

C. The number of wordlist entries.

D. The report filename.

**5. Which loop is useful for reading a file line by line?**

A. `while IFS= read -r`

B. `if [[ -f ]]`

C. `case "$target"`

D. `echo "$target"`

**6. Why should variables be quoted?**

A. To preserve argument boundaries, including paths containing spaces.

B. To increase request rates.

C. To change HTTP methods.

D. To enable recursion.

**7. What is the purpose of a Bash function?**

A. To group reusable commands and logic.

B. To change a server's DNS record.

C. To generate HTTP status codes.

D. To install Python packages.

**8. What does `mkdir -p` do?**

A. Creates directories, including missing parent directories.

B. Deletes a directory.

C. Lists files.

D. Changes file permissions.

**9. Why are Bash arrays useful for building commands?**

A. They preserve individual arguments without requiring unsafe string evaluation.

B. They automatically validate target authorization.

C. They increase server response speed.

D. They replace the Dirsearch wordlist.

**10. Why should multi-target automation record failures?**

A. To identify targets whose commands did not complete successfully.

B. To guarantee that every endpoint is accessible.

C. To bypass rate limits.

D. To avoid validating the target list.

### Answer Key

1. **A** — Bash scripts automate command-line workflows.
2. **A** — The shebang identifies the script interpreter.
3. **A** — `chmod +x` adds executable permission.
4. **A** — `$?` contains the previous command's exit status.
5. **A** — This pattern reads input line by line.
6. **A** — Quoting prevents unwanted word splitting and glob expansion.
7. **A** — Functions organize reusable logic.
8. **A** — `mkdir -p` creates missing directories in the path.
9. **A** — Arrays preserve argument boundaries.
10. **A** — Failure tracking makes automation easier to troubleshoot.

## 19. Key Takeaways

- Bash can automate repetitive Dirsearch tasks.
- Scripts begin with a shebang.
- Variables store reusable configuration values.
- Conditional statements validate input and files.
- Loops process multiple targets.
- Functions organize reusable logic.
- Bash arrays safely represent command arguments.
- Exit codes help identify command failures.
- Logging preserves execution information.
- Separate report files help organize multi-target results.
- Rate control and scope validation remain essential.
- Automation should be tested with local or explicitly authorized targets.

## 20. References

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [ShellCheck — Shell Script Analysis](https://www.shellcheck.net/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>