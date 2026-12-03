# Lab 32 — Local Web Application

## 1. Lab Overview

Before using Dirsearch against intentionally vulnerable applications or external training platforms, it is important to understand how content discovery works in a controlled environment.

In this lab, you will create a local web application environment and use Dirsearch to discover its directories and files.

You will control the application structure, know which resources exist, and compare your expected resources with the results returned by Dirsearch.

This makes it easier to understand:

- How directory and file discovery works.
- How HTTP responses influence scan results.
- How wordlists affect discovery.
- How extensions influence candidate generation.
- How to verify discovered resources manually.
- How to distinguish an actual resource from an unexpected response.

The entire exercise runs on your local machine.

**Difficulty:** Beginner–Intermediate

**Estimated Time:** 60–90 minutes

**Target:** A locally hosted training web application

**Prerequisites:**
- Lab 01 — Lab Environment
- Lab 03 — First Dirsearch Scan
- Lab 05 — Basic Wordlist Usage
- Lab 07 — Extension Discovery
- Lab 19 — Status Code Filtering
- Lab 21 — Soft 404 and Wildcard Responses
- Lab 30 — Web Application Content Assessment

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Prepare a local web application directory structure.
2. Start a local HTTP server.
3. Understand the relationship between a webroot and URL paths.
4. Inspect application resources manually.
5. Perform directory and file discovery with Dirsearch.
6. Use custom wordlists against a known application.
7. Test extension discovery.
8. Interpret HTTP response codes.
9. Verify discovered resources using `curl`.
10. Compare actual application content with scan results.
11. Document discoveries and false positives.
12. Build a reusable local training environment.

---

## 3. Lab Environment

You will use the following tools:

| Tool | Purpose |
|---|---|
| Python 3 | Run the local HTTP server |
| Dirsearch | Discover directories and files |
| curl | Inspect HTTP responses |
| Linux terminal / WSL | Execute commands |
| Text editor | Create files and wordlists |

### Target Configuration

| Property | Value |
|---|---|
| Application | Local Training Web Application |
| Host | `127.0.0.1` |
| Port | `8080` |
| Protocol | HTTP |
| Base URL | `http://127.0.0.1:8080/` |
| Authorization | Local system owned by you |

### Authorization Requirement

This lab is restricted to the local application you create.

Do not replace the local target with a public website or an application you do not own.

---

## 4. Understanding the Local Webroot

A web application serves resources through URLs.

For example:

```text
http://127.0.0.1:8080/admin/
```

may correspond to a directory inside the application's webroot:

```text
webroot/
└── admin/
```

The relationship can be represented as:

```text
Web Browser / Dirsearch
          |
          v
http://127.0.0.1:8080/admin/
          |
          v
     HTTP Server
          |
          v
      Webroot
          |
          v
       admin/
          |
          v
      index.html
```

### Important Concepts

| Concept | Meaning |
|---|---|
| Webroot | Directory from which the HTTP server serves content |
| URL path | Resource path requested by the client |
| Directory | A folder inside the webroot |
| File | A resource stored inside a directory |
| HTTP server | Software that handles HTTP requests |
| HTTP response | Server response containing a status code, headers, and possibly a body |

### Why Is This Important?

Dirsearch does not directly inspect your filesystem.

It sends HTTP requests to the application and interprets the responses.

A directory existing on disk does not automatically guarantee that it will be accessible through HTTP.

Server configuration, permissions, application routing, and authentication can affect the result.

---

## 5. Prepare the Workspace

Create a dedicated workspace:

```bash
mkdir -p ~/dirsearch-labs/local-webapp
cd ~/dirsearch-labs/local-webapp
```

Create the following directories:

```bash
mkdir -p webroot/admin
mkdir -p webroot/api
mkdir -p webroot/assets
mkdir -p webroot/docs
mkdir -p webroot/uploads
mkdir -p webroot/backup
mkdir -p webroot/config
mkdir -p wordlists
mkdir -p reports
mkdir -p evidence
```

Your workspace should look like this:

```text
local-webapp/
├── webroot/
│   ├── admin/
│   ├── api/
│   ├── assets/
│   ├── docs/
│   ├── uploads/
│   ├── backup/
│   └── config/
├── wordlists/
├── reports/
└── evidence/
```

---

## 6. Create the Training Application

You will now add sample resources to the webroot.

These files are intentionally created for discovery exercises.

They contain no real credentials, private information, or sensitive data.

### 6.1 Create the Main Page

Create:

```text
webroot/index.html
```

Content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Local Training Application</title>
</head>
<body>
    <h1>Local Training Application</h1>
    <p>This application is used for Dirsearch training.</p>

    <ul>
        <li><a href="/docs/">Documentation</a></li>
        <li><a href="/api/">API</a></li>
        <li><a href="/assets/">Assets</a></li>
    </ul>
</body>
</html>
```

### 6.2 Create the Admin Section

Create:

```text
webroot/admin/index.html
```

Content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Training Admin</title>
</head>
<body>
    <h1>Training Admin Dashboard</h1>
    <p>This is a simulated administrative area.</p>
</body>
</html>
```

### 6.3 Create the API Section

Create:

```text
webroot/api/status.json
```

Content:

```json
{
    "application": "Local Training Application",
    "status": "online",
    "version": "1.0"
}
```

Create:

```text
webroot/api/users.json
```

Content:

```json
{
    "users": [
        {
            "id": 1,
            "username": "training-user"
        },
        {
            "id": 2,
            "username": "demo-user"
        }
    ]
}
```

These are fictional training records.

### 6.4 Create Documentation

Create:

```text
webroot/docs/index.html
```

Content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Application Documentation</title>
</head>
<body>
    <h1>Documentation</h1>
    <p>Local application documentation.</p>
</body>
</html>
```

Create:

```text
webroot/docs/api-guide.txt
```

Content:

```text
Local Training Application API Guide

Available training resources:

/api/status.json
/api/users.json
```

### 6.5 Create Assets

Create:

```text
webroot/assets/app.css
```

Content:

```css
body {
    font-family: Arial, sans-serif;
    margin: 40px;
}

h1 {
    color: #333;
}
```

Create:

```text
webroot/assets/app.js
```

Content:

```javascript
console.log("Local Training Application");
```

### 6.6 Create Upload Resources

Create:

```text
webroot/uploads/example.txt
```

Content:

```text
This is a sample training upload.
```

### 6.7 Create Backup Candidates

Create:

```text
webroot/backup/database.bak
```

Content:

```text
SIMULATED BACKUP FILE
No real database information is stored here.
```

Create:

```text
webroot/backup/config.old
```

Content:

```text
SIMULATED OLD CONFIGURATION
Training data only.
```

### 6.8 Create Configuration Resources

Create:

```text
webroot/config/app.ini
```

Content:

```ini
[application]
name=LocalTrainingApplication
environment=training
debug=false
```

Create:

```text
webroot/config/settings.txt
```

Content:

```text
Local training configuration.
```

### Verify the Structure

Run:

```bash
find webroot -type f
```

Expected structure:

```text
webroot/
├── index.html
├── admin/
│   └── index.html
├── api/
│   ├── status.json
│   └── users.json
├── assets/
│   ├── app.css
│   └── app.js
├── docs/
│   ├── index.html
│   └── api-guide.txt
├── uploads/
│   └── example.txt
├── backup/
│   ├── database.bak
│   └── config.old
└── config/
    ├── app.ini
    └── settings.txt
```

Your actual output may include different path prefixes depending on your current directory.

---

## 7. Start the Local HTTP Server

Navigate to your workspace:

```bash
cd ~/dirsearch-labs/local-webapp
```

Start the server:

```bash
python3 -m http.server 8080 \
  --bind 127.0.0.1 \
  --directory webroot
```

Expected output:

```text
Serving HTTP on 127.0.0.1 port 8080
```

Keep this terminal open.

The server must remain active while you perform the exercises.

### Verify the Main Page

Open another terminal:

```bash
curl -i http://127.0.0.1:8080/
```

You should receive an HTTP response containing:

```text
HTTP/1.0 200 OK
```

The response body should contain:

```text
Local Training Application
```

### Verify a Known Directory

```bash
curl -i http://127.0.0.1:8080/admin/
```

Expected:

```text
HTTP/1.0 200 OK
```

### Verify a Known File

```bash
curl -i http://127.0.0.1:8080/api/status.json
```

You should receive the JSON content created earlier.

---

## 8. Understand the Server's Behavior

The Python built-in HTTP server is useful for basic content discovery exercises.

However, it is important to understand its limitations.

### Directory Requests

When a directory contains an `index.html` file, the server can return that page.

For example:

```text
/admin/
```

resolves to:

```text
webroot/admin/index.html
```

### Directory Listing

If a directory does not contain an index document, the server may return a directory listing.

This behavior is useful for demonstrating how a web server can expose directory contents.

### Missing Resources

Request a path that does not exist:

```bash
curl -i http://127.0.0.1:8080/not-found/
```

Expected:

```text
HTTP/1.0 404 File not found
```

### Important Limitation

This training application uses a static file server.

It does not simulate:

- Application authentication.
- Database-backed functionality.
- Dynamic routing.
- Real authorization rules.
- Production-grade access controls.
- Complex application error handling.

Those behaviors will be explored in later training environments.

---

## 9. Create a Custom Wordlist

Navigate to:

```bash
cd ~/dirsearch-labs/local-webapp/wordlists
```

Create:

```text
local-webapp.txt
```

Add:

```text
admin
api
assets
backup
config
dashboard
docs
files
images
index
login
robots.txt
settings
status
uploads
users
```

Save the file.

### Inspect the Wordlist

```bash
cat local-webapp.txt
```

Count the entries:

```bash
wc -l local-webapp.txt
```

### Why Use a Custom Wordlist?

You know which resources exist in the training application.

This allows you to compare:

```text
Known Application Resources
             |
             v
       Custom Wordlist
             |
             v
         Dirsearch
             |
             v
      Discovered Resources
             |
             v
       Manual Verification
```

A focused wordlist also reduces unnecessary requests during the initial exercise.

---

## 10. Run Your First Local Discovery Scan

Navigate to your Dirsearch installation:

```bash
cd ~/dirsearch
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080/ \
  -w ~/dirsearch-labs/local-webapp/wordlists/local-webapp.txt
```

### Observe the Output

Pay attention to:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Redirect behavior.
- Scan progress.
- Errors and warnings.

### Expected Discoveries

You should be able to discover several resources, including:

```text
/admin/
/api/
/assets/
/backup/
/config/
/docs/
/uploads/
```

The exact output depends on the installed Dirsearch version and the server's response behavior.

### Record Your Results

Create a simple notes file:

```text
evidence/initial-scan-notes.md
```

Record:

```text
Target:
http://127.0.0.1:8080/

Wordlist:
local-webapp.txt

Discovered directories:
- 

Discovered files:
- 

Unexpected responses:
- 

Notes:
-
```

Do not assume every wordlist entry will produce a successful discovery.

---

## 11. Perform Extension Discovery

The application contains several file types.

You can use Dirsearch extension discovery to identify resources with selected extensions.

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080/ \
  -w ~/dirsearch-labs/local-webapp/wordlists/local-webapp.txt \
  -e html,txt,json,css,js,ini,bak
```

### What Should You Observe?

You may discover resources such as:

```text
/api/status.json
/api/users.json
/docs/api-guide.txt
/assets/app.css
/assets/app.js
/config/app.ini
/backup/database.bak
```

### Understand the Difference

A directory discovery test and an extension discovery test are not identical.

| Test | Purpose |
|---|---|
| Directory discovery | Identifies accessible directory paths |
| Extension discovery | Tests filename candidates using selected extensions |
| File discovery | Identifies accessible files |
| Manual verification | Confirms the behavior of an individual resource |

### Important

Extension selection should be based on the application context.

Adding more extensions increases the number of candidate requests.

A discovered file should still be inspected manually.

---

## 12. Inspect Discovered Resources with curl

Dirsearch identifies candidate resources.

You should manually verify important discoveries.

### Verify the Admin Page

```bash
curl -i http://127.0.0.1:8080/admin/
```

### Verify the API Status File

```bash
curl -i http://127.0.0.1:8080/api/status.json
```

### Verify the Documentation File

```bash
curl -i http://127.0.0.1:8080/docs/api-guide.txt
```

### Verify the Backup Candidate

```bash
curl -i http://127.0.0.1:8080/backup/database.bak
```

### Verify the Configuration File

```bash
curl -i http://127.0.0.1:8080/config/app.ini
```

### What Should You Record?

For each resource, record:

| Field | Example |
|---|---|
| URL | `/api/status.json` |
| Status | `200` |
| Content Type | `application/json` |
| Resource Type | JSON file |
| Verification | Confirmed |
| Notes | Training API status information |

### Why Is Manual Verification Important?

A scan result is an observation, not a complete security conclusion.

Manual verification helps you determine:

- Whether the resource is actually accessible.
- Whether the response contains expected content.
- Whether a redirect changes the destination.
- Whether the result is a false positive.
- Whether the resource has security significance.

---

## 13. Analyze HTTP Status Codes

During this lab, you will encounter different HTTP responses.

| Status Code | Meaning | Interpretation |
|---|---|---|
| 200 | OK | The server successfully returned a resource |
| 301 | Moved Permanently | The resource has a permanent redirect |
| 302 | Found | The resource temporarily redirects |
| 403 | Forbidden | The server denies access |
| 404 | Not Found | The requested resource was not found |
| 500 | Internal Server Error | The server encountered an error |

### Exercise

Run:

```bash
curl -i http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/admin/
curl -i http://127.0.0.1:8080/not-found/
```

Compare the responses.

Answer:

1. Which request returns `200`?
2. Which request returns `404`?
3. What does the status code tell you?
4. Does a `200` response automatically mean the resource is sensitive?
5. Why should response content also be inspected?

---

## 14. Understand Directory Listing Behavior

The Python HTTP server can display a directory listing when a directory does not contain an index document.

Create:

```bash
mkdir webroot/public-files
```

Add a file:

```bash
echo "Public training file" > webroot/public-files/example.txt
```

Do not create an `index.html` file inside `public-files`.

Request the directory:

```bash
curl -i http://127.0.0.1:8080/public-files/
```

You should receive a directory listing.

### Why Is This Relevant?

Directory listing can expose filenames and directory contents without requiring a separate discovery request for every resource.

In real applications, directory listing may reveal:

- Backup files.
- Old documents.
- Uploaded files.
- Internal naming conventions.
- Application resources.

### Important

Directory listing is a server behavior, not a guarantee that every web application exposes directory contents.

A production web server may disable directory indexing.

---

## 15. Compare Expected and Discovered Resources

You created the application yourself.

Therefore, you know which resources should exist.

Use this knowledge to evaluate the scan.

### Expected Resource Inventory

| Resource | Exists on Disk | Expected URL |
|---|---|---|
| Main page | Yes | `/` |
| Admin page | Yes | `/admin/` |
| API status | Yes | `/api/status.json` |
| API users | Yes | `/api/users.json` |
| Documentation | Yes | `/docs/` |
| API guide | Yes | `/docs/api-guide.txt` |
| CSS asset | Yes | `/assets/app.css` |
| JavaScript asset | Yes | `/assets/app.js` |
| Backup file | Yes | `/backup/database.bak` |
| Configuration file | Yes | `/config/app.ini` |
| Upload example | Yes | `/uploads/example.txt` |

### Discovery Comparison

Create a second table:

| Resource | Expected | Discovered | Manually Verified |
|---|---|---|---|
| `/admin/` | Yes | Record | Record |
| `/api/` | Yes | Record | Record |
| `/assets/` | Yes | Record | Record |
| `/backup/` | Yes | Record | Record |
| `/config/` | Yes | Record | Record |
| `/docs/` | Yes | Record | Record |
| `/uploads/` | Yes | Record | Record |

Complete the table using your actual results.

### Investigate Missing Discoveries

If a resource exists but Dirsearch did not discover it, consider:

- Was its name included in the wordlist?
- Was the correct extension tested?
- Was the base URL correct?
- Was the resource accessible through HTTP?
- Did the server return an unexpected status code?
- Did a filter remove the response?
- Was the scan interrupted?

This is an important part of understanding discovery limitations.

---

## 16. Save Your Scan Results

Create a report directory:

```bash
mkdir -p ~/dirsearch-labs/local-webapp/reports
```

Generate a JSON report:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080/ \
  -w ~/dirsearch-labs/local-webapp/wordlists/local-webapp.txt \
  -O json \
  -o ~/dirsearch-labs/local-webapp/reports/local-scan.json
```

Generate a CSV report:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080/ \
  -w ~/dirsearch-labs/local-webapp/wordlists/local-webapp.txt \
  -O csv \
  -o ~/dirsearch-labs/local-webapp/reports/local-scan.csv
```

Inspect the generated files:

```bash
ls -lh ~/dirsearch-labs/local-webapp/reports/
```

### Important

Dirsearch report structures and available fields can vary by format and version.

Inspect the generated files before writing scripts that depend on specific field names.

For more detailed report processing, revisit Lab 27 — JSON and CSV Results.

---

## 17. Troubleshooting

### Problem 1 — Connection Refused

Example:

```text
Connection refused
```

Possible cause:

The local HTTP server is not running.

Solution:

Start the server again:

```bash
python3 -m http.server 8080 \
  --bind 127.0.0.1 \
  --directory ~/dirsearch-labs/local-webapp/webroot
```

### Problem 2 — Incorrect Port

You started the server on port `8080` but scanned port `8000`.

Check the target:

```bash
curl -I http://127.0.0.1:8080/
```

Make sure the Dirsearch target uses the same port.

### Problem 3 — Resource Returns 404

Possible causes:

- The file does not exist.
- The URL path is incorrect.
- The filename has a different extension.
- The resource is outside the webroot.

Verify the filesystem:

```bash
find ~/dirsearch-labs/local-webapp/webroot -type f
```

### Problem 4 — Unexpected Directory Listing

The server may be exposing a directory without an index document.

Inspect the directory:

```bash
ls -la ~/dirsearch-labs/local-webapp/webroot/public-files
```

### Problem 5 — No Expected Discovery

Check:

1. The target URL.
2. The wordlist contents.
3. The extension configuration.
4. The server status.
5. The response filters.
6. The exact resource path.

### Problem 6 — Permission Errors

Check the file and directory permissions:

```bash
ls -la ~/dirsearch-labs/local-webapp/webroot
```

The account running the HTTP server must be able to read the resources.

---

## 18. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Starting Dirsearch before the server | The target is unavailable | Verify the server first |
| Using the wrong port | Requests reach the wrong endpoint | Check the base URL |
| Forgetting to create the wordlist | The scan cannot use the intended candidates | Verify the wordlist path |
| Assuming filesystem paths equal URL paths | Webroot mapping determines URL access | Inspect the server configuration |
| Ignoring response bodies | Status codes alone may be misleading | Use `curl -i` |
| Using too many extensions | Increases unnecessary requests | Start with relevant extensions |
| Treating every discovery as a vulnerability | Discovery does not establish impact | Verify the resource |
| Ignoring directory listings | May miss exposed contents | Inspect discovered directories |
| Forgetting to save evidence | Makes results difficult to reproduce | Maintain notes and reports |
| Using a public target for convenience | Violates the lab's scope | Keep testing local |

---

## 19. Practical Exercises

### Exercise 1 — Environment Setup

- [ ] Create the workspace.
- [ ] Create the webroot.
- [ ] Create the application directories.
- [ ] Add the sample files.
- [ ] Verify the filesystem structure.

### Exercise 2 — Start the Application

- [ ] Start the HTTP server on port `8080`.
- [ ] Bind it to `127.0.0.1`.
- [ ] Verify the main page.
- [ ] Verify the API resource.
- [ ] Request a nonexistent resource.

### Exercise 3 — Basic Discovery

- [ ] Create a custom wordlist.
- [ ] Run Dirsearch against the local application.
- [ ] Record discovered directories.
- [ ] Record discovered files.
- [ ] Compare results with the expected resource inventory.

### Exercise 4 — Extension Discovery

- [ ] Test HTML files.
- [ ] Test TXT files.
- [ ] Test JSON files.
- [ ] Test CSS and JavaScript files.
- [ ] Test backup-related extensions.
- [ ] Compare the results.

### Exercise 5 — Manual Verification

- [ ] Verify `/admin/`.
- [ ] Verify `/api/status.json`.
- [ ] Verify `/docs/api-guide.txt`.
- [ ] Verify `/backup/database.bak`.
- [ ] Verify `/config/app.ini`.
- [ ] Record response codes and content types.

### Exercise 6 — Directory Listing

- [ ] Create a directory without an index page.
- [ ] Add a sample file.
- [ ] Request the directory.
- [ ] Inspect the returned listing.
- [ ] Explain why directory indexing matters.

### Exercise 7 — Reporting

- [ ] Generate a JSON report.
- [ ] Generate a CSV report.
- [ ] Inspect both files.
- [ ] Save your discovery notes.
- [ ] Compare expected and discovered resources.

### Exercise 8 — Independent Challenge

Create a new directory:

```text
webroot/training/
```

Inside it, create:

```text
training/
├── portal/
│   └── index.html
├── resources/
│   └── guide.txt
└── api/
    └── version.json
```

Do not add these names to your original wordlist immediately.

Instead:

1. Think of likely directory and file names.
2. Update your custom wordlist.
3. Run Dirsearch again.
4. Identify the new resources.
5. Verify each discovery manually.

---

## 20. Knowledge Check

**Q1.** What is a webroot?

**Q2.** Does Dirsearch directly inspect files on the target filesystem?

**Q3.** What is the relationship between a URL path and a webroot directory?

**Q4.** Why should the HTTP server be started before running Dirsearch?

**Q5.** What does binding the server to `127.0.0.1` accomplish?

**Q6.** What is the purpose of a custom wordlist?

**Q7.** Why can a directory exist on disk but remain inaccessible through HTTP?

**Q8.** What is the difference between directory discovery and extension discovery?

**Q9.** Why should discovered resources be verified with `curl`?

**Q10.** What does HTTP `404` indicate?

**Q11.** What is directory listing?

**Q12.** Why can directory listing expose useful information?

**Q13.** Does an HTTP `200` response automatically indicate a security vulnerability?

**Q14.** Why should you compare expected resources with discovered resources?

**Q15.** What are some reasons Dirsearch might miss an existing resource?

**Q16.** Why should JSON and CSV reports be inspected before automated processing?

**Q17.** What is the difference between a connection error and an HTTP response?

**Q18.** Why is a local training application useful before testing more complex environments?

---

## 21. Lab Completion Criteria

This lab is complete when:

- You can prepare a local web application webroot.
- You understand how URL paths map to files and directories.
- You can start and verify a local HTTP server.
- You can create a custom wordlist.
- You can scan the local application using Dirsearch.
- You can perform extension discovery.
- You can interpret HTTP response codes.
- You can identify directory listing behavior.
- You can manually verify discovered resources.
- You can compare expected and discovered results.
- You can generate JSON and CSV reports.
- You can document your findings.

**Expected Result:** You can create a controlled local web application and perform a complete basic content discovery assessment using Dirsearch.

---

## 22. Cleanup

When you finish the lab, stop the HTTP server using:

```text
CTRL + C
```

Your workspace can remain available for future exercises.

Do not delete the application if you plan to reuse it in later training labs.

The local environment can serve as a baseline for comparing Dirsearch behavior against DVWA, Mutillidae, and other intentionally vulnerable training applications.

---

## 23. Official References

- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Python — http.server Documentation](https://docs.python.org/3/library/http.server.html)
- [curl — Official Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>