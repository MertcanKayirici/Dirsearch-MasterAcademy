

# Quiz 06 — Answer Key
## Part 06: Real World and Automation

**Academy:** Dirsearch Master Academy  
**Quiz:** Quiz 06 — Real World and Automation  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points

---

## 1. Answer Summary

| Question | Correct Answer | Points |
|---|---|---:|
| 01 | B | 5 |
| 02 | A | 5 |
| 03 | B | 5 |
| 04 | A | 5 |
| 05 | A | 5 |
| 06 | A | 5 |
| 07 | A | 5 |
| 08 | A | 5 |
| 09 | A | 5 |
| 10 | A | 5 |
| 11 | B | 5 |
| 12 | A | 5 |
| 13 | A | 5 |
| 14 | A | 5 |
| 15 | A | 5 |
| 16 | A | 5 |
| 17 | A | 5 |
| 18 | A | 5 |
| 19 | A | 5 |
| 20 | A | 5 |

---

## 2. Detailed Explanations

### Question 01 — Saving Scan Results

**Correct Answer: B**

Saving scan results preserves findings for later analysis, reporting, comparison, and documentation.

Terminal output alone may not be sufficient for a structured assessment workflow.

### Question 02 — Output File Argument

**Correct Answer: A**

```bash
-o
```

The `-o` option specifies the output file.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -o results.txt
```

### Question 03 — Output Format

**Correct Answer: B**

```bash
-O
```

The `-O` option specifies the output format.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -O json -o results.json
```

The selected format determines how results are structured in the output file.

### Question 04 — JSON Results

**Correct Answer: A**

JSON is a structured data format that can be processed by other applications and scripts.

Python, for example, can parse JSON results and extract fields for further analysis.

### Question 05 — CSV Results

**Correct Answer: A**

CSV is useful for spreadsheet-based analysis.

It can be imported into applications such as Microsoft Excel or LibreOffice Calc, making it easier to sort, filter, and review scan findings.

### Question 06 — Session Management

**Correct Answer: A**

Session management helps preserve scan progress and supports continuing interrupted scans.

This is useful for longer assessments where restarting from the beginning would be inefficient.

### Question 07 — Listing Sessions

**Correct Answer: A**

```bash
--list-sessions
```

This option lists available saved scan sessions.

It helps identify existing sessions before attempting to resume one.

### Question 08 — Session Directory

**Correct Answer: A**

```bash
--sessions-dir
```

This option specifies the directory used for session storage.

Keeping session data organized makes it easier to manage multiple assessments.

### Question 09 — Resuming a Session

**Correct Answer: A**

```bash
-s
```

The `-s` option is used to resume a saved session.

Example:

```bash
python3 dirsearch.py -s SESSION_ID
```

The session identifier must correspond to an available saved session.

### Question 10 — Backup File Discovery

**Correct Answer: A**

```bash
--find-backup
```

This option helps discover backup-related filename variations for files identified during scanning.

Backup-related files may contain older versions of application resources or other information that should not be publicly accessible.

A discovered backup file should be assessed carefully and handled according to the authorized scope.

### Question 11 — Assessment Authorization

**Correct Answer: B**

Authorization and assessment scope must be confirmed before scanning.

The scope defines which targets and activities are permitted.

A technically correct scan is not automatically an authorized assessment.

### Question 12 — Manual Verification

**Correct Answer: A**

Automated discovery can produce false positives and misleading results.

For example, an application may return the same generic response for nonexistent paths.

Manual verification helps determine whether a discovered path represents a real resource.

### Question 13 — Multi-Target Scanning

**Correct Answer: A**

Multi-target scanning allows several authorized targets to be assessed through a coordinated workflow.

It can improve efficiency when multiple applications need to be evaluated using consistent procedures.

### Question 14 — Defined Target Lists

**Correct Answer: A**

Clearly defined target lists help maintain assessment scope and reproducibility.

They also make it easier to associate scan results with the correct target.

### Question 15 — Bash Batch Scanning

**Correct Answer: A**

Bash scripts can automate repetitive command execution across multiple authorized targets.

Example:

```bash
#!/bin/bash

while IFS= read -r target; do
    [ -z "$target" ] && continue

    echo "[*] Scanning: $target"

    python3 dirsearch.py \
        -u "$target" \
        -w wordlist.txt \
        -o "results_$(echo "$target" | tr '/:' '__').txt"

done < targets.txt
```

This illustrates the basic idea of processing a target list and executing a scan for each entry.

A production script should also validate inputs, handle failures, and use safe output naming.

### Question 16 — Separate Output Files

**Correct Answer: A**

Saving each target's results separately improves organization.

It makes individual reports easier to identify, compare, archive, and review.

### Question 17 — Python Result Processing

**Correct Answer: A**

Python can parse structured JSON data and perform automated analysis.

Example:

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    results = json.load(file)

print(results)
```

The exact processing logic depends on the JSON structure produced by the selected Dirsearch version and output configuration.

### Question 18 — Repeatable Assessment Pipeline

**Correct Answer: A**

A repeatable assessment pipeline is a defined sequence of steps that can be executed consistently.

A typical workflow may include:

1. Target scope validation.
2. Environment preparation.
3. Wordlist selection.
4. Scan configuration.
5. Scan execution.
6. Result export.
7. Result processing.
8. Manual verification.
9. Report preparation.

### Question 19 — Error Handling

**Correct Answer: A**

Error handling makes automation more reliable.

It helps scripts deal with situations such as:

- Unavailable targets.
- Network failures.
- Missing files.
- Invalid input.
- Interrupted execution.
- Unexpected output.

Logging errors also makes troubleshooting easier.

### Question 20 — Automated Multi-Target Workflow

**Correct Answer: A**

The correct workflow is:

1. Define an authorized target list.
2. Validate the targets.
3. Run controlled scans.
4. Save separate JSON reports.
5. Process the reports using Python.
6. Review and verify relevant findings.

This approach combines scope control, automation, structured reporting, and post-scan analysis.

---

## 3. Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 90–100 | Excellent | Continue to the Final Exam |
| 80–85 | Good | Review missed questions |
| 70–75 | Pass | Review weak topics |
| 50–65 | Needs Improvement | Repeat relevant lessons and labs |
| 0–45 | Insufficient | Revisit Part 06 fundamentals |

**Important:** A passing score demonstrates theoretical understanding. Practical automation and report processing are still necessary.

---

## 4. Recommended Review Areas

| Topic | Review Focus |
|---|---|
| Output files | `-o` |
| Output formats | `-O` |
| JSON processing | Structured result parsing |
| CSV reporting | Spreadsheet analysis |
| Session management | `--list-sessions` |
| Session storage | `--sessions-dir` |
| Session resumption | `-s` |
| Backup discovery | `--find-backup` |
| Multi-target assessment | Target lists and scope validation |
| Bash automation | Batch scanning |
| Python automation | JSON result processing |
| Assessment pipelines | Repeatable workflows |

---

## 5. Completion Checklist

- [ ] All 20 questions have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Output configuration is understood.
- [ ] JSON and CSV reporting are understood.
- [ ] Session management is understood.
- [ ] Backup file discovery is understood.
- [ ] Multi-target assessment is understood.
- [ ] Bash batch scanning is understood.
- [ ] Python result processing is understood.
- [ ] Repeatable assessment pipelines are understood.
- [ ] A score of at least 70 has been achieved.

---

## 6. Next Step

After completing Quiz 06, proceed to:

**Part 07 — Final Exam**

The final exam evaluates knowledge across all six learning sections.

`06_Quizzes/Part_07_Final_Exam/Final_Exam.md`

