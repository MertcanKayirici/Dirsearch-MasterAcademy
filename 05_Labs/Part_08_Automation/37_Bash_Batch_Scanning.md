# Lab 37 — Bash Batch Scanning

## 1. Lab Overview

In this lab, you will use Bash to automate Dirsearch scans across multiple authorized web targets.

Instead of executing the same command manually for every target, you will create a repeatable workflow that reads target information from a file and processes each target individually.

The automation will:

- Read multiple targets from a structured input file.
- Validate target labels and URL formats.
- Execute Dirsearch sequentially.
- Apply controlled request settings.
- Generate a separate JSON report for each target.
- Record execution results.
- Handle individual scan failures.
- Preserve a clear assessment structure.

This lab introduces practical Bash scripting for security assessment workflows.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Environment:** Linux / WSL Ubuntu

**Main Tool:** Dirsearch

**Automation Language:** Bash

### Learning Objectives

By the end of this lab, you should be able to:

- Understand Bash automation fundamentals.
- Use loops to process multiple targets.
- Read structured input files.
- Validate basic target information.
- Execute external commands from Bash.
- Pass arguments safely using Bash arrays.
- Generate separate reports for multiple targets.
- Handle command failures.
- Record scan execution information.
- Build a repeatable batch-scanning workflow.

### Authorization Requirement

This lab must only be performed against web applications that you own or are explicitly authorized to assess.

The target file acts as an operational input list. It does not independently establish authorization.

Before adding a target, confirm that:

- You have permission to assess it.
- The target is within the approved scope.
- Automated content discovery is permitted.
- Your request rate follows the applicable rules.

Do not use this script against arbitrary public websites, unrelated IP ranges, or third-party infrastructure.

---

## 2. Understanding Batch Scanning

### 2.1 What Is Batch Scanning?

Batch scanning means executing the same assessment operation against multiple targets through an automated workflow.

Without automation, you might execute:

```bash
python3 dirsearch.py -u https://target-one.example/
python3 dirsearch.py -u https://target-two.example/
python3 dirsearch.py -u https://target-three.example/
```

Each command must be entered and monitored separately.

A Bash script can process a list of targets automatically.

Conceptually:

```text
Target List
    |
    v
Read First Target
    |
    v
Run Dirsearch
    |
    v
Save Report
    |
    v
Read Next Target
    |
    v
Run Dirsearch
    |
    v
Save Report
    |
    v
Finish
```

The important difference is that the workflow becomes repeatable.

### 2.2 Why Automate Dirsearch?

Batch automation is useful when:

- Several authorized applications require similar assessments.
- The same wordlist must be reused.
- Reports need consistent naming.
- Assessment commands should follow the same configuration.
- Results must be collected in one workspace.
- Manual repetition would introduce unnecessary errors.

Automation does not replace analysis.

Every discovered resource still needs to be interpreted and verified.

### 2.3 Sequential vs. Parallel Scanning

There are two common execution strategies.

| Strategy | Description | Characteristics |
|---|---|---|
| Sequential | Complete one target before starting the next | Easier to control and debug |
| Parallel | Scan multiple targets simultaneously | Higher combined request volume and complexity |

This lab uses sequential execution.

Why?

If three targets are scanned simultaneously, the combined request volume can increase significantly.

Sequential execution makes it easier to:

- Control request volume.
- Identify which target caused an error.
- Separate reports.
- Monitor execution.
- Respect target-specific restrictions.

Parallel execution is intentionally outside the scope of this exercise.

---

## 3. Lab Environment

### 3.1 Required Tools

| Tool | Purpose |
|---|---|
| Bash | Automation |
| Python 3 | Running Dirsearch |
| Dirsearch | Content discovery |
| Linux / WSL Ubuntu | Execution environment |
| curl | Manual HTTP verification |
| Text editor | Creating scripts and target files |

### 3.2 Verify Bash

```bash
bash --version
```

### 3.3 Verify Python

```bash
python3 --version
```

### 3.4 Verify Dirsearch

Navigate to your Dirsearch directory:

```bash
cd ~/dirsearch
```

Run:

```bash
python3 dirsearch.py -h
```

If Dirsearch is not installed, complete:

**Lab 02 — Dirsearch Installation**

### 3.5 Create the Workspace

```bash
mkdir -p ~/dirsearch-labs/bash-batch
cd ~/dirsearch-labs/bash-batch
```

Create the required directories:

```bash
mkdir -p targets wordlists scripts reports logs
```

Your initial structure should look like this:

```text
bash-batch/
├── targets/
├── wordlists/
├── scripts/
├── reports/
└── logs/
```

---

## 4. Prepare Authorized Targets

The script needs a structured list of targets.

### 4.1 Create the Target File

Create:

```text
targets/authorized-targets.txt
```

Use the following format:

```text
# label|target_url

lab_one|http://127.0.0.1:8000/
lab_two|http://127.0.0.1:8001/
lab_three|http://127.0.0.1:8002/
```

These addresses are illustrative local lab targets.

Replace them only with systems that you are authorized to assess.

### 4.2 Understand the Format

Each line contains two fields:

```text
label|target_url
```

Example:

```text
lab_one|http://127.0.0.1:8000/
```

| Field | Description |
|---|---|
| `lab_one` | Unique target label |
| `http://127.0.0.1:8000/` | Target URL |
| `\|` | Field separator |

The label will be used when generating the report filename.

### 4.3 Why Use Labels?

Labels make report organization easier.

For example:

```text
reports/
├── lab_one.json
├── lab_two.json
└── lab_three.json
```

Without labels, it can become difficult to identify which report belongs to which target.

### 4.4 Verify the Target File

Display its contents:

```bash
cat targets/authorized-targets.txt
```

Count non-comment, non-empty entries:

```bash
grep -Ev '^[[:space:]]*(#|$)' \
  targets/authorized-targets.txt | wc -l
```

This provides a quick estimate of the number of configured targets.

It does not validate authorization or connectivity.

---

## 5. Prepare a Wordlist

All targets will initially use the same wordlist.

### 5.1 Create a Custom Wordlist

Create:

```text
wordlists/common.txt
```

Example:

```text
admin
api
assets
backup
config
dashboard
docs
images
login
robots.txt
uploads
```

### 5.2 Understand Shared Wordlists

Using one wordlist across multiple targets provides consistency.

However, not every application has the same structure.

A PHP application, an API service, and a static website may require different discovery candidates.

For this initial exercise, use one small wordlist.

Later, you can extend the automation to select wordlists based on target metadata.

### 5.3 Verify the Wordlist

```bash
wc -l wordlists/common.txt
```

Display its contents:

```bash
cat wordlists/common.txt
```

---

## 6. Understand Bash Fundamentals

Before creating the automation script, review the Bash features you will use.

### 6.1 Variables

Variables store reusable values.

```bash
TARGET="http://127.0.0.1:8000/"

echo "$TARGET"
```

The `$` symbol expands the variable's value.

### 6.2 Command Substitution

Command substitution captures the output of a command.

```bash
TARGET_COUNT=$(wc -l < wordlists/common.txt)
```

Display it:

```bash
echo "$TARGET_COUNT"
```

### 6.3 Conditional Statements

Bash supports conditional execution.

```bash
if [ -f "wordlists/common.txt" ]; then
    echo "Wordlist found"
else
    echo "Wordlist not found"
fi
```

The `-f` test checks whether a regular file exists.

### 6.4 Loops

A `while` loop can process input line by line.

```bash
while read -r line; do
    echo "$line"
done < targets/authorized-targets.txt
```

The `-r` option prevents backslashes from being interpreted as escape characters.

### 6.5 Arrays

Bash arrays are useful when passing command-line arguments.

```bash
OPTIONS=(
    "-u"
    "http://127.0.0.1:8000/"
    "-w"
    "wordlists/common.txt"
)
```

Execute:

```bash
printf '%s\n' "${OPTIONS[@]}"
```

Using arrays is safer than constructing one long command string and evaluating it.

### 6.6 Exit Codes

Commands return exit codes.

Conventionally:

| Exit Code | Meaning |
|---|---|
| `0` | Successful execution |
| Non-zero | Error or unsuccessful execution |

Inspect the previous command's exit code:

```bash
echo "$?"
```

This is useful for determining whether Dirsearch completed successfully.

---

## 7. Create a Basic Batch Script

Start with a simple script before adding validation and reporting.

### 7.1 Create the Script

Create:

```text
scripts/basic-batch.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET_FILE="targets/authorized-targets.txt"
WORDLIST="wordlists/common.txt"
DIRSEARCH="$HOME/dirsearch/dirsearch.py"

while IFS='|' read -r label url; do

    # Skip empty lines and comments
    [[ -z "$label" || "$label" =~ ^[[:space:]]*# ]] && continue

    echo "================================"
    echo "Target: $label"
    echo "URL: $url"
    echo "================================"

    python3 "$DIRSEARCH" \
        -u "$url" \
        -w "$WORDLIST"

done < "$TARGET_FILE"
```

### 7.2 Understand the Script

| Component | Purpose |
|---|---|
| `TARGET_FILE` | Input target list |
| `WORDLIST` | Shared discovery wordlist |
| `DIRSEARCH` | Dirsearch script location |
| `while` | Processes input lines |
| `IFS='|'` | Splits fields using `\|` |
| `read -r` | Reads each line |
| `continue` | Skips empty lines and comments |
| `python3` | Executes Dirsearch |
| `done < "$TARGET_FILE"` | Supplies the target file as loop input |

### 7.3 Make the Script Executable

```bash
chmod +x scripts/basic-batch.sh
```

### 7.4 Run It

```bash
./scripts/basic-batch.sh
```

This first version is intentionally simple.

It does not yet include:

- Input validation.
- Separate report files.
- Execution logs.
- Error handling.
- Authorization confirmation.

You will add these features in the next steps.

---

## 8. Validate Target Input

A reliable automation script should reject malformed input.

### 8.1 Why Validate Input?

Consider this entry:

```text
lab_one|not-a-valid-url
```

Passing malformed input directly to Dirsearch can produce unnecessary errors.

Target labels should also be restricted because they will be used in filenames.

### 8.2 Validate the Label

A simple Bash regular expression:

```bash
if [[ "$label" =~ ^[A-Za-z0-9_-]+$ ]]; then
    echo "Valid label"
else
    echo "Invalid label"
fi
```

This permits:

- Letters.
- Numbers.
- Underscores.
- Hyphens.

It rejects path separators and other unexpected characters.

### 8.3 Validate the URL Format

```bash
if [[ "$url" =~ ^https?://[^/]+(/.*)?$ ]]; then
    echo "Valid URL format"
else
    echo "Invalid URL format"
fi
```

This is a basic format check, not a complete URL parser.

It does not establish that the target exists or that you are authorized to scan it.

### 8.4 Validate Both Fields

The complete validation section will be integrated into the final script.

The script should skip malformed entries rather than passing them to Dirsearch.

---

## 9. Generate Separate Reports

Each target should have its own report.

### 9.1 Why Separate Reports?

Suppose you scan three applications.

A single combined report can make it difficult to identify:

- Which application returned a resource.
- Which target experienced an error.
- Which results require manual verification.

Separate reports simplify analysis.

### 9.2 Use JSON Output

Dirsearch supports JSON output through:

```bash
-O json
```

The output filename is specified using:

```bash
-o report.json
```

Example:

```bash
python3 "$DIRSEARCH" \
    -u "$url" \
    -w "$WORDLIST" \
    -O json \
    -o "reports/lab_one.json"
```

### 9.3 Expected Report Structure

```text
reports/
├── lab_one.json
├── lab_two.json
└── lab_three.json
```

The actual report contents depend on the Dirsearch version and the target responses.

Inspect the generated JSON instead of assuming a fixed schema.

---

## 10. Add Controlled Request Settings

Automated workflows should not generate unnecessary request volume.

### 10.1 Maximum Request Rate

Dirsearch supports:

```bash
--max-rate 3
```

This example limits the configured scan to a low request rate.

The exact appropriate rate depends on the authorized environment and its instructions.

### 10.2 Timeout

Use:

```bash
--timeout 10
```

This configures the connection timeout option.

Do not treat it as a guaranteed maximum duration for the entire scan.

### 10.3 Retry Handling

Use:

```bash
--retries 1
```

This configures a limited retry count for supported request failures.

Retries should not be increased automatically whenever a target is slow.

### 10.4 Why Use Conservative Defaults?

A batch workflow can repeat its settings across multiple targets.

An unnecessarily aggressive configuration can multiply request volume.

Start conservatively, observe the results, and follow the target's restrictions.

### 10.5 Example Command

```bash
python3 "$DIRSEARCH" \
    -u "$url" \
    -w "$WORDLIST" \
    --max-rate 3 \
    --timeout 10 \
    --retries 1
```

---

## 11. Build the Complete Batch Scanning Script

Now combine the previous concepts into one practical script.

### 11.1 Create the Final Script

Create:

```text
scripts/batch-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

set -uo pipefail

# ----------------------------------------
# Configuration
# ----------------------------------------

BASE_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"

TARGET_FILE="$BASE_DIR/targets/authorized-targets.txt"
WORDLIST="$BASE_DIR/wordlists/common.txt"

DIRSEARCH="$HOME/dirsearch/dirsearch.py"

RUN_ID="$(date +%Y%m%d_%H%M%S)"

REPORT_DIR="$BASE_DIR/reports/run_$RUN_ID"
LOG_DIR="$BASE_DIR/logs"

LOG_FILE="$LOG_DIR/batch_$RUN_ID.log"

# ----------------------------------------
# Create output directories
# ----------------------------------------

mkdir -p "$REPORT_DIR" "$LOG_DIR"

# ----------------------------------------
# Validate required files
# ----------------------------------------

if [[ ! -f "$TARGET_FILE" ]]; then
    echo "[ERROR] Target file not found."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "[ERROR] Wordlist not found."
    exit 1
fi

if [[ ! -f "$DIRSEARCH" ]]; then
    echo "[ERROR] Dirsearch installation not found."
    exit 1
fi

if ! command -v python3 >/dev/null 2>&1; then
    echo "[ERROR] Python 3 is not available."
    exit 1
fi

# ----------------------------------------
# Authorization confirmation
# ----------------------------------------

echo "========================================"
echo "       DIRSEARCH BATCH SCANNER"
echo "========================================"

echo "Target file: $TARGET_FILE"
echo "Wordlist:    $WORDLIST"
echo "Reports:     $REPORT_DIR"

echo
echo "Confirm that every target is authorized."
echo "The script will process targets sequentially."
echo

read -r -p "Continue? (yes/no): " confirmation

if [[ "$confirmation" != "yes" ]]; then
    echo "[INFO] Scan cancelled."
    exit 0
fi

# ----------------------------------------
# Scan statistics
# ----------------------------------------

TOTAL=0
SUCCESS=0
FAILED=0
SKIPPED=0

# ----------------------------------------
# Process targets
# ----------------------------------------

while IFS='|' read -r label url || [[ -n "${label:-}" ]]; do

    # Remove a possible Windows carriage return.
    label="${label%$'\r'}"
    url="${url%$'\r'}"

    # Skip empty lines and comments.
    [[ -z "${label//[[:space:]]/}" ]] && continue
    [[ "$label" =~ ^[[:space:]]*# ]] && continue

    TOTAL=$((TOTAL + 1))

    echo
    echo "----------------------------------------"
    echo "[TARGET] $label"
    echo "[URL]    $url"
    echo "----------------------------------------"

    # Validate label.
    if [[ ! "$label" =~ ^[A-Za-z0-9_-]+$ ]]; then
        echo "[SKIPPED] Invalid target label."
        SKIPPED=$((SKIPPED + 1))
        continue
    fi

    # Validate basic URL format.
    if [[ ! "$url" =~ ^https?://[^/]+(/.*)?$ ]]; then
        echo "[SKIPPED] Invalid URL format."
        SKIPPED=$((SKIPPED + 1))
        continue
    fi

    REPORT_FILE="$REPORT_DIR/$label.json"

    # Build Dirsearch arguments safely.
    DIRSEARCH_ARGS=(
        -u "$url"
        -w "$WORDLIST"
        -O json
        -o "$REPORT_FILE"
        --max-rate 3
        --timeout 10
        --retries 1
    )

    echo "[$(date '+%F %T')] START $label" >> "$LOG_FILE"

    if python3 "$DIRSEARCH" "${DIRSEARCH_ARGS[@]}"; then

        echo "[SUCCESS] $label"
        SUCCESS=$((SUCCESS + 1))

        echo "[$(date '+%F %T')] SUCCESS $label" >> "$LOG_FILE"

    else

        echo "[FAILED] $label"
        FAILED=$((FAILED + 1))

        echo "[$(date '+%F %T')] FAILED $label" >> "$LOG_FILE"

    fi

done < "$TARGET_FILE"

# ----------------------------------------
# Final summary
# ----------------------------------------

echo
echo "========================================"
echo "             SCAN SUMMARY"
echo "========================================"

echo "Processed entries: $TOTAL"
echo "Successful:        $SUCCESS"
echo "Failed:            $FAILED"
echo "Skipped:           $SKIPPED"

echo
echo "Reports: $REPORT_DIR"
echo "Log:     $LOG_FILE"

echo "========================================"
```

### 11.2 Understand the Script Structure

| Component | Responsibility |
|---|---|
| `set -uo pipefail` | Enables safer Bash execution behavior |
| `BASE_DIR` | Resolves the project workspace |
| `RUN_ID` | Creates a unique run identifier |
| `REPORT_DIR` | Stores reports for this execution |
| `LOG_FILE` | Records execution events |
| File checks | Verify required inputs |
| Confirmation | Requires explicit user approval |
| Validation | Rejects malformed labels and URLs |
| `DIRSEARCH_ARGS` | Stores arguments safely |
| `while` loop | Processes targets sequentially |
| `if` execution | Records individual scan outcomes |
| Statistics | Summarizes the run |

### 11.3 Why Use `set -uo pipefail`?

The script uses:

```bash
set -uo pipefail
```

This enables:

- `-u`: Treat unset variables as errors.
- `-o pipefail`: Propagate failures from commands in pipelines.

It intentionally does not use `set -e`.

Why?

A failed scan should not necessarily terminate the entire batch. The script should record the failure and continue with the next authorized target.

### 11.4 Why Use Bash Arrays?

The script builds arguments using:

```bash
DIRSEARCH_ARGS=(
    -u "$url"
    -w "$WORDLIST"
    -O json
    -o "$REPORT_FILE"
)
```

Then executes:

```bash
python3 "$DIRSEARCH" "${DIRSEARCH_ARGS[@]}"
```

This preserves argument boundaries.

Avoid constructing a command as one string and executing it with `eval`.

### 11.5 Why Use a Run Identifier?

The script creates a directory using:

```bash
RUN_ID="$(date +%Y%m%d_%H%M%S)"
```

Each execution receives a separate report directory.

Example:

```text
reports/
├── run_20261204_130000/
│   ├── lab_one.json
│   ├── lab_two.json
│   └── lab_three.json
└── run_20261204_143000/
    ├── lab_one.json
    └── lab_two.json
```

This helps preserve previous assessment results.

### 11.6 Make the Script Executable

```bash
chmod +x scripts/batch-scan.sh
```

### 11.7 Execute the Script

```bash
./scripts/batch-scan.sh
```

Review the confirmation prompt carefully.

Only continue when every listed target is within your authorized scope.

---

## 12. Understand Execution Logs

The script records basic execution events.

Example:

```text
[2026-12-04 13:00:00] START lab_one
[2026-12-04 13:00:15] SUCCESS lab_one
[2026-12-04 13:00:16] START lab_two
[2026-12-04 13:00:25] FAILED lab_two
```

### 12.1 Why Logs Matter

Logs help answer:

- Which targets were processed?
- When did a scan start?
- Which scans completed?
- Which scans failed?
- Which execution should be investigated?

### 12.2 Inspect the Latest Log

```bash
ls -lt logs/
```

Read a log:

```bash
cat logs/batch_RUN_ID.log
```

Replace `RUN_ID` with the actual filename.

### 12.3 Distinguish Execution Success from Assessment Success

A successful process exit does not mean that:

- Every resource was discovered.
- Every HTTP response was valid.
- The target was completely enumerated.
- No vulnerabilities exist.

It means the command completed without reporting a process-level failure.

You must still interpret the generated report.

---

## 13. Test the Automation Safely

Do not immediately run the script against unrelated external targets.

First, use local applications that you control.

### 13.1 Prepare Local Test Services

If you already have a local training application, use its assigned local URL.

For a simple HTTP test environment, you can start Python's built-in HTTP server in a dedicated directory:

```bash
mkdir -p ~/dirsearch-labs/bash-batch/local-one
cd ~/dirsearch-labs/bash-batch/local-one
```

Create a test page:

```bash
echo '<h1>Local Lab One</h1>' > index.html
```

Start the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal.

Create another local test directory:

```bash
mkdir -p ~/dirsearch-labs/bash-batch/local-two
cd ~/dirsearch-labs/bash-batch/local-two
```

Create another page:

```bash
echo '<h1>Local Lab Two</h1>' > index.html
```

Start the second server:

```bash
python3 -m http.server 8001 --bind 127.0.0.1
```

Both servers should remain running during the test.

### 13.2 Verify Both Services

In your main terminal:

```bash
curl -i http://127.0.0.1:8000/
```

Then:

```bash
curl -i http://127.0.0.1:8001/
```

Confirm that both services respond.

### 13.3 Update the Target File

Use:

```text
lab_one|http://127.0.0.1:8000/
lab_two|http://127.0.0.1:8001/
```

These are locally controlled test services.

### 13.4 Run the Script

```bash
./scripts/batch-scan.sh
```

Review:

- Target processing order.
- Individual scan output.
- Generated JSON reports.
- Execution log.
- Final statistics.

### 13.5 Verify the Reports

```bash
find reports -type f -name '*.json'
```

Inspect a report:

```bash
python3 -m json.tool reports/run_RUN_ID/lab_one.json
```

Replace `RUN_ID` with the generated directory identifier.

---

## 14. Improve the Workflow

The current script provides a foundation for more advanced automation.

Consider the following improvements.

### 14.1 Per-Target Wordlists

Instead of using one shared wordlist, allow each target to specify its own wordlist.

Possible input format:

```text
label|url|wordlist
```

Example:

```text
php_lab|http://127.0.0.1:8000/|wordlists/php.txt
api_lab|http://127.0.0.1:8001/|wordlists/api.txt
```

The script would then select the appropriate wordlist for each target.

### 14.2 Per-Target Extensions

You could extend the input format:

```text
label|url|wordlist|extensions
```

Example:

```text
php_lab|http://127.0.0.1:8000/|wordlists/php.txt|php,html,txt
```

This allows application-specific scan configuration.

### 14.3 Add a Dry-Run Mode

A dry-run mode displays the commands that would be executed without starting the scans.

This is useful for checking:

- Target URLs.
- Selected wordlists.
- Output filenames.
- Request settings.

A dry run is particularly valuable before processing a larger authorized target list.

### 14.4 Add Target-Level Configuration

A more advanced format could include:

- Target label.
- URL.
- Wordlist.
- Extensions.
- Maximum request rate.
- Authentication requirements.
- Output format.

Avoid adding complexity before the basic workflow is reliable.

### 14.5 Add Report Summaries

A future script could process generated JSON reports and produce:

- Total report count.
- Number of discovered paths.
- HTTP status distribution.
- Resources requiring manual verification.
- Failed target count.

The report parser must inspect the actual JSON schema rather than assume that all Dirsearch versions use identical fields.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Scanning targets without authorization | Violates assessment scope | Use explicitly authorized targets |
| Incorrect target-file format | Fields may be parsed incorrectly | Use `label\|url` consistently |
| Missing wordlist | Dirsearch cannot perform the intended scan | Validate required files |
| Incorrect Dirsearch path | Python cannot locate the script | Verify the installation path |
| Missing executable permission | The script cannot be executed directly | Use `chmod +x` |
| Unquoted variables | Spaces and special characters can break arguments | Quote variable expansions |
| Using `eval` | Can introduce command injection risks | Use Bash arrays |
| No input validation | Malformed entries reach Dirsearch | Validate labels and URLs |
| One report for every target | Results become difficult to separate | Generate individual reports |
| No execution logging | Failures become difficult to investigate | Record start and completion events |
| Using aggressive settings | Creates unnecessary request volume | Apply conservative limits |
| Running targets in parallel | Combined traffic can increase | Use sequential execution |
| Stopping after one failure | Remaining targets are not processed | Handle failures per target |
| Assuming successful execution means complete discovery | Process status does not prove assessment completeness | Review reports manually |
| Overwriting old reports | Previous assessment data may be lost | Use unique run directories |

---

## 16. Practical Exercises

### Exercise 1 — Bash Fundamentals

- [ ] Check the Bash version.
- [ ] Create a variable.
- [ ] Print the variable.
- [ ] Use command substitution.
- [ ] Write an `if` statement.
- [ ] Write a `while` loop.
- [ ] Create a Bash array.
- [ ] Inspect a command's exit code.

### Exercise 2 — Target Input

- [ ] Create `authorized-targets.txt`.
- [ ] Add three locally controlled test targets.
- [ ] Use the `label|url` format.
- [ ] Add a comment.
- [ ] Add an empty line.
- [ ] Count target entries.
- [ ] Verify the input manually.

### Exercise 3 — Basic Batch Scanning

- [ ] Create `basic-batch.sh`.
- [ ] Read targets line by line.
- [ ] Execute Dirsearch for each target.
- [ ] Skip comments.
- [ ] Skip empty lines.
- [ ] Execute the script.
- [ ] Observe processing order.

### Exercise 4 — Input Validation

- [ ] Validate target labels.
- [ ] Validate basic URL format.
- [ ] Add an invalid label.
- [ ] Add an invalid URL.
- [ ] Confirm that malformed entries are skipped.
- [ ] Confirm that valid entries are processed.

### Exercise 5 — Individual Reports

- [ ] Configure JSON output.
- [ ] Generate a separate report for every target.
- [ ] Use unique run directories.
- [ ] Inspect generated JSON.
- [ ] Confirm that report filenames match target labels.

### Exercise 6 — Execution Logging

- [ ] Create a log directory.
- [ ] Record scan start events.
- [ ] Record successful scans.
- [ ] Record failed scans.
- [ ] Inspect the log.
- [ ] Compare the log with the reports.

### Exercise 7 — Complete Automation

- [ ] Create `batch-scan.sh`.
- [ ] Add required-file validation.
- [ ] Add authorization confirmation.
- [ ] Add target validation.
- [ ] Add conservative request settings.
- [ ] Add separate JSON reports.
- [ ] Add execution logging.
- [ ] Add final statistics.
- [ ] Test against local services.

---

## 17. Independent Challenge

Build your own Bash-based Dirsearch batch scanning tool.

Do not simply copy the final script. Recreate the workflow and understand each component.

### Requirements

Your automation must:

1. Read multiple targets from a file.
2. Support unique target labels.
3. Validate basic input formatting.
4. Skip comments and empty lines.
5. Verify that required files exist.
6. Ask for explicit confirmation before scanning.
7. Execute Dirsearch sequentially.
8. Use a controlled request rate.
9. Generate a separate JSON report per target.
10. Record execution events.
11. Continue after an individual target failure.
12. Display a final execution summary.

### Optional Improvements

If you finish the required functionality, consider adding:

- Per-target wordlists.
- Per-target extensions.
- Dry-run mode.
- Configurable request rates.
- CSV report generation.
- Automated report summaries.
- A configurable Dirsearch installation path.

### Expected Project Structure

```text
bash-batch/
├── targets/
│   └── authorized-targets.txt
│
├── wordlists/
│   └── common.txt
│
├── scripts/
│   ├── basic-batch.sh
│   └── batch-scan.sh
│
├── reports/
│   └── run_TIMESTAMP/
│       ├── lab_one.json
│       └── lab_two.json
│
└── logs/
    └── batch_TIMESTAMP.log
```

### Expected Result

You should have a working Bash automation script that processes multiple authorized targets sequentially and produces organized, independent reports.

---

## 18. Knowledge Check

**Q1.** What is batch scanning?

**Q2.** Why is automation useful when assessing multiple targets?

**Q3.** What is the difference between sequential and parallel execution?

**Q4.** Why does this lab use sequential scanning?

**Q5.** What does `IFS` control in Bash?

**Q6.** Why is `read -r` useful?

**Q7.** What does `continue` do inside a loop?

**Q8.** What is the purpose of a Bash array?

**Q9.** Why should command arguments be passed through arrays instead of `eval`?

**Q10.** What does an exit code of `0` normally indicate?

**Q11.** Why should target labels be validated?

**Q12.** Why is URL format validation useful?

**Q13.** What is the purpose of `--max-rate`?

**Q14.** Why should batch scans use conservative request settings?

**Q15.** Why should each target receive its own report?

**Q16.** What is the purpose of a run identifier?

**Q17.** Why does the final script avoid `set -e`?

**Q18.** What is the purpose of execution logs?

**Q19.** Does a successful Dirsearch process prove that every resource was discovered?

**Q20.** Why should the generated JSON schema be inspected?

**Q21.** What is a dry-run mode?

**Q22.** Why should an automation script ask for confirmation?

**Q23.** Why does a target list not independently establish authorization?

**Q24.** What cleanup steps should be performed after testing?

---

## 19. Lab Completion Criteria

This lab is complete when:

- You understand Bash automation fundamentals.
- You can read structured target files.
- You can process input using loops.
- You can validate labels and URL formats.
- You can execute Dirsearch through Bash.
- You understand Bash arrays.
- You can apply controlled request settings.
- You can process multiple targets sequentially.
- You can generate separate JSON reports.
- You can record execution events.
- You can handle individual scan failures.
- You can display final execution statistics.
- You can test the workflow against local applications.
- You understand the importance of authorization and scope.

**Expected Result:** You can build and execute a repeatable Bash-based Dirsearch batch-scanning workflow for multiple authorized targets.

---

## 20. Cleanup

Stop the local HTTP test servers using:

```text
CTRL + C
```

Check whether the servers are still running:

```bash
ss -ltnp
```

Review your generated reports:

```bash
find reports -type f
```

Review your logs:

```bash
find logs -type f
```

Preserve useful assessment reports and remove temporary test data only when it is no longer needed.

Do not leave unnecessary local test services running.

---

## 21. Official References

- [Dirsearch — Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [GNU Bash — Official Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [Bash Reference Manual — Shell Parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html)
- [Bash Reference Manual — Conditional Constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)
- [Bash Reference Manual — Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>