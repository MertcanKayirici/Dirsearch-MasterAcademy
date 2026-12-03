# Lab 28 — Scan Session Save and Resume

## 1. Lab Overview

In this lab, you will learn how to save, inspect, list, and resume Dirsearch scan sessions.

A directory discovery scan may take a considerable amount of time, especially when using:

- Large wordlists.
- Multiple extensions.
- Recursive scanning.
- Multiple target URLs.
- Slow network connections.
- Rate limits and retry settings.

If a scan is interrupted, restarting it from the beginning may waste time and repeat requests.

Dirsearch provides session management functionality that allows you to pause a scan, save its progress, and continue later.

In this lab, you will simulate an interrupted scan against a local training application, save the session, inspect its files, and resume it.

**Difficulty:** Intermediate

**Estimated Time:** 60–90 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 26 — Save and Interpret Reports
- Lab 27 — JSON and CSV Results
- Basic Dirsearch CLI knowledge
- Basic understanding of JSON files

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why scan sessions are useful.
2. Understand how Dirsearch pauses an active scan.
3. Save scan progress using the interactive prompt.
4. Understand the session directory structure.
5. List available resumable sessions.
6. Locate session files.
7. Resume a saved scan.
8. Understand how session state and wordlist progress are preserved.
9. Understand session output history.
10. Configure a custom session directory.
11. Recognize unsupported legacy session formats.
12. Troubleshoot common session management problems.

---

## 3. What Is a Scan Session?

A scan session is a saved representation of an interrupted Dirsearch scan.

It contains information required to continue the scan without starting all discovery work from the beginning.

A session preserves information such as:

- Scan configuration.
- Target information.
- Wordlist progress.
- Directory discovery progress.
- Controller state.
- Previous scan output history.

The exact internal representation depends on the installed Dirsearch version.

Current Dirsearch sessions use JSON-based checkpoint data.

### Without Session Management

```text
Start Scan
    |
    v
Scan 30% Complete
    |
    v
Terminal Closed
    |
    v
Progress Lost
    |
    v
Restart Entire Scan
```

### With Session Management

```text
Start Scan
    |
    v
Scan 30% Complete
    |
    v
Press CTRL+C
    |
    v
Save Session
    |
    v
Close Terminal
    |
    v
Resume Later
    |
    v
Continue Remaining Work
```

### Why Is This Important?

Imagine scanning a local application with a wordlist containing 50,000 entries.

The scan reaches 40%, but you need to stop working.

Without a saved session, you may need to repeat the scan.

With session management, you can preserve progress and continue later.

---

## 4. Understanding Session Management Options

Dirsearch provides several options for managing sessions.

| Option | Description |
|---|---|
| `-s` / `--session` | Resume a saved session by its session path. |
| `--list-sessions` | List available resumable sessions and exit. |
| `--sessions-dir` | Specify a custom directory for session discovery. |

### Resume a Session

```bash
python3 dirsearch.py -s sessions/my_session
```

This loads the specified saved session.

### List Sessions

```bash
python3 dirsearch.py --list-sessions
```

This displays available resumable sessions.

### Use a Custom Session Directory

```bash
python3 dirsearch.py \
  --list-sessions \
  --sessions-dir /path/to/sessions
```

This searches the specified directory instead of relying on the default location.

### Important

Do not confuse session management with report generation.

| Feature | Purpose |
|---|---|
| Scan session | Preserves scan state for resuming. |
| JSON report | Stores structured scan findings. |
| CSV report | Stores tabular scan findings. |
| Plain report | Stores readable scan output. |

A report is primarily intended for reviewing findings.

A session is intended to preserve the state needed to continue work.

---

## 5. Understanding the Current Session Format

Current Dirsearch versions use a JSON checkpoint inside a session directory.

The checkpoint is named:

```text
dirsearch-session.json
```

A session directory can look like this:

```text
sessions/
└── my_session/
    └── dirsearch-session.json
```

The checkpoint contains information such as:

| Information | Purpose |
|---|---|
| Output history | Preserves previous scan output. |
| Controller state | Tracks scan execution and pending work. |
| Wordlist position | Tracks dictionary progress. |
| Command-line options | Preserves the scan configuration. |
| Target information | Identifies the interrupted and pending targets. |

The checkpoint is designed to preserve related scan state together.

This helps prevent different parts of the session from becoming inconsistent after an interrupted save.

### Legacy Session Formats

Older Dirsearch versions used other session storage formats.

Some historical versions used multiple JSON files, while older implementations also used Python pickle files.

Current versions no longer support legacy `.pickle` and `.pkl` sessions.

Do not assume that a session created by an older version can always be resumed by a newer version.

---

## 6. Prepare the Training Environment

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/session-lab
cd ~/dirsearch-labs/session-lab
```

Create the following directories:

```bash
mkdir wordlists
mkdir sessions
mkdir reports
```

Your workspace should look like this:

```text
session-lab/
├── wordlists/
├── sessions/
└── reports/
```

Create a wordlist:

```bash
nano wordlists/session-wordlist.txt
```

Add:

```text
admin
administrator
api
api/v1
backup
config
dashboard
docs
files
images
internal
login
logs
management
private
profile
reports
robots.txt
server-status
settings
static
status
uploads
users
version
```

Save the file.

Verify its contents:

```bash
wc -l wordlists/session-wordlist.txt
```

### Important

For this exercise, you need enough entries to keep the scan active long enough to interrupt it.

If your local training application responds too quickly, increase the wordlist size using additional training-only entries.

Do not use this exercise to generate unnecessary traffic against external systems.

---

## 7. Start the Local Training Application

Use the local web application from your previous labs.

Target:

```text
http://127.0.0.1:8000/
```

Verify connectivity:

```bash
curl -I http://127.0.0.1:8000/
```

You should receive an HTTP response from the local application.

If the application is not running, start it before continuing.

### Troubleshooting

If the connection fails:

```bash
ss -ltnp | grep 8000
```

Check whether the application is listening on port 8000.

---

## 8. Start a Dirsearch Scan

Navigate to your Dirsearch installation:

```bash
cd ~/dirsearch
```

Start a scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/session-lab/wordlists/session-wordlist.txt \
  --delay 0.2 \
  -t 5
```

The delay helps keep the local training scan active long enough to interrupt.

The exact scan duration depends on:

- Number of wordlist entries.
- Response time.
- Runtime mode.
- Network behavior.
- Dirsearch version.

### Observe the Scan

While the scan is running, observe:

- Requested paths.
- HTTP status codes.
- Progress information.
- Errors.
- Scan execution behavior.

Do not interrupt it immediately.

Allow the scan to process several entries first.

---

## 9. Pause and Save the Scan

While the scan is running, press:

```text
CTRL+C
```

Dirsearch supports interactive interruption.

Depending on the current execution state and version, it may offer options such as:

- Saving the current session.
- Continuing or handling the current interruption.
- Skipping the current target.
- Skipping the current subdirectory.

Choose the session-saving option when prompted.

Enter a session name:

```text
session_lab_01
```

The session should be saved.

### Important

The exact prompt wording and available choices can vary between versions and execution modes.

Follow the prompt displayed by your installed version.

Do not assume that every `CTRL+C` interruption produces an identical prompt.

### Verify the Session

Inspect the default session directory:

```bash
find ~/dirsearch/sessions -maxdepth 3 -type f
```

For a source installation, the default session directory is normally:

```text
<dirsearch-installation>/sessions/
```

You should find a directory corresponding to your saved session.

---

## 10. Inspect the Saved Session

Locate the session directory:

```bash
find ~/dirsearch/sessions -maxdepth 2 -type d
```

Inspect its files:

```bash
find ~/dirsearch/sessions/session_lab_01 -maxdepth 2 -type f
```

Your current session should contain a checkpoint similar to:

```text
session_lab_01/
└── dirsearch-session.json
```

The actual directory name and location depend on the session name and installation.

### Inspect the Checkpoint

Use:

```bash
cat ~/dirsearch/sessions/session_lab_01/dirsearch-session.json
```

For readable JSON output:

```bash
python3 -m json.tool \
  ~/dirsearch/sessions/session_lab_01/dirsearch-session.json
```

### What Should You Look For?

Inspect the JSON structure.

Look for information related to:

- Saved command-line options.
- Target information.
- Pending work.
- Wordlist progress.
- Previously collected output.
- Controller state.

The exact JSON keys and internal structure are implementation details and may change between releases.

Do not modify the checkpoint manually during this lab.

### Exercise

Answer these questions:

1. What is the checkpoint filename?
2. Is the session stored as a single file or a collection of unrelated files?
3. Does the session contain scan configuration?
4. Does the session preserve progress information?
5. Why should you avoid editing the checkpoint manually?

---

## 11. List Available Sessions

Dirsearch provides a dedicated command to list resumable sessions.

Run:

```bash
python3 dirsearch.py --list-sessions
```

The listing can include:

| Information | Description |
|---|---|
| Session path | Location of the saved session. |
| Target URL | Target associated with the session. |
| Remaining targets and directories | Work that has not yet been completed. |
| Jobs processed | Number of processed jobs. |
| Error count | Errors recorded by the session. |
| Last modified time | Last session update time. |

### Why Is Session Listing Useful?

Imagine that you have multiple interrupted scans.

Instead of manually opening every session directory, you can list the available sessions and identify the one you want to resume.

### Exercise

- Run the session listing command.
- Locate your saved session.
- Identify its target.
- Inspect its remaining work.
- Record the last modified time.

### Important

The listing only displays sessions that Dirsearch recognizes as resumable.

A directory containing arbitrary JSON files is not necessarily a valid Dirsearch session.

---

## 12. Resume the Saved Session

Now continue the interrupted scan.

Use the session path:

```bash
python3 dirsearch.py \
  -s sessions/session_lab_01
```

If your session is stored in another location, provide its actual path.

For example:

```bash
python3 dirsearch.py \
  -s /home/user/dirsearch/sessions/session_lab_01
```

Dirsearch should load the saved session and continue the remaining work.

### Observe the Resumed Scan

Pay attention to:

- Whether the original target is restored.
- Whether the saved configuration is restored.
- Whether previously completed work is avoided.
- Whether remaining wordlist entries are processed.
- Whether new results are appended to the session's output history.

### Important: Do Not Assume Every Request Is Repeated or Skipped

Session resumption restores saved controller and dictionary state.

The exact work resumed depends on the saved checkpoint, active target, and pending work.

The session is not simply a record of the last terminal screen.

---

## 13. Understand Session Output History

Dirsearch sessions preserve output history.

This is useful when a scan is interrupted and resumed multiple times.

For example:

```text
Initial Scan
    |
    v
Session Saved
    |
    v
First Resume
    |
    v
Additional Results
    |
    v
Second Interruption
    |
    v
Session Saved Again
    |
    v
Second Resume
```

Each resume can append timestamped output to the session history.

This helps maintain continuity across multiple scan attempts.

### Session History vs. Final Report

| Session History | Final Report |
|---|---|
| Supports scan continuity. | Supports result review. |
| Contains session-related execution history. | Contains findings in a selected report format. |
| Used for resuming work. | Used for analysis and documentation. |
| Preserves progress-related state. | Does not replace the session checkpoint. |

### Exercise

1. Resume the session.
2. Allow additional work to complete.
3. Interrupt and save again if necessary.
4. Inspect the session checkpoint.
5. Observe whether the session history has changed.

Do not manually edit the checkpoint.

---

## 14. Use a Custom Sessions Directory

By default, Dirsearch searches its standard session location.

You can specify a custom directory with:

```text
--sessions-dir
```

Create a custom directory:

```bash
mkdir -p ~/dirsearch-labs/session-lab/custom-sessions
```

### List Sessions in a Custom Directory

```bash
python3 dirsearch.py \
  --list-sessions \
  --sessions-dir ~/dirsearch-labs/session-lab/custom-sessions
```

If the directory does not contain any saved sessions, Dirsearch should report that no resumable sessions are available there.

### Why Use a Custom Directory?

Custom session directories can help you:

- Organize sessions by project.
- Separate training sessions from assessment sessions.
- Keep session data outside the installation directory.
- Manage session backups.
- Maintain a predictable workspace.

### Important

The custom directory option is useful for locating sessions.

Do not assume that changing `--sessions-dir` automatically moves an existing session.

If you want to move session data, stop the scan first and preserve the complete session directory.

Always verify that Dirsearch can recognize the moved session before relying on it.

---

## 15. Understand Default Session Locations

Default locations depend on how Dirsearch is installed.

| Installation Type | Default Session Location |
|---|---|
| Source installation | `<dirsearch>/sessions/` |
| Bundled executable | `$HOME/.dirsearch/sessions/` |

For a source installation:

```bash
cd ~/dirsearch
ls -lah sessions/
```

For a bundled installation:

```bash
ls -lah ~/.dirsearch/sessions/
```

### Important

Do not assume that every installation uses the same session directory.

If you cannot locate a session, first determine how Dirsearch was installed.

Then inspect the corresponding default location or use the listing command.

---

## 16. Session Configuration and CLI Options

A saved session contains the command-line options used during the original scan.

This is important because the session must preserve the configuration required to continue the interrupted work.

For example, an original scan might use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w wordlist.txt \
  -e php,html,txt \
  --delay 0.2
```

When resuming:

```bash
python3 dirsearch.py -s sessions/session_lab_01
```

You do not need to rebuild the original scan command manually.

### Why Does This Matter?

Imagine that you forget which:

- Wordlist was used.
- Extensions were selected.
- Request delay was configured.
- Target was scanned.
- Other options were enabled.

The session preserves the saved configuration needed for resumption.

### Exercise

Inspect your saved checkpoint.

Identify the configuration information available in it.

Do not assume that every CLI option can be overridden safely during resumption. Follow the behavior documented by your installed version.

---

## 17. Legacy Session Compatibility

Current Dirsearch versions use JSON-based session checkpoints.

Older versions may have created session data using different formats.

In particular, legacy Python pickle files are no longer supported by current session management.

Examples of unsupported legacy extensions:

```text
session.pickle
session.pkl
```

### Why Does This Matter?

If you upgrade Dirsearch, an old session may no longer be resumable.

Before upgrading a tool used for long-running assessments:

1. Check whether active sessions exist.
2. Resume and complete important sessions when possible.
3. Preserve original reports.
4. Keep backups of important assessment data.
5. Verify session compatibility with the new version.

### Important

Do not rename a `.pickle` or `.pkl` file to `.json`.

Changing the extension does not convert the internal data format.

A valid JSON checkpoint must contain the expected session structure.

---

## 18. Backup and Protect Session Data

A session may contain useful assessment information.

Depending on the scan, this can include:

- Internal target URLs.
- Discovered paths.
- Request configuration.
- Authentication-related options.
- Output history.
- Progress information.

Treat session files as assessment data.

### Create a Backup

First, stop the scan and make sure the session has been saved.

Then copy the complete session directory:

```bash
cp -a \
  ~/dirsearch/sessions/session_lab_01 \
  ~/dirsearch-labs/session-lab/session_backup
```

Verify the backup:

```bash
find ~/dirsearch-labs/session-lab/session_backup -type f
```

### Important Security Considerations

- Do not publish real assessment sessions in public repositories.
- Do not share session files containing credentials or sensitive target information.
- Keep session backups in controlled locations.
- Avoid modifying active checkpoint files.
- Preserve the original session before attempting recovery.

A session backup is not a replacement for a separate final report.

---

## 19. Common Errors and Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| No session appears | Wrong default directory | Check the installation type and session location. |
| Session not found | Incorrect session path | Verify the complete path. |
| Session cannot be resumed | Invalid or incomplete checkpoint | Preserve the original and inspect the error. |
| Legacy session warning | Unsupported `.pickle` or `.pkl` format | Use a compatible older version if appropriate, or create a new session. |
| Empty session listing | No resumable sessions in the searched directory | Verify the selected session directory. |
| Permission denied | Insufficient filesystem permissions | Check directory ownership and permissions. |
| Session appears outdated | Checkpoint was not saved after the latest progress | Save the session again before exiting. |
| Unexpected resume behavior | Session configuration or state differs from expectations | Inspect the session and consult the installed version's documentation. |
| Custom directory appears empty | Existing session is stored elsewhere | Specify the correct directory. |
| Session backup is incomplete | Only part of the session directory was copied | Back up the complete session directory. |

### Diagnostic Commands

Check the Dirsearch version:

```bash
python3 dirsearch.py --version
```

List sessions:

```bash
python3 dirsearch.py --list-sessions
```

Inspect the default source installation directory:

```bash
find ~/dirsearch/sessions -maxdepth 3 -type f
```

Inspect a specific checkpoint:

```bash
python3 -m json.tool \
  ~/dirsearch/sessions/session_lab_01/dirsearch-session.json
```

Check filesystem permissions:

```bash
ls -lah ~/dirsearch/sessions/
```

---

## 20. Practical Exercises

### Exercise 1 — Save a Session

- [ ] Start the local training application.
- [ ] Start a Dirsearch scan.
- [ ] Allow the scan to process several entries.
- [ ] Press `CTRL+C`.
- [ ] Select the save-session option.
- [ ] Enter a session name.
- [ ] Verify that the session directory exists.

### Exercise 2 — Inspect a Session

- [ ] Locate the session directory.
- [ ] Identify the checkpoint file.
- [ ] Inspect the JSON structure.
- [ ] Locate scan configuration information.
- [ ] Identify progress-related information.
- [ ] Explain why the checkpoint should not be manually edited.

### Exercise 3 — List Sessions

- [ ] Run `--list-sessions`.
- [ ] Identify the saved session.
- [ ] Inspect its target URL.
- [ ] Review remaining work.
- [ ] Record the last modified time.

### Exercise 4 — Resume a Session

- [ ] Resume the saved session.
- [ ] Observe the restored configuration.
- [ ] Observe remaining scan activity.
- [ ] Allow the scan to finish.
- [ ] Verify the final results.

### Exercise 5 — Custom Session Directory

- [ ] Create a custom session directory.
- [ ] Run the session listing command against it.
- [ ] Compare the output with the default session listing.
- [ ] Explain why custom session directories are useful.

### Exercise 6 — Session Backup

- [ ] Save a session.
- [ ] Stop the scan.
- [ ] Back up the complete session directory.
- [ ] Verify the copied checkpoint.
- [ ] Explain why session files should be treated as assessment data.

---

## 21. Knowledge Check

**Q1.** What is a Dirsearch scan session?

**Q2.** Why is session management useful during long-running scans?

**Q3.** Which key combination interrupts a running scan?

**Q4.** What should you do when Dirsearch offers to save an interrupted scan?

**Q5.** Which option lists available resumable sessions?

**Q6.** Which option resumes a saved session by its path?

**Q7.** What is the purpose of `--sessions-dir`?

**Q8.** What is the current session checkpoint filename?

**Q9.** What kind of information does a session preserve?

**Q10.** What is the difference between a scan session and a report?

**Q11.** Where are sessions normally stored in a source installation?

**Q12.** Where are sessions normally stored in a bundled installation?

**Q13.** Why is inspecting the session checkpoint useful?

**Q14.** Why should you avoid manually editing a checkpoint?

**Q15.** What is session output history?

**Q16.** Why is session configuration important during resumption?

**Q17.** Are legacy `.pickle` and `.pkl` sessions supported by current versions?

**Q18.** Why does renaming a legacy pickle file to `.json` not convert it?

**Q19.** Why should you back up the complete session directory?

**Q20.** What should you check if a saved session does not appear in the listing?

**Q21.** Does specifying a custom session directory automatically move an existing session?

**Q22.** Why should session files be treated as assessment data?

---

## 22. Lab Completion Criteria

This lab is complete when:

- You understand Dirsearch session management.
- You can interrupt a scan and save a session.
- You can locate the session checkpoint.
- You can inspect the JSON checkpoint.
- You can list resumable sessions.
- You can resume a saved session.
- You understand how progress is preserved.
- You understand session output history.
- You can use a custom session directory.
- You know the default session locations.
- You understand legacy session compatibility.
- You can back up a complete session directory.
- You can troubleshoot common session problems.

**Expected Result:** You can preserve an interrupted Dirsearch scan, inspect its saved state, locate available sessions, and resume the remaining work.

---

## 23. Next Lab

**Lab 29 — Backup File Discovery**

In the next lab, you will explore backup file discovery using Dirsearch.

You will learn about:

- Why backup files matter during web content discovery.
- Common backup filename patterns.
- Backup extensions.
- Temporary and archived files.
- Extension-based discovery.
- Dirsearch's `--find-backup` option.
- How backup candidates are generated.
- How to validate discovered backup files.
- False positives and manual verification.
- Safe backup discovery in a local training environment.

---

## 24. Official References

- [Dirsearch — Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>