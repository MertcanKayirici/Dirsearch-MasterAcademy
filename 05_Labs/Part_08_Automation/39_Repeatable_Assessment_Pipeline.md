# Lab 39 — Repeatable Assessment Pipeline

## 1. Lab Overview

In this lab, you will build a repeatable assessment pipeline that combines Dirsearch, Bash automation, and Python-based report processing.

So far, you have learned how to:

- Run individual Dirsearch scans.
- Configure wordlists and extensions.
- Control recursion and response filtering.
- Manage request rates and timeouts.
- Save reports in different formats.
- Automate multiple scans with Bash.
- Process JSON and CSV reports with Python.

This lab brings these skills together.

You will create a workflow that accepts authorized targets, performs controlled content discovery, saves scan reports, processes the results, and generates a consolidated assessment summary.

The objective is not to build an aggressive scanner. It is to create a predictable, documented, and repeatable workflow.

**Difficulty:** Intermediate–Advanced

**Estimated Time:** 150–180 minutes

**Environment:** Linux / WSL Ubuntu

**Main Tools:** Dirsearch, Bash, Python 3

**Output Formats:** JSON, CSV, TXT

### Learning Objectives

By the end of this lab, you should be able to:

- Design a repeatable assessment workflow.
- Separate configuration from execution logic.
- Process multiple authorized targets.
- Create timestamped assessment directories.
- Execute Dirsearch through Bash.
- Control scan parameters centrally.
- Handle failed or interrupted scans.
- Preserve original scan reports.
- Process reports using Python.
- Generate consolidated summaries.
- Maintain assessment logs.
- Compare repeated assessment results.
- Document the pipeline for future use.

### Authorization Requirement

This pipeline must only process targets that you own or have explicit permission to assess.

Before execution:

- Confirm the authorized target list.
- Confirm the allowed paths and ports.
- Confirm the permitted testing window.
- Respect rate limits and assessment restrictions.
- Do not include unrelated public targets.
- Do not scan infrastructure belonging to hosting providers or third parties.

The pipeline must not be used to bypass authorization or scope restrictions.

---

## 2. Understanding a Repeatable Assessment Pipeline

### 2.1 What Is a Repeatable Pipeline?

A repeatable assessment pipeline is a sequence of operations that can be executed consistently using predefined configuration and scripts.

Instead of manually entering commands for every target, you define:

- Target information.
- Wordlist paths.
- Extensions.
- Request limits.
- Output locations.
- Processing rules.
- Reporting requirements.

The same workflow can then be executed again with controlled changes.

### 2.2 Pipeline Architecture

```text
+-----------------------------+
|      Assessment Config      |
+--------------+--------------+
               |
               v
+-----------------------------+
|       Target Validation     |
+--------------+--------------+
               |
               v
+-----------------------------+
|       Bash Controller       |
+--------------+--------------+
               |
               v
+-----------------------------+
|       Dirsearch Scan        |
+--------------+--------------+
               |
               v
+-----------------------------+
|       Raw JSON / CSV        |
+--------------+--------------+
               |
               v
+-----------------------------+
|      Python Processing      |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Normalized Results      |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Summary and Reports     |
+-----------------------------+
```

### 2.3 Main Components

| Component | Responsibility |
|---|---|
| Configuration | Defines targets and scan settings |
| Target validator | Checks target input |
| Bash controller | Coordinates execution |
| Dirsearch | Performs content discovery |
| Raw reports | Preserve original scan output |
| Python processor | Normalizes and analyzes reports |
| Summary generator | Produces readable results |
| Logs | Record execution details |

### 2.4 Why Separate These Components?

Separating responsibilities makes the pipeline easier to maintain.

For example:

- A wordlist can be changed without rewriting the Bash controller.
- Python processing can be improved without changing scan execution.
- A failed target can be investigated without losing successful reports.
- Configuration can be reviewed before the pipeline runs.

---

## 3. Lab Environment

### 3.1 Required Tools

| Tool | Purpose |
|---|---|
| Python 3 | Report processing |
| Dirsearch | Content discovery |
| Bash | Workflow automation |
| JSON | Raw report storage |
| CSV | Processed report storage |
| Linux / WSL | Execution environment |

### 3.2 Verify Installed Tools

```bash
python3 --version
bash --version
```

Verify Dirsearch:

```bash
python3 ~/dirsearch/dirsearch.py -h
```

Check Python modules:

```bash
python3 -c "import json, csv, argparse; print('Python modules available')"
```

### 3.3 Create the Project Workspace

```bash
mkdir -p ~/dirsearch-labs/assessment-pipeline
cd ~/dirsearch-labs/assessment-pipeline
```

Create directories:

```bash
mkdir -p config
mkdir -p targets
mkdir -p scripts
mkdir -p reports/raw
mkdir -p reports/processed
mkdir -p reports/summaries
mkdir -p logs
```

Expected structure:

```text
assessment-pipeline/
├── config/
├── targets/
├── scripts/
├── reports/
│   ├── raw/
│   ├── processed/
│   └── summaries/
└── logs/
```

---

## 4. Define the Assessment Configuration

A repeatable pipeline should not require editing several scripts every time you change a scan.

Configuration files provide a central place for important settings.

### 4.1 Create a Configuration File

Create:

```text
config/settings.env
```

Add:

```bash
# Dirsearch configuration
DIRSEARCH_PATH="$HOME/dirsearch/dirsearch.py"

# Wordlist configuration
WORDLIST="$HOME/dirsearch-labs/assessment-pipeline/wordlists/common.txt"

# Scan configuration
EXTENSIONS="php,html,txt"
THREADS=10
MAX_RATE=5
TIMEOUT=10
RETRIES=1

# Report configuration
OUTPUT_FORMAT="json"
```

These values are conservative starting points for a controlled lab.

The `THREADS` setting should not be interpreted as a direct async concurrency setting in current Dirsearch versions. Current Dirsearch uses an asynchronous runtime by default on supported Python versions; `--sync` selects the legacy synchronous mode.

Do not add `--sync` unless you specifically intend to test that mode.

### 4.2 Create the Wordlist Directory

```bash
mkdir -p wordlists
```

Create:

```text
wordlists/common.txt
```

Example content:

```text
admin
login
dashboard
api
backup
uploads
images
assets
robots.txt
sitemap.xml
```

### 4.3 Understand the Configuration

| Variable | Purpose |
|---|---|
| `DIRSEARCH_PATH` | Location of Dirsearch |
| `WORDLIST` | Wordlist used for scans |
| `EXTENSIONS` | Extensions to test |
| `THREADS` | Dirsearch thread option |
| `MAX_RATE` | Maximum request rate |
| `TIMEOUT` | Connection timeout |
| `RETRIES` | Retry configuration |
| `OUTPUT_FORMAT` | Raw report format |

### 4.4 Keep Configuration Separate

Do not hardcode these settings throughout the scripts.

A central configuration file makes the pipeline easier to update and audit.

---

## 5. Define the Authorized Target List

The pipeline needs a list of targets.

### 5.1 Create a Target File

Create:

```text
targets/authorized.txt
```

For a local lab:

```text
http://127.0.0.1:8000/
```

You may add other local applications or explicitly authorized lab targets.

One target per line.

Example:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8001/
```

Only include targets you are authorized to assess.

### 5.2 Why Use a Separate Target File?

A separate target file provides:

- Easier target management.
- Clearer scope review.
- Reusable assessment configurations.
- Better separation between code and target data.

### 5.3 Review the Target List

```bash
cat targets/authorized.txt
```

Before running the pipeline, manually verify every entry.

Do not treat the existence of a target in this file as proof of authorization.

---

## 6. Create the Target Validation Script

Before starting Dirsearch, validate the target input.

This basic validator checks URL structure and restricts the pipeline to HTTP and HTTPS URLs.

It does not replace authorization review or network-level scope validation.

### 6.1 Create the Script

Create:

```text
scripts/validate_targets.py
```

Add:

```python
import sys
from pathlib import Path
from urllib.parse import urlsplit


def validate_target(target):
    target = target.strip()

    if not target:
        return False

    try:
        parsed = urlsplit(target)

        if parsed.scheme not in {"http", "https"}:
            return False

        if not parsed.hostname:
            return False

        if parsed.username or parsed.password:
            return False

        if parsed.port is not None:
            if not 1 <= parsed.port <= 65535:
                return False

        return True

    except ValueError:
        return False


def main():
    target_file = Path("targets/authorized.txt")

    if not target_file.is_file():
        raise SystemExit("Target file not found.")

    valid_targets = []
    invalid_targets = []

    for line_number, line in enumerate(
        target_file.read_text(encoding="utf-8").splitlines(),
        start=1
    ):
        target = line.strip()

        if not target or target.startswith("#"):
            continue

        if validate_target(target):
            valid_targets.append(target)
        else:
            invalid_targets.append((line_number, target))

    print("Valid targets:", len(valid_targets))
    print("Invalid targets:", len(invalid_targets))

    for line_number, target in invalid_targets:
        print(f"[INVALID] Line {line_number}: {target}")

    if invalid_targets:
        raise SystemExit(1)

    if not valid_targets:
        raise SystemExit("No targets found.")

    print("\nTarget syntax validation completed.")


if __name__ == "__main__":
    main()
```

### 6.2 Execute the Validator

```bash
python3 scripts/validate_targets.py
```

Expected output for a valid local target:

```text
Valid targets: 1
Invalid targets: 0

Target syntax validation completed.
```

### 6.3 Understand the Validation

| Check | Purpose |
|---|---|
| URL scheme | Accepts HTTP and HTTPS |
| Hostname | Requires a hostname |
| Credentials | Rejects embedded username/password |
| Port | Validates the port range |
| Empty entries | Ignores blank lines |
| Comments | Ignores lines beginning with `#` |

This validator does not check whether the target is reachable or authorized.

---

## 7. Build the Bash Controller

The Bash controller coordinates the pipeline.

Its responsibilities include:

1. Loading configuration.
2. Validating input.
3. Creating an assessment directory.
4. Executing Dirsearch.
5. Preserving raw reports.
6. Recording execution status.
7. Continuing or stopping according to the selected error policy.

### 7.1 Create the Controller

Create:

```text
scripts/run_assessment.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

PROJECT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"

CONFIG_FILE="$PROJECT_DIR/config/settings.env"
TARGET_FILE="$PROJECT_DIR/targets/authorized.txt"
VALIDATOR="$PROJECT_DIR/scripts/validate_targets.py"

if [[ ! -f "$CONFIG_FILE" ]]; then
    echo "[ERROR] Configuration file not found."
    exit 1
fi

source "$CONFIG_FILE"

for required_command in python3; do
    if ! command -v "$required_command" >/dev/null 2>&1; then
        echo "[ERROR] Missing command: $required_command"
        exit 1
    fi
done

if [[ ! -f "$DIRSEARCH_PATH" ]]; then
    echo "[ERROR] Dirsearch entry point not found."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "[ERROR] Wordlist not found."
    exit 1
fi

if [[ ! -f "$TARGET_FILE" ]]; then
    echo "[ERROR] Target list not found."
    exit 1
fi

if [[ ! -f "$VALIDATOR" ]]; then
    echo "[ERROR] Target validator not found."
    exit 1
fi

echo "[INFO] Validating targets..."

cd "$PROJECT_DIR"

python3 "$VALIDATOR"

TIMESTAMP="$(date -u +"%Y%m%dT%H%M%SZ")"

RUN_DIR="$PROJECT_DIR/reports/$TIMESTAMP"

RAW_DIR="$RUN_DIR/raw"
LOG_DIR="$RUN_DIR/logs"

mkdir -p "$RAW_DIR" "$LOG_DIR"

PIPELINE_LOG="$LOG_DIR/pipeline.log"

exec > >(tee -a "$PIPELINE_LOG") 2>&1

echo "[INFO] Assessment started: $TIMESTAMP"
echo "[INFO] Output directory: $RUN_DIR"

SCAN_NUMBER=0
FAILED_SCANS=0

while IFS= read -r TARGET || [[ -n "$TARGET" ]]; do

    TARGET="${TARGET#"${TARGET%%[![:space:]]*}"}"
    TARGET="${TARGET%"${TARGET##*[![:space:]]}"}"

    [[ -z "$TARGET" ]] && continue
    [[ "$TARGET" == \#* ]] && continue

    SCAN_NUMBER=$((SCAN_NUMBER + 1))

    SAFE_NAME="target_${SCAN_NUMBER}"

    JSON_REPORT="$RAW_DIR/${SAFE_NAME}.json"
    SCAN_LOG="$LOG_DIR/${SAFE_NAME}.log"

    echo
    echo "======================================"
    echo "[INFO] Starting scan: $SAFE_NAME"
    echo "[INFO] Target: $TARGET"
    echo "======================================"

    COMMAND=(
        python3 "$DIRSEARCH_PATH"
        -u "$TARGET"
        -w "$WORDLIST"
        -e "$EXTENSIONS"
        --max-rate "$MAX_RATE"
        --timeout "$TIMEOUT"
        --retries "$RETRIES"
        -O json
        -o "$JSON_REPORT"
    )

    echo "[INFO] Running Dirsearch..."

    if "${COMMAND[@]}" >"$SCAN_LOG" 2>&1; then

        echo "[SUCCESS] Scan completed: $SAFE_NAME"

    else

        EXIT_CODE=$?

        FAILED_SCANS=$((FAILED_SCANS + 1))

        echo "[ERROR] Scan failed: $SAFE_NAME"
        echo "[ERROR] Exit code: $EXIT_CODE"
        echo "[INFO] Review: $SCAN_LOG"

    fi

done < "$TARGET_FILE"

echo
echo "======================================"
echo "[INFO] Assessment completed."
echo "[INFO] Total targets: $SCAN_NUMBER"
echo "[INFO] Failed scans: $FAILED_SCANS"
echo "[INFO] Reports: $RAW_DIR"
echo "======================================"

if (( FAILED_SCANS > 0 )); then
    exit 1
fi
```

### 7.2 Make the Script Executable

```bash
chmod +x scripts/run_assessment.sh
```

### 7.3 Understand the Bash Features

| Feature | Purpose |
|---|---|
| `set -Eeuo pipefail` | Enables stricter shell error handling |
| `BASH_SOURCE` | Locates the script itself |
| `source` | Loads configuration variables |
| `command -v` | Checks required commands |
| `mkdir -p` | Creates output directories |
| `tee` | Writes logs while displaying output |
| Bash arrays | Safely preserve command arguments |
| `while read` | Processes targets line by line |
| Exit codes | Identify failed scan executions |

### 7.4 Why Use a Bash Array?

The command is assembled as:

```bash
COMMAND=(
    python3 "$DIRSEARCH_PATH"
    -u "$TARGET"
    -w "$WORDLIST"
)
```

Then executed:

```bash
"${COMMAND[@]}"
```

This preserves individual arguments and avoids unsafe string-based command construction.

Do not build a command as one large string and execute it with `eval`.

### 7.5 Important Exit-Code Detail

This script intentionally uses:

```bash
if "${COMMAND[@]}"; then
    ...
else
    EXIT_CODE=$?
fi
```

The failure branch captures the command's exit code immediately.

This is important because subsequent commands can change `$?`.

---

## 8. Execute the Assessment Pipeline

### 8.1 Review the Configuration

```bash
cat config/settings.env
```

### 8.2 Review the Target List

```bash
cat targets/authorized.txt
```

### 8.3 Execute the Pipeline

```bash
./scripts/run_assessment.sh
```

### 8.4 Expected Output

A successful local assessment may produce output similar to:

```text
[INFO] Validating targets...
Valid targets: 1
Invalid targets: 0

[INFO] Assessment started: 20261204T100000Z

[INFO] Starting scan: target_1
[INFO] Target: http://127.0.0.1:8000/

[INFO] Running Dirsearch...
[SUCCESS] Scan completed: target_1

[INFO] Assessment completed.
[INFO] Total targets: 1
[INFO] Failed scans: 0
```

This is illustrative output. Your timestamps, target count, and scan results will differ.

### 8.5 Inspect the Generated Directory

```bash
find reports -maxdepth 4 -type f
```

Expected structure:

```text
reports/
└── 20261204T100000Z/
    ├── raw/
    │   └── target_1.json
    └── logs/
        ├── pipeline.log
        └── target_1.log
```

Each execution creates a separate timestamped directory.

This prevents a new assessment from overwriting previous reports.

---

## 9. Add Python Report Processing

The next stage processes the raw JSON reports.

Use the report inspection and normalization techniques from:

**Lab 38 — Python Result Processing**

### 9.1 Create a Processor for the Pipeline

Create:

```text
scripts/process_assessment.py
```

Add:

```python
import argparse
import csv
import json
import sys

from collections import Counter
from pathlib import Path


def load_json(path):
    try:
        with path.open("r", encoding="utf-8") as file:
            return json.load(file)

    except json.JSONDecodeError as error:
        raise ValueError(
            f"Invalid JSON in {path}: {error}"
        ) from error


def extract_records(data, results_key):
    if isinstance(data, list):
        records = data

    elif isinstance(data, dict):
        records = data.get(results_key)

    else:
        raise ValueError("Unsupported JSON structure.")

    if not isinstance(records, list):
        raise ValueError(
            f"Expected a list under '{results_key}'."
        )

    return records


def normalize_records(
    records,
    url_field,
    status_field,
    size_field
):
    normalized = []
    rejected = 0

    for record in records:

        if not isinstance(record, dict):
            rejected += 1
            continue

        url = record.get(url_field)
        status = record.get(status_field)

        if not isinstance(url, str) or not url.strip():
            rejected += 1
            continue

        try:
            status = int(status)
        except (TypeError, ValueError):
            rejected += 1
            continue

        size = None

        if size_field:
            raw_size = record.get(size_field)

            if raw_size is not None:
                try:
                    size = int(raw_size)
                except (TypeError, ValueError):
                    size = None

        normalized.append({
            "url": url.strip(),
            "status": status,
            "size": size
        })

    return normalized, rejected


def export_json(results, output_path):
    with output_path.open(
        "w",
        encoding="utf-8"
    ) as file:

        json.dump(
            results,
            file,
            indent=4,
            ensure_ascii=False
        )


def export_csv(results, output_path):
    with output_path.open(
        "w",
        encoding="utf-8",
        newline=""
    ) as file:

        writer = csv.DictWriter(
            file,
            fieldnames=["url", "status", "size"]
        )

        writer.writeheader()
        writer.writerows(results)


def generate_summary(
    target_name,
    results,
    rejected,
    summary_path
):
    status_counts = Counter(
        item["status"]
        for item in results
    )

    unique_urls = {
        item["url"]
        for item in results
    }

    lines = [
        "DIRSEARCH ASSESSMENT SUMMARY",
        "============================",
        "",
        f"Target identifier: {target_name}",
        f"Valid records: {len(results)}",
        f"Rejected records: {rejected}",
        f"Unique URLs: {len(unique_urls)}",
        "",
        "HTTP Status Distribution:",
    ]

    for status, count in sorted(status_counts.items()):
        lines.append(f"{status}: {count}")

    lines.extend([
        "",
        "Discovered Resources:",
    ])

    for item in results:
        lines.append(
            f"[{item['status']}] {item['url']}"
        )

    summary_path.write_text(
        "\n".join(lines) + "\n",
        encoding="utf-8"
    )


def main():
    parser = argparse.ArgumentParser(
        description="Process a Dirsearch assessment directory."
    )

    parser.add_argument(
        "--assessment-dir",
        required=True
    )

    parser.add_argument(
        "--results-key",
        required=True
    )

    parser.add_argument(
        "--url-field",
        required=True
    )

    parser.add_argument(
        "--status-field",
        required=True
    )

    parser.add_argument(
        "--size-field"
    )

    args = parser.parse_args()

    assessment_dir = Path(args.assessment_dir)

    raw_dir = assessment_dir / "raw"
    processed_dir = assessment_dir / "processed"
    summary_dir = assessment_dir / "summaries"

    if not raw_dir.is_dir():
        raise SystemExit("Raw report directory not found.")

    processed_dir.mkdir(parents=True, exist_ok=True)
    summary_dir.mkdir(parents=True, exist_ok=True)

    reports = sorted(raw_dir.glob("*.json"))

    if not reports:
        raise SystemExit("No JSON reports found.")

    combined_results = []
    total_rejected = 0

    for report_path in reports:

        print(f"[INFO] Processing {report_path.name}")

        data = load_json(report_path)

        records = extract_records(
            data,
            args.results_key
        )

        normalized, rejected = normalize_records(
            records,
            args.url_field,
            args.status_field,
            args.size_field
        )

        target_name = report_path.stem

        export_json(
            normalized,
            processed_dir / f"{target_name}.json"
        )

        export_csv(
            normalized,
            processed_dir / f"{target_name}.csv"
        )

        generate_summary(
            target_name,
            normalized,
            rejected,
            summary_dir / f"{target_name}.txt"
        )

        combined_results.extend(normalized)
        total_rejected += rejected

    export_json(
        combined_results,
        processed_dir / "combined.json"
    )

    export_csv(
        combined_results,
        processed_dir / "combined.csv"
    )

    generate_summary(
        "ALL_TARGETS",
        combined_results,
        total_rejected,
        summary_dir / "combined-summary.txt"
    )

    print("\n========== PROCESSING SUMMARY ==========")
    print("Reports processed:", len(reports))
    print("Valid records:", len(combined_results))
    print("Rejected records:", total_rejected)
    print("Unique URLs:", len({
        item["url"]
        for item in combined_results
    }))
    print("Output directory:", processed_dir)
    print("Summary directory:", summary_dir)
    print("========================================")


if __name__ == "__main__":
    try:
        main()

    except (ValueError, OSError, csv.Error) as error:
        print(f"[ERROR] {error}", file=sys.stderr)
        raise SystemExit(1)
```

### 9.2 Understand the Processing Workflow

The processor:

1. Locates raw JSON reports.
2. Loads each report.
3. Extracts the configured result collection.
4. Normalizes records.
5. Rejects invalid records.
6. Exports per-target JSON and CSV files.
7. Generates per-target summaries.
8. Combines normalized records.
9. Generates consolidated output.

### 9.3 Important Schema Configuration

The processor requires:

```text
--results-key
--url-field
--status-field
```

You must identify these values by inspecting your actual Dirsearch report.

Do not assume the illustrative `results`, `url`, or `status` names are correct for every version.

---

## 10. Run the Processing Stage

### 10.1 Identify the Latest Assessment

```bash
find reports -maxdepth 1 -mindepth 1 -type d | sort
```

Set the assessment directory:

```bash
ASSESSMENT_DIR="reports/20261204T100000Z"
```

Replace the example timestamp with your actual directory.

### 10.2 Inspect a Raw Report

```bash
python3 -m json.tool "$ASSESSMENT_DIR/raw/target_1.json" | head -n 60
```

Identify:

- Result collection key.
- URL field.
- Status field.
- Optional response-size field.

### 10.3 Execute the Processor

For an illustrative schema:

```bash
python3 scripts/process_assessment.py \
  --assessment-dir "$ASSESSMENT_DIR" \
  --results-key results \
  --url-field url \
  --status-field status \
  --size-field content_length
```

Replace the example field names with your actual report structure.

### 10.4 Inspect Processed Output

```bash
find "$ASSESSMENT_DIR" -maxdepth 3 -type f
```

Expected structure:

```text
reports/<timestamp>/
├── raw/
│   └── target_1.json
├── processed/
│   ├── target_1.json
│   ├── target_1.csv
│   ├── combined.json
│   └── combined.csv
├── summaries/
│   ├── target_1.txt
│   └── combined-summary.txt
└── logs/
    ├── pipeline.log
    └── target_1.log
```

---

## 11. Integrate Processing into the Bash Pipeline

At this point, scanning and processing are separate operations.

The final pipeline should coordinate both.

### 11.1 Add Processing Configuration

Add the following to `config/settings.env`:

```bash
# Report processing configuration
RESULTS_KEY="results"
URL_FIELD="url"
STATUS_FIELD="status"
SIZE_FIELD="content_length"
```

These are illustrative values.

Update them after inspecting your actual Dirsearch JSON output.

### 11.2 Update the Bash Controller

At the end of `scripts/run_assessment.sh`, after the scanning loop, add:

```bash
if (( SCAN_NUMBER > 0 )); then

    echo
    echo "[INFO] Starting Python report processing..."

    PROCESS_COMMAND=(
        python3
        "$PROJECT_DIR/scripts/process_assessment.py"
        --assessment-dir "$RUN_DIR"
        --results-key "$RESULTS_KEY"
        --url-field "$URL_FIELD"
        --status-field "$STATUS_FIELD"
    )

    if [[ -n "${SIZE_FIELD:-}" ]]; then
        PROCESS_COMMAND+=(
            --size-field "$SIZE_FIELD"
        )
    fi

    if "${PROCESS_COMMAND[@]}"; then
        echo "[SUCCESS] Report processing completed."
    else
        echo "[ERROR] Report processing failed."
        exit 1
    fi

else

    echo "[WARNING] No targets were processed."

fi
```

### 11.3 Understand the Integration

The pipeline now follows this sequence:

```text
Target Validation
       |
       v
Create Assessment Directory
       |
       v
Execute Dirsearch
       |
       v
Preserve Raw Reports
       |
       v
Process JSON Reports
       |
       v
Export JSON and CSV
       |
       v
Generate Summaries
       |
       v
Finish Assessment
```

### 11.4 Test the Integrated Pipeline

Run:

```bash
./scripts/run_assessment.sh
```

Verify that the timestamped assessment directory contains:

- Raw Dirsearch reports.
- Per-target processed reports.
- Combined reports.
- Summary files.
- Execution logs.

---

## 12. Compare Repeated Assessments

One important advantage of a repeatable pipeline is the ability to compare assessments over time.

A new scan may reveal:

- Newly discovered paths.
- Previously discovered paths that are no longer present.
- Changed HTTP status codes.
- Changed response sizes.

These differences can help identify application changes.

### 12.1 Create a Comparison Script

Create:

```text
scripts/compare_reports.py
```

Add:

```python
import json
import sys

from pathlib import Path


def load_results(path):
    with path.open("r", encoding="utf-8") as file:
        data = json.load(file)

    if not isinstance(data, list):
        raise ValueError(
            f"Expected a normalized JSON list: {path}"
        )

    return data


def index_results(results):
    indexed = {}

    for item in results:
        url = item.get("url")
        status = item.get("status")

        if not isinstance(url, str):
            continue

        try:
            status = int(status)
        except (TypeError, ValueError):
            continue

        indexed[url] = status

    return indexed


def main():
    if len(sys.argv) != 3:
        raise SystemExit(
            "Usage: python3 compare_reports.py OLD.json NEW.json"
        )

    old_path = Path(sys.argv[1])
    new_path = Path(sys.argv[2])

    if not old_path.is_file() or not new_path.is_file():
        raise SystemExit("One or both reports do not exist.")

    old_results = index_results(
        load_results(old_path)
    )

    new_results = index_results(
        load_results(new_path)
    )

    old_urls = set(old_results)
    new_urls = set(new_results)

    added = new_urls - old_urls
    removed = old_urls - new_urls

    changed_status = {
        url: (old_results[url], new_results[url])
        for url in old_urls & new_urls
        if old_results[url] != new_results[url]
    }

    print("\n========== REPORT COMPARISON ==========")

    print("\nNew resources:")

    for url in sorted(added):
        print(f"[NEW] {url} [{new_results[url]}]")

    print("\nRemoved resources:")

    for url in sorted(removed):
        print(f"[REMOVED] {url} [{old_results[url]}]")

    print("\nChanged status codes:")

    for url, statuses in sorted(changed_status.items()):
        old_status, new_status = statuses

        print(
            f"[CHANGED] {url}: "
            f"{old_status} -> {new_status}"
        )

    print("\n=======================================")


if __name__ == "__main__":
    try:
        main()

    except (OSError, json.JSONDecodeError, ValueError) as error:
        raise SystemExit(f"[ERROR] {error}")
```

### 12.2 Understand the Comparison

| Result | Meaning |
|---|---|
| New | URL exists in the newer report only |
| Removed | URL exists in the older report only |
| Changed | URL exists in both reports but has a different status |

This comparison uses URL strings as identifiers.

It does not compare every response property.

### 12.3 Compare Two Assessments

Example:

```bash
python3 scripts/compare_reports.py \
  reports/OLD_TIMESTAMP/processed/combined.json \
  reports/NEW_TIMESTAMP/processed/combined.json
```

Replace both timestamps with actual assessment directories.

### 12.4 Interpret Differences Carefully

A resource disappearing from a report does not necessarily mean it was deleted.

Possible explanations include:

- Application changes.
- Authentication differences.
- Different scan settings.
- Network failures.
- Rate limiting.
- Temporary server behavior.
- Different wordlists.
- Changed response filtering.

Before drawing conclusions, compare the assessment configurations and execution logs.

---

## 13. Logging and Failure Handling

A reliable pipeline should make failures visible.

### 13.1 Why Logging Matters

Logs help answer:

- Which target was processed?
- When did the scan start?
- Did Dirsearch finish?
- Did report processing succeed?
- Which command failed?
- Where are the generated reports?

### 13.2 Review the Pipeline Log

```bash
cat reports/<TIMESTAMP>/logs/pipeline.log
```

### 13.3 Review an Individual Scan Log

```bash
cat reports/<TIMESTAMP>/logs/target_1.log
```

### 13.4 Common Failure Conditions

| Failure | Possible Cause | Recommended Action |
|---|---|---|
| Target validation failure | Invalid URL syntax | Review the target file |
| Dirsearch entry point missing | Incorrect installation path | Verify `DIRSEARCH_PATH` |
| Wordlist not found | Incorrect path | Verify `WORDLIST` |
| Connection refused | Target service unavailable | Check the local application |
| Timeout | Slow or unreachable target | Review timeout and connectivity |
| Invalid JSON | Incomplete or malformed report | Inspect the raw report |
| Missing result key | Incorrect schema configuration | Inspect the JSON structure |
| Processing failure | Invalid field names or data | Review parser arguments |
| Empty report | No results or scan did not produce output | Review the scan log and target behavior |

### 13.5 Do Not Hide Failures

A failed scan should not be silently treated as a successful assessment.

Preserve its log and report the failure.

The final assessment summary should distinguish:

- Successful scans.
- Failed scans.
- Reports processed.
- Reports that could not be processed.

---

## 14. Pipeline Quality and Repeatability

A repeatable pipeline should produce comparable results.

### 14.1 Keep Settings Consistent

When comparing assessments, keep these settings consistent where possible:

- Target URL.
- Wordlist.
- Extensions.
- HTTP method.
- Headers and authentication.
- Request rate.
- Timeout.
- Recursion settings.
- Response filters.

A change in configuration can change the results.

### 14.2 Record Assessment Metadata

For each run, document:

| Metadata | Example |
|---|---|
| Assessment ID | Timestamp |
| Target | Local test application |
| Tool | Dirsearch |
| Wordlist | `common.txt` |
| Extensions | `php,html,txt` |
| Request limit | Configured maximum rate |
| Start time | UTC timestamp |
| Completion status | Success / Failure |
| Processor version | Local script version |

### 14.3 Preserve Raw and Processed Data

Keep both:

```text
raw/
processed/
```

Raw reports preserve the original Dirsearch output.

Processed reports provide a normalized representation.

Never replace the original report with a transformed file.

### 14.4 Version Your Pipeline

When the pipeline changes, document the changes.

For example:

```text
Pipeline Version: 1.0

Changes:
- Added target validation.
- Added timestamped output directories.
- Added JSON report processing.
- Added CSV export.
- Added consolidated summaries.
```

This makes future comparisons easier.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Hardcoding targets in scripts | Makes scope changes difficult | Use a separate target file |
| Ignoring authorization | Can cause out-of-scope activity | Review target scope before execution |
| Using aggressive settings | Can overload applications | Use controlled request limits |
| Building commands with `eval` | Creates quoting and injection risks | Use Bash arrays |
| Overwriting previous reports | Destroys assessment history | Use timestamped directories |
| Assuming a fixed JSON schema | Breaks processing across versions | Inspect actual reports |
| Ignoring exit codes | Hides failed scans | Record execution status |
| Processing incomplete reports blindly | Can produce misleading output | Validate JSON and records |
| Mixing raw and processed reports | Makes provenance unclear | Keep separate directories |
| Comparing different configurations | Produces misleading differences | Record and compare settings |
| Treating new paths as vulnerabilities | Discovery is not proof of impact | Verify findings manually |
| Ignoring logs | Makes troubleshooting difficult | Preserve per-target logs |
| Using the same output directory | Can overwrite previous results | Generate unique assessment IDs |

---

## 16. Practical Exercises

### Exercise 1 — Environment Preparation

- [ ] Create the project workspace.
- [ ] Verify Python.
- [ ] Verify Bash.
- [ ] Verify Dirsearch.
- [ ] Create the directory structure.
- [ ] Create a test wordlist.

### Exercise 2 — Configuration

- [ ] Create `settings.env`.
- [ ] Configure the Dirsearch path.
- [ ] Configure the wordlist.
- [ ] Configure extensions.
- [ ] Configure request limits.
- [ ] Review the configuration.

### Exercise 3 — Target Validation

- [ ] Create `authorized.txt`.
- [ ] Add a local test target.
- [ ] Run the validator.
- [ ] Test an invalid URL.
- [ ] Test a blank line.
- [ ] Test a comment line.

### Exercise 4 — Bash Automation

- [ ] Create the Bash controller.
- [ ] Load configuration.
- [ ] Validate prerequisites.
- [ ] Create timestamped directories.
- [ ] Execute Dirsearch.
- [ ] Save raw reports.
- [ ] Save per-target logs.
- [ ] Record failed scans.

### Exercise 5 — Python Integration

- [ ] Inspect the generated JSON report.
- [ ] Identify the actual schema.
- [ ] Configure the result collection key.
- [ ] Configure URL and status fields.
- [ ] Normalize records.
- [ ] Export JSON.
- [ ] Export CSV.
- [ ] Generate summaries.

### Exercise 6 — Consolidated Assessment

- [ ] Add multiple authorized local test targets.
- [ ] Execute the pipeline.
- [ ] Process all generated reports.
- [ ] Review combined JSON.
- [ ] Review combined CSV.
- [ ] Review the consolidated summary.

### Exercise 7 — Assessment Comparison

- [ ] Execute the pipeline twice.
- [ ] Preserve both assessment directories.
- [ ] Compare the normalized reports.
- [ ] Identify newly discovered URLs.
- [ ] Identify removed URLs.
- [ ] Identify changed status codes.
- [ ] Explain possible causes.

### Exercise 8 — Failure Handling

- [ ] Test an unavailable local service.
- [ ] Review the scan log.
- [ ] Test an invalid report.
- [ ] Review Python error handling.
- [ ] Confirm failed operations are visible.

---

## 17. Independent Challenge

Build your own reusable Dirsearch assessment pipeline.

The pipeline should be configurable, predictable, and capable of processing multiple authorized targets.

### Required Features

1. Central configuration file.
2. Separate authorized target list.
3. Target syntax validation.
4. Bash-based scan controller.
5. Timestamped assessment directories.
6. Controlled Dirsearch execution.
7. Per-target raw JSON reports.
8. Per-target execution logs.
9. Python report processing.
10. JSON and CSV exports.
11. Consolidated assessment summary.
12. Scan failure tracking.
13. Report validation.
14. Assessment comparison.
15. Execution documentation.

### Optional Features

After completing the required functionality, consider:

- Markdown report generation.
- Configuration snapshots.
- Assessment metadata in JSON.
- Duplicate URL analysis.
- Response-size comparisons.
- Custom keyword classification.
- Configurable status filters.
- A command-line interface for the entire pipeline.
- A dry-run mode that prints planned commands without executing them.
- A test suite for the Python processing functions.

### Expected Project Structure

```text
assessment-pipeline/
├── config/
│   └── settings.env
│
├── targets/
│   └── authorized.txt
│
├── wordlists/
│   └── common.txt
│
├── scripts/
│   ├── validate_targets.py
│   ├── run_assessment.sh
│   ├── process_assessment.py
│   └── compare_reports.py
│
├── reports/
│   └── <ASSESSMENT_ID>/
│       ├── raw/
│       ├── processed/
│       ├── summaries/
│       └── logs/
│
└── README.md
```

### Expected Result

You should have a reusable pipeline that can:

- Validate target input.
- Run controlled Dirsearch scans.
- Preserve original reports.
- Process multiple JSON reports.
- Export normalized data.
- Generate consolidated summaries.
- Compare assessment runs.
- Record failures and execution history.

---

## 18. Knowledge Check

**Q1.** What is a repeatable assessment pipeline?

**Q2.** Why should configuration be separated from execution logic?

**Q3.** What is the purpose of a target validation script?

**Q4.** Does syntactically valid URL input prove that a target is authorized?

**Q5.** Why should targets be stored in a separate file?

**Q6.** What does `set -Eeuo pipefail` do in Bash?

**Q7.** Why are Bash arrays preferable to constructing commands with `eval`?

**Q8.** Why should each assessment have a unique output directory?

**Q9.** What is the difference between a raw report and a processed report?

**Q10.** Why must the JSON schema be inspected before processing?

**Q11.** Why should the Python processor accept configurable field names?

**Q12.** What is the purpose of a consolidated report?

**Q13.** Why should failed scans remain visible in the assessment logs?

**Q14.** What is the purpose of an assessment timestamp?

**Q15.** Why should scan settings remain consistent when comparing assessments?

**Q16.** What does a newly discovered URL indicate?

**Q17.** Does a changed HTTP status code automatically indicate a vulnerability?

**Q18.** Why should raw reports be preserved?

**Q19.** What is the difference between a scan failure and a report-processing failure?

**Q20.** How would you extend this pipeline to support Markdown reporting?

---

## 19. Lab Completion Criteria

This lab is complete when:

- You understand repeatable assessment workflows.
- You can organize pipeline configuration.
- You can maintain a separate authorized target list.
- You can validate target URL syntax.
- You can execute Dirsearch through Bash.
- You can create timestamped assessment directories.
- You can preserve raw reports and logs.
- You can process reports using Python.
- You can export normalized JSON and CSV.
- You can generate consolidated summaries.
- You can compare repeated assessments.
- You can identify and document failed operations.
- You can explain why consistent settings matter.
- You can distinguish discovery results from verified security findings.

**Expected Result:** You can independently build and operate a controlled Dirsearch assessment pipeline that combines Bash automation, Python processing, structured reporting, and repeatable execution.

---

## 20. Cleanup

Review the project:

```bash
find . -maxdepth 4 -type f
```

Check the generated reports:

```bash
find reports -maxdepth 4 -type f
```

Preserve reports that are useful for later comparison.

Remove only temporary data that is no longer needed.

Keep sensitive assessment data in a private location.

---

## 21. Official References

- [Dirsearch — Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Configuration Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/configuration.md)
- [Python — JSON Documentation](https://docs.python.org/3/library/json.html)
- [Python — CSV Documentation](https://docs.python.org/3/library/csv.html)
- [Python — argparse Documentation](https://docs.python.org/3/library/argparse.html)
- [Python — pathlib Documentation](https://docs.python.org/3/library/pathlib.html)
- [Bash — GNU Bash Manual](https://www.gnu.org/software/bash/manual/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>