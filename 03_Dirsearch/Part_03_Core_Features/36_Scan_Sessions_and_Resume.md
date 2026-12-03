# Scan Sessions and Resume

## 1. Overview

A Dirsearch scan can take a considerable amount of time, especially when using large wordlists, multiple targets, or recursive scanning.

Sometimes a scan needs to be interrupted before it finishes.

Instead of losing all progress, Dirsearch provides a session mechanism that allows scan progress to be saved and resumed later.

Sessions are useful when:

- A scan takes longer than expected.
- You need to stop a scan temporarily.
- You want to continue an interrupted assessment.
- You need to manage multiple scan sessions.
- You want to preserve progress across terminal sessions.

This lesson explains how to pause scans, save sessions, list existing sessions, and resume previous work.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain what a Dirsearch session is.
- Pause an active scan using `CTRL+C`.
- Save scan progress for later.
- List available sessions.
- Resume a session using its identifier.
- Configure a custom session directory.
- Understand how session options affect resumed scans.
- Recognize the differences between current JSON sessions and legacy pickle sessions.

## 3. What Is a Scan Session?

A scan session stores information about an ongoing or interrupted Dirsearch scan.

It allows Dirsearch to preserve controller state so that scanning can continue later.

A simplified workflow looks like this:

```text
Start Scan
    |
    v
Scan Progresses
    |
    v
Press CTRL+C
    |
    v
Pause Options
    |
    v
Save Session
    |
    v
Exit Dirsearch
    |
    v
Load Saved Session
    |
    v
Resume Scanning
```

A session is different from a report.

| Feature | Purpose |
|---|---|
| Scan session | Preserves scan state for resuming work. |
| Report | Stores discovered results for later analysis. |
| Log | Records execution-related information. |

A report is useful for reviewing findings. A session is useful for continuing an unfinished scan.

## 4. Pausing an Active Scan

Dirsearch supports pausing an active scan with:

```text
CTRL+C
```

When you press `CTRL+C`, Dirsearch presents an interruption workflow.

Depending on the available options, you can:

- Save progress and continue later.
- Continue without saving.
- Skip the current target.
- Skip the current subdirectory.

The available actions depend on the current scan context.

### 4.1 Why Pause Instead of Terminating?

Consider a scan with a large wordlist.

You have already processed many entries, but you need to shut down your computer.

If you terminate the process without saving its progress, you may have to repeat work.

Saving a session allows you to preserve the scan state and return to it later.

### 4.2 Example

Start a local scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

While the scan is running, press:

```text
CTRL+C
```

Follow the displayed prompt to save the current progress.

Do not assume that pressing `CTRL+C` automatically creates a reusable session in every situation. Follow the interruption prompt and explicitly choose the save action when it is offered.

## 5. Session Storage

Dirsearch stores session information in a session directory.

The location depends on how Dirsearch is installed and executed.

Common locations include:

| Installation type | Session location |
|---|---|
| Source checkout | The repository's `sessions/` directory |
| Bundled executable | A session directory under the user's home directory |

For source installations, a simplified directory layout may look like this:

```text
dirsearch/
├── config.ini
├── dirsearch.py
├── sessions/
│   ├── session_1/
│   └── session_2/
└── lib/
```

The exact directory and file names depend on the session and the installed version.

### 5.1 Current Session Format

Current Dirsearch versions use JSON-based controller state for resumable sessions.

The current session implementation replaced the older pickle-based approach.

This change provides a more controlled and safer session-loading mechanism.

Do not assume that files from older Dirsearch versions are compatible with the current session format.

## 6. Listing Available Sessions

Dirsearch provides:

```bash
--list-sessions
```

This option lists available saved sessions.

Example:

```bash
python3 dirsearch.py --list-sessions
```

Use this command when you want to identify which saved sessions are available before resuming work.

### 6.1 Why List Sessions?

Imagine you have interrupted several scans.

You may have sessions for:

- A local development application.
- A staging environment.
- A separate authorized test target.

Listing sessions helps you identify the session you want to continue.

Do not rely on memory alone when managing multiple sessions. Check the available session information first.

## 7. Resuming a Session

Dirsearch supports resuming a saved session using its session identifier.

The relevant option is:

```bash
-s SESSION
```

Or:

```bash
--session SESSION
```

Replace `SESSION` with the identifier displayed by the session-listing command.

Example:

```bash
python3 dirsearch.py --session SESSION_ID
```

This loads the selected session.

### 7.1 Important: Loading a Session Can Override CLI Options

Current Dirsearch displays a warning when loading a session file:

```text
Loading a session file will override current options.
```

You are then prompted to continue or quit.

This behavior is important.

A saved session contains the options associated with the original scan. Loading it restores that saved configuration rather than treating every new command-line argument as an independent replacement.

Therefore:

1. Identify the correct session.
2. Review the loading prompt.
3. Confirm that you want to continue.
4. Check the resumed scan behavior.

Do not assume that adding a new command-line option will automatically modify a saved session's original configuration.

## 8. Custom Session Directories

Dirsearch provides:

```bash
--sessions-dir PATH
```

This option specifies the directory used for session storage.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --sessions-dir ./lab-sessions
```

A custom directory can be useful when you want to keep session data separate from the default location.

### 8.1 Why Use a Custom Directory?

Consider a learning repository:

```text
dirsearch-lab/
├── wordlists/
├── reports/
├── sessions/
└── notes/
```

Keeping sessions in a dedicated directory makes it easier to organize learning experiments.

However, session data should not automatically be committed to a public repository.

It may contain target information and scan configuration that should remain private.

## 9. Understanding Session IDs

A session identifier distinguishes one saved scan session from another.

When several scans have been interrupted, each session needs to be identifiable.

A simplified example:

```text
Session A → Local application scan
Session B → Development environment scan
Session C → Another authorized test
```

Use the session-listing command to identify the correct session before resuming it.

Avoid manually changing session identifiers or editing internal session state unless you are developing or debugging Dirsearch itself.

## 10. Legacy Pickle Sessions

Older Dirsearch versions used pickle-based session files.

Current Dirsearch versions have moved to JSON controller state.

The current implementation does not directly load legacy pickle sessions and warns when unsupported legacy session files are encountered.

This distinction matters when upgrading Dirsearch.

### 10.1 Why Is This Important?

Pickle is a Python serialization format.

Loading untrusted pickle data can execute arbitrary code during deserialization.

For this reason, current Dirsearch no longer directly loads the old pickle session format.

Practical recommendations:

- Prefer sessions created by your current Dirsearch version.
- Do not attempt to force-load old pickle sessions.
- Keep backups before upgrading.
- Do not treat a legacy session as interchangeable with a current JSON session.

## 11. Session Management Workflow

A reliable session workflow can be divided into five stages.

### Stage 1 — Start a Scan

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

### Stage 2 — Pause the Scan

Press:

```text
CTRL+C
```

### Stage 3 — Save Progress

Choose the save-progress action from the interruption prompt.

### Stage 4 — List Saved Sessions

```bash
python3 dirsearch.py --list-sessions
```

Identify the session you want to continue.

### Stage 5 — Resume the Session

```bash
python3 dirsearch.py --session SESSION_ID
```

Review the confirmation prompt and continue when appropriate.

## 12. Session Troubleshooting

Session problems can occur because of incorrect paths, missing files, incompatible versions, or interrupted writes.

### 12.1 No Sessions Are Listed

Possible causes:

- No session has been saved.
- Dirsearch is looking in a different session directory.
- You are using a different installation.
- The session directory is empty.

What to check:

1. Confirm that you previously saved a session.
2. Check the installation type.
3. Inspect the session directory.
4. Verify the configured session directory.

### 12.2 Session Cannot Be Loaded

Possible causes:

- Incorrect session identifier.
- Missing or damaged session files.
- Incompatible legacy session format.
- Incorrect session directory.

What to check:

1. Run `--list-sessions`.
2. Confirm the session identifier.
3. Confirm that the session files exist.
4. Check whether the session was created by a compatible version.

### 12.3 Session Options Differ from Your New Command

When loading a session, Dirsearch warns that saved options will override current options.

This is expected behavior.

Review the session configuration before continuing.

If you need a different scan configuration, consider starting a new scan rather than assuming that a resumed session will use unrelated command-line arguments.

### 12.4 Session Directory Is Missing

If you use a custom session directory, verify that the path is correct and accessible.

Example:

```bash
ls -la ./lab-sessions
```

On Windows PowerShell:

```powershell
Get-ChildItem .\lab-sessions
```

## 13. Practical Lab

All exercises must use a local application or another target you own or have explicit permission to test.

### Lab Environment

Target:

```text
http://127.0.0.1:8080
```

Requirements:

- Dirsearch installed.
- A running local web application.
- A wordlist large enough to allow you to interrupt the scan.
- Access to the terminal.

### Exercise 1 — Start a Scan

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Observe the scan progress.

Questions:

1. What information is displayed while scanning?
2. Why might a large wordlist take longer to process?
3. What is the difference between scan progress and a final report?

### Exercise 2 — Pause and Save

While the scan is running, press:

```text
CTRL+C
```

Choose the save-progress action if it is offered.

Questions:

1. What interruption options are displayed?
2. Which action preserves progress for later?
3. Why should you not assume that every interruption automatically saves a session?

### Exercise 3 — List Sessions

Run:

```bash
python3 dirsearch.py --list-sessions
```

Identify the session you just saved.

Questions:

1. Is the saved session listed?
2. How can you distinguish it from another session?
3. Why is session identification important?

### Exercise 4 — Resume a Session

Use the identifier from the previous exercise:

```bash
python3 dirsearch.py --session SESSION_ID
```

Review the prompt before continuing.

Questions:

1. What warning does Dirsearch display?
2. Why can saved options override current command-line options?
3. Why should you verify the session before resuming it?

### Exercise 5 — Use a Custom Session Directory

Start another local scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --sessions-dir ./lab-sessions
```

Pause the scan and save progress.

Inspect the custom directory:

```bash
ls -la ./lab-sessions
```

Questions:

1. What does `--sessions-dir` control?
2. Why might separate session directories be useful?
3. Should session files containing private target information be committed to a public repository?

## 14. Knowledge Check

### Questions

**1. What is the main purpose of a Dirsearch session?**

A. Store only terminal colors.

B. Preserve scan state so work can be resumed.

C. Increase the wordlist size.

D. Change the HTTP method.

**2. Which keyboard shortcut pauses an active scan?**

A. `CTRL+Z`

B. `ALT+F4`

C. `CTRL+C`

D. `CTRL+S`

**3. Which option lists available sessions?**

A. `--list-sessions`

B. `--output-formats`

C. `--show-results`

D. `--session-list-file`

**4. Which option resumes a session using its identifier?**

A. `--config`

B. `--session`

C. `--timeout`

D. `--resume-file`

**5. What does `--sessions-dir` configure?**

A. The wordlist directory.

B. The report directory.

C. The session storage directory.

D. The target directory.

**6. What format does the current resumable session implementation use?**

A. JSON controller state.

B. CSV only.

C. XML only.

D. Legacy pickle only.

**7. What happens when a session is loaded?**

A. All saved scan state is discarded.

B. The session's saved options can override current options.

C. The wordlist is automatically deleted.

D. The target is changed to localhost.

### Answer Key

1. **B** — Sessions preserve scan state for later continuation.
2. **C** — `CTRL+C` opens the interruption workflow.
3. **A** — `--list-sessions` lists available sessions.
4. **B** — `--session` loads a session by identifier.
5. **C** — The option specifies the session storage directory.
6. **A** — Current resumable sessions use JSON controller state.
7. **B** — Loading a session restores its saved options.

## 15. Key Takeaways

- Sessions preserve scan state for later continuation.
- `CTRL+C` opens the scan interruption workflow.
- Choose the save-progress action to preserve work.
- `--list-sessions` lists available sessions.
- `--session` resumes a session using its identifier.
- `--sessions-dir` configures the session storage directory.
- Current Dirsearch sessions use JSON controller state.
- Legacy pickle sessions are no longer directly loaded.
- Loading a session can override current command-line options.
- Keep session data private when it contains sensitive target information.

## 16. References

- [Dirsearch — Official Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>