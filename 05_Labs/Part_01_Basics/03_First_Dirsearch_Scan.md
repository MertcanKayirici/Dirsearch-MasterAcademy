# Lab 03 — First Dirsearch Scan

## 1. Lab Overview

In this lab, you will perform your first directory and file discovery scan using Dirsearch.

You will use the local web application created in Lab 01 and the Dirsearch installation prepared in Lab 02.

The objective is to understand how Dirsearch sends HTTP requests, processes responses, and identifies accessible web resources.

**Difficulty:** Beginner

**Estimated Time:** 20–30 minutes

**Target:** `http://127.0.0.1:8000`

**Prerequisites:**
- Lab 01 — Lab Environment
- Lab 02 — Dirsearch Installation

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Start a local web server.
2. Prepare a basic wordlist.
3. Execute a Dirsearch scan.
4. Understand the basic `-u` and `-w` options.
5. Interpret discovered paths and HTTP status codes.
6. Compare scan results with the actual webroot structure.
7. Explain how wordlist-based content discovery works.

---

## 3. Start the Lab Environment

Before scanning, make sure the local web server from Lab 01 is running.

Open a terminal and navigate to the webroot:

```bash
cd ~/dirsearch-labs/lab-webroot
```

Start the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Expected output:

```text
Serving HTTP on 127.0.0.1 port 8000
```

Keep this terminal open.

### 3.1 Verify the Target

Open another terminal and execute:

```bash
curl -i http://127.0.0.1:8000/
```

You should receive an HTTP response from the local server.

Check another resource:

```bash
curl -i http://127.0.0.1:8000/about.html
```

The server should return the sample HTML page.

### Target Information

| Property | Value |
|---|---|
| Target URL | `http://127.0.0.1:8000` |
| IP Address | `127.0.0.1` |
| Port | `8000` |
| Protocol | HTTP |
| Web Server | Python HTTP Server |
| Assessment Scope | Local training application |

---

## 4. Prepare a Basic Wordlist

Dirsearch uses wordlists to generate paths that will be requested from the target.

For this first exercise, create a small custom wordlist.

Navigate to your lab workspace:

```bash
cd ~/dirsearch-labs
```

Create the wordlist:

```bash
cat > first-scan.txt <<'EOF'
index.html
about.html
robots.txt
admin/
assets/
api/
backup/
missing-page
EOF
```

The resulting file should contain:

```text
index.html
about.html
robots.txt
admin/
assets/
api/
backup/
missing-page
```

### 4.1 Understand the Wordlist

| Entry | Purpose |
|---|---|
| `index.html` | Tests the homepage file |
| `about.html` | Tests an additional HTML page |
| `robots.txt` | Tests a crawler directives file |
| `admin/` | Tests an administrative directory |
| `assets/` | Tests a static assets directory |
| `api/` | Tests an API directory |
| `backup/` | Tests a sample backup directory |
| `missing-page` | Tests a path that should not exist |

This wordlist is intentionally small so you can easily understand every request.

---

## 5. Execute Your First Dirsearch Scan

Navigate to your Dirsearch repository:

```bash
cd ~/dirsearch
```

If you cloned Dirsearch into a different location, use your actual repository path.

Execute:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w ~/dirsearch-labs/first-scan.txt
```

On Windows PowerShell:

```powershell
python dirsearch.py `
  -u http://127.0.0.1:8000 `
  -w "$HOME\dirsearch-labs\first-scan.txt"
```

### 5.1 Understand the Command

| Component | Meaning |
|---|---|
| `python3` | Starts the Python interpreter |
| `dirsearch.py` | Dirsearch command-line entry point |
| `-u` | Specifies the target URL |
| `http://127.0.0.1:8000` | Local web application |
| `-w` | Specifies the wordlist |
| `first-scan.txt` | Custom wordlist created for this lab |

The command tells Dirsearch to test the paths listed in the wordlist against the specified target.

---

## 6. Understand the Scan Results

Your output should contain discovered resources and their corresponding HTTP response information.

The exact terminal layout and additional metadata may vary depending on the installed Dirsearch version.

Resources expected to be accessible include:

| Discovered Path | Expected Status | Explanation |
|---|---:|---|
| `/index.html` | 200 | Homepage file |
| `/about.html` | 200 | Additional HTML page |
| `/robots.txt` | 200 | Robots file |
| `/admin/` | 200 | Directory containing an index page |
| `/assets/` | 200 | Directory containing a stylesheet |
| `/api/` | 200 | Directory containing a JSON resource |
| `/backup/` | 200 | Directory containing a text resource |
| `/missing-page` | 404 | Resource does not exist |

These are expected results for the sample environment created in Lab 01. Actual results depend on the web server and its configuration.

### 6.1 Understanding HTTP Status Codes

| Status Code | Meaning | Discovery Context |
|---|---|---|
| 200 | OK | Resource was successfully returned |
| 301 | Moved Permanently | Resource redirects permanently |
| 302 | Found | Resource redirects temporarily |
| 403 | Forbidden | Server refuses access |
| 404 | Not Found | Requested resource was not found |
| 500 | Internal Server Error | Server encountered an error |

A response code alone does not prove that a resource contains useful content.

For example, a `403` response can indicate that a path exists but access is restricted. A `200` response can also be returned by a custom error page.

Always validate interesting findings.

---

## 7. Compare Results with the Webroot

Return to the terminal running the web server.

You can inspect the actual directory structure:

```bash
find ~/dirsearch-labs/lab-webroot -type f
```

Expected structure:

```text
lab-webroot/index.html
lab-webroot/about.html
lab-webroot/robots.txt
lab-webroot/admin/index.html
lab-webroot/assets/style.css
lab-webroot/api/status.json
lab-webroot/backup/notes.txt
```

Compare this structure with the Dirsearch results.

### Important Observation

Dirsearch discovered the directory paths included in your wordlist, but it did not necessarily discover every file inside those directories.

For example:

```text
/api/
```

may be discovered even though:

```text
/api/status.json
```

was not included in the wordlist.

This demonstrates an important concept:

**Directory discovery and file discovery are related, but they are not the same thing.**

---

## 8. Verify a Discovered Resource

Choose one of the discovered resources and inspect it with curl.

For example:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Inspect the JSON resource:

```bash
curl -i http://127.0.0.1:8000/api/status.json
```

Compare the HTTP response with the content of the corresponding file.

This verification step helps distinguish a genuinely accessible resource from an unexpected or misleading response.

---

## 9. Repeat the Scan with a Larger Wordlist

Now use a larger wordlist to test additional paths.

Create another wordlist:

```bash
cat > extended-scan.txt <<'EOF'
index.html
about.html
robots.txt
admin/
assets/
api/
api/status.json
backup/
backup/notes.txt
config
dashboard
login
register
uploads/
static/
missing-page
EOF
```

Run Dirsearch again:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000 \
  -w ~/dirsearch-labs/extended-scan.txt
```

Compare the results with your first scan.

Consider the following questions:

- Did the second wordlist discover additional resources?
- Were the additional resources expected?
- Did the larger wordlist generate more requests?
- Why can wordlist selection affect discovery results?

The purpose of this exercise is to understand how the quality and contents of a wordlist influence the results of a scan.

---

## 10. Practical Tasks

Complete these tasks independently.

### Task 1 — First Scan

- [ ] Start the local web server.
- [ ] Verify the target using curl.
- [ ] Create `first-scan.txt`.
- [ ] Execute your first Dirsearch scan.
- [ ] Identify the discovered paths.
- [ ] Identify the HTTP status codes.

### Task 2 — Result Verification

- [ ] Inspect `/admin/`.
- [ ] Inspect `/assets/`.
- [ ] Inspect `/api/`.
- [ ] Inspect `/backup/`.
- [ ] Compare the results with the webroot structure.

### Task 3 — Extended Wordlist

- [ ] Create `extended-scan.txt`.
- [ ] Add additional candidate paths.
- [ ] Execute a second scan.
- [ ] Compare both scan results.
- [ ] Identify which wordlist produced more useful discoveries.

---

## 11. Knowledge Check

Answer these questions without looking at the previous sections.

1. What does the `-u` option specify?
2. What does the `-w` option specify?
3. Why did we create a custom wordlist?
4. What does an HTTP `200` response indicate?
5. What does an HTTP `404` response indicate?
6. Why should a `403` response not automatically be ignored?
7. Does discovering `/api/` mean that every file inside it has been discovered?
8. Why can a larger wordlist generate more HTTP requests?
9. Does Dirsearch directly inspect the target's filesystem?
10. Why should discovered resources be verified?

---

## 12. Lab Completion Criteria

This lab is complete when:

- The local web server is running.
- You have created and used a custom wordlist.
- You have executed at least two Dirsearch scans.
- You understand the relationship between wordlist entries and HTTP requests.
- You can interpret basic HTTP status codes.
- You have compared scan results with the actual webroot structure.

**Expected Result:** You can perform a basic Dirsearch scan against a local web application and explain how its results are generated.

---

## 13. Next Lab

**Lab 04 — Target URL and Base Path**

In the next lab, you will investigate how target URLs and base paths affect directory discovery.

You will practice:

- Scanning a root URL.
- Scanning a specific application path.
- Understanding URL path boundaries.
- Comparing requests against different base paths.
- Avoiding incorrect target URL assumptions.

---

## 14. Official References

- [Dirsearch GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Options Reference](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Python HTTP Server Documentation](https://docs.python.org/3/library/http.server.html)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>