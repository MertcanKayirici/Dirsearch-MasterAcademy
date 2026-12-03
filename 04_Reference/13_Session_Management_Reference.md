# Session Management Reference

## 1. Overview

Dirsearch supports resumable scanning sessions.

A session preserves scan progress so that an interrupted scan can continue later without restarting the entire operation.

Session management is useful when:

- A scan takes a long time.
- You need to pause a scan and continue later.
- A terminal session is interrupted.
- You are scanning multiple targets.
- You want to preserve progress between separate executions.

The current session system uses JSON-based controller state instead of the legacy Pickle-based persistence mechanism.

---

## 2. Quick Reference

| Option | Description |
|---|---|
| `-s`, `--session` | Loads a session file |
| `--session-id` | Loads a session by its numeric ID |
| `--list-sessions` | Lists resumable sessions |
| `--sessions-dir` | Specifies the directory used to search for sessions |

The most important session-management actions are:

```bash
# Pause a running scan
CTRL+C

# List available sessions
python3 dirsearch.py --list-sessions

# Resume using a session ID
python3 dirsearch.py --session-id 1

# Resume using a session file
python3 dirsearch.py -s session.json
```

The session ID in the example is illustrative. Use an ID returned by your own session listing.

---

## 3. Pausing a Scan

Dirsearch allows you to pause a running scan using `CTRL+C`.

When the interruption handler is activated, Dirsearch provides options for handling the current scan.

Depending on the available prompt and current scan state, you can:

- Save progress and continue later.
- Skip the current target.
- Skip the current subdirectory.

### Example

Start a scan:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js
```

Press:

```text
CTRL+C
```

Follow the displayed prompt to save the session.

**Important:** Pressing `CTRL+C` is not the same as immediately terminating the process. Use the available interruption prompt to choose the desired action.

---

## 4. Listing Saved Sessions

Use `--list-sessions` to display resumable sessions.

```bash
python3 dirsearch.py --list-sessions
```

This lists sessions discovered in the configured session directory.

The output can include session identifiers and information that helps distinguish saved scans.

Use the displayed session ID when resuming a scan by ID.

### Example Workflow

```bash
python3 dirsearch.py --list-sessions
```

Illustrative output:

```text
ID    Session
1     session_2026-12-03_14-30-00
2     session_2026-12-03_15-10-00
```

The actual output format and session metadata depend on the installed version.

---

## 5. Resuming a Session by ID

Use `--session-id` to load a session from the available session list.

```bash
python3 dirsearch.py --session-id 1
```

This is convenient when you do not want to specify a session file path manually.

A typical workflow is:

1. List saved sessions.
2. Identify the required session.
3. Copy its ID.
4. Resume using `--session-id`.

---

## 6. Resuming a Session by File

Use `-s` or `--session` to load a session file directly.

```bash
python3 dirsearch.py -s /path/to/session.json
```

You can also use the long option:

```bash
python3 dirsearch.py --session /path/to/session.json
```

This method is useful when you already know the location of the session file.

### Important Behavior

Loading a session restores the options saved with that session.

Dirsearch displays a warning that loading a session file will override current options and asks for confirmation before continuing.

Do not assume that newly supplied command-line arguments will replace the saved session configuration.

---

## 7. Session Storage Locations

Dirsearch supports a configurable session directory.

Use `--sessions-dir` to specify where session files should be searched for.

```bash
python3 dirsearch.py \
  --list-sessions \
  --sessions-dir /path/to/sessions
```

The documented default locations depend on how Dirsearch is installed.

| Installation Type | Default Session Location |
|---|---|
| Source/project installation | Project `sessions/` directory |
| Bundled executable | `$HOME/.dirsearch/sessions/` |

The bundled executable stores sessions under the user's home directory rather than relying on the application installation directory.

### Custom Session Directory

```bash
python3 dirsearch.py \
  --sessions-dir ./my-sessions \
  --list-sessions
```

This is useful when keeping session data separate from the project directory.

---

## 8. Current Session Storage Format

Modern Dirsearch sessions use JSON controller state.

This replaces the older Pickle-based session persistence mechanism.

The JSON representation stores the information needed to restore scan progress.

At a conceptual level, a resumable session preserves information such as:

- Original target inputs.
- Scan options.
- Remaining tasks.
- Current target progress.
- Scheduled directories.
- Dictionary and wordlist progress.
- Relevant run and output history.

The session is more than a simple list of discovered URLs. It represents the state required to continue the scan.

### Why JSON?

JSON-based persistence provides several advantages:

- Human-readable structure.
- Explicit data representation.
- Easier validation.
- More controlled restoration.
- Reduced reliance on unsafe object deserialization.

The current implementation uses a versioned JSON representation and validates session data during loading.

---

## 9. Legacy Pickle Sessions

Older Dirsearch versions used Pickle-based session persistence.

The current implementation no longer directly loads legacy Pickle session files.

A legacy file may produce an unsupported-format warning when you attempt to load it.

### Important Compatibility Note

| Session Type | Current Behavior |
|---|---|
| Current JSON session | Supported |
| Legacy Pickle session | Not directly supported |
| Invalid JSON session | Rejected during validation |
| Incompatible session data | May be rejected during restoration |

Do not rename a `.pickle` or `.pkl` file to `.json` and expect it to become a valid modern session.

Changing a filename extension does not convert the underlying serialization format.

If an old session is important, preserve a backup before attempting any conversion or migration.

---

## 10. Session Resumption Workflow

A practical session workflow follows these steps.

### Step 1: Start a Scan

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js \
  -r
```

### Step 2: Pause the Scan

Press:

```text
CTRL+C
```

Choose the option to save progress.

### Step 3: List Saved Sessions

```bash
python3 dirsearch.py --list-sessions
```

### Step 4: Resume the Session

Using its ID:

```bash
python3 dirsearch.py --session-id 1
```

Or using the session file:

```bash
python3 dirsearch.py -s /path/to/session.json
```

### Step 5: Verify the Results

After resumption, check that the scan continues from its saved progress and that the expected target and configuration are restored.

---

## 11. Session Management with Multiple Targets

Dirsearch can process multiple targets in one operation.

Session persistence is useful when the scan contains several targets and the complete operation cannot finish in one sitting.

Example:

```bash
python3 dirsearch.py \
  -l targets.txt \
  -e php,html,js
```

If you pause and save progress, the session can preserve the remaining target work.

When resuming, inspect the restored target list and options rather than assuming the scan will behave like a new invocation.

---

## 12. Session Files and Sensitive Information

Session files can contain information required to restore a scan.

Depending on the configuration, this can include sensitive values such as:

- Target URLs.
- Authentication information.
- Custom headers.
- Cookies.
- Other request-related settings.

Treat session files as potentially sensitive data.

Recommended practices:

1. Do not commit session files to public repositories.
2. Restrict access to session directories.
3. Avoid sharing session files without inspecting their contents.
4. Store session backups securely.
5. Remove obsolete session files according to your retention policy.

A session file is operational data, not merely a harmless progress marker.

---

## 13. Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Closing the terminal without saving progress | The current scan may not be resumable |
| Using an incorrect session ID | Dirsearch cannot locate the intended session |
| Loading a legacy Pickle file | Current versions do not directly load legacy Pickle sessions |
| Renaming `.pickle` to `.json` | Changing the extension does not convert the file format |
| Assuming new CLI arguments override restored settings | Session restoration can override current CLI options |
| Searching the wrong session directory | The session may exist elsewhere |
| Deleting session files prematurely | Saved scan progress may be lost |
| Sharing session files publicly | They may contain sensitive target or request information |

---

## 14. Quick Reference

| Objective | Command |
|---|---|
| Pause a running scan | `CTRL+C` |
| List saved sessions | `--list-sessions` |
| Resume by session ID | `--session-id ID` |
| Resume by session file | `-s PATH` |
| Use a custom session directory | `--sessions-dir PATH` |
| View common CLI options | `-h` |
| View complete CLI options | `-hh` |

---

## 15. Important Notes

1. Modern Dirsearch sessions use JSON-based controller state.
2. Save progress through the interruption prompt when pausing a scan.
3. Use `--list-sessions` to identify available resumable sessions.
4. Use `--session-id` for convenient session selection.
5. Use `-s` when you already know the session file path.
6. Session restoration can override current command-line options.
7. Legacy Pickle sessions are not directly supported by the current implementation.
8. Session files should be protected because they may contain sensitive scan configuration.
9. Session persistence and report recovery are separate mechanisms.

---

## 16. Official References

- [Dirsearch Sessions Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/sessions.md)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Changelog](https://github.com/maurosoria/dirsearch/blob/master/CHANGELOG.md)
- [Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>