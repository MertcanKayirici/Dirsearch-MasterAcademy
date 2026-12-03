# Lab 04 — Target URL and Base Path

## 1. Lab Overview

In this lab, you will learn how target URLs and base paths influence Dirsearch scans.

A web application does not always run directly from the root of a domain. It may be hosted inside a subdirectory.

For example:

```text
https://example.com/
https://example.com/app/
https://example.com/portal/
```

These URLs represent different starting locations.

You will use your local training environment to understand how Dirsearch handles paths and how to select the correct target URL.

**Difficulty:** Beginner

**Estimated Time:** 20–30 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 01 — Lab Environment
- Lab 02 — Dirsearch Installation
- Lab 03 — First Dirsearch Scan

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Understand the structure of a target URL.
2. Distinguish between a domain root and a base path.
3. Scan a web application hosted in a subdirectory.
4. Understand how the target URL affects generated requests.
5. Identify incorrect target URL assumptions.
6. Verify discovered paths using HTTP requests.

---

## 3. Understand the Target URL Structure

A URL can contain several components.

Example:

```text
https://example.com/app/admin/
```

| Component | Value | Description |
|---|---|---|
| Scheme | `https` | Communication protocol |
| Host | `example.com` | Target hostname |
| Base Path | `/app/` | Application location |
| Additional Path | `admin/` | Resource or directory being requested |

The complete URL tells Dirsearch where to send its HTTP requests.

### 3.1 Root URL

A root URL points to the beginning of a website:

```text
http://127.0.0.1:8000/
```

A root-level scan tests paths relative to that location.

Example:

```text
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/api/
http://127.0.0.1:8000/backup/
```

### 3.2 Subdirectory URL

A subdirectory URL points to an application hosted below the website root:

```text
http://127.0.0.1:8000/portal/
```

Paths discovered relative to this target may include:

```text
http://127.0.0.1:8000/portal/admin/
http://127.0.0.1:8000/portal/api/
http://127.0.0.1:8000/portal/backup/
```

The base path changes where the wordlist entries are tested.

---

## 4. Prepare a Subdirectory-Based Application

In this exercise, you will create a second application inside the existing local webroot.

Navigate to your lab directory:

```bash
cd ~/dirsearch-labs
```

Create the following directories:

```bash
mkdir -p lab-webroot/portal/admin
mkdir -p lab-webroot/portal/api
mkdir -p lab-webroot/portal/assets
```

Create the portal homepage:

```bash
cat > lab-webroot/portal/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Portal Application</title>
</head>
<body>
    <h1>Portal Application</h1>
    <p>This application is hosted under the portal base path.</p>
</body>
</html>
EOF
```

Create the admin page:

```bash
cat > lab-webroot/portal/admin/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Portal Admin</title>
</head>
<body>
    <h1>Portal Admin Area</h1>
</body>
</html>
EOF
```

Create the API resource:

```bash
cat > lab-webroot/portal/api/status.json <<'EOF'
{
    "application": "Portal",
    "status": "running"
}
EOF
```

Create a stylesheet:

```bash
cat > lab-webroot/portal/assets/style.css <<'EOF'
body {
    font-family: Arial, sans-serif;
}
EOF
```

Your webroot should now contain:

```text
lab-webroot/
├── index.html
├── about.html
├── robots.txt
├── admin/
├── assets/
├── api/
├── backup/
└── portal/
    ├── index.html
    ├── admin/
    │   └── index.html
    ├── api/
    │   └── status.json
    └── assets/
        └── style.css
```

---

## 5. Start the Local Web Server

If the server from the previous lab is still running, you can continue using it.

Otherwise, start it again:

```bash
cd ~/dirsearch-labs/lab-webroot
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running.

Verify the portal homepage:

```bash
curl -i http://127.0.0.1:8000/portal/
```

Verify the portal admin page:

```bash
curl -i http://127.0.0.1:8000/portal/admin/
```

Verify the portal API resource:

```bash
curl -i http://127.0.0.1:8000/portal/api/status.json
```

All three resources should be accessible.

---

## 6. Scan the Root URL

First, scan the root of the web application.

Navigate to the Dirsearch repository:

```bash
cd ~/dirsearch
```

Execute:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/first-scan.txt
```

### Expected Discovery

Your wordlist contains entries such as:

```text
admin/
assets/
api/
backup/
```

Dirsearch tests these paths relative to the root target.

Example requests:

```text
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/assets/
http://127.0.0.1:8000/api/
http://127.0.0.1:8000/backup/
```

The portal application is not directly tested as an individual entry unless `portal/` is included in your wordlist.

---

## 7. Scan the Portal Base Path

Now scan the application hosted under `/portal/`.

Execute:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/portal/ \
  -w ~/dirsearch-labs/first-scan.txt
```

The wordlist entries are now tested relative to the portal base path.

Example requests:

```text
http://127.0.0.1:8000/portal/admin/
http://127.0.0.1:8000/portal/assets/
http://127.0.0.1:8000/portal/api/
http://127.0.0.1:8000/portal/backup/
```

The same wordlist can therefore produce different results depending on the target URL.

### 7.1 Compare the Two Scans

| Scan | Target | Example Request |
|---|---|---|
| Root scan | `http://127.0.0.1:8000/` | `/admin/` |
| Portal scan | `http://127.0.0.1:8000/portal/` | `/portal/admin/` |

**Important:** A base path is not just descriptive information. It changes the location against which candidate paths are tested.

---

## 8. Build a Dedicated Portal Wordlist

Create a wordlist specifically for the portal application:

```bash
cat > ~/dirsearch-labs/portal-wordlist.txt <<'EOF'
index.html
admin/
api/
api/status.json
assets/
assets/style.css
dashboard
login
config.json
EOF
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/portal/ \
  -w ~/dirsearch-labs/portal-wordlist.txt
```

Review the results.

Identify which entries correspond to real resources and which entries are expected to return `404`.

This exercise demonstrates why target selection and wordlist design should be considered together.

---

## 9. Test URL Path Boundaries

Compare these three target URLs:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/portal/
http://127.0.0.1:8000/portal/admin/
```

Each target represents a different starting location.

For example, if your wordlist contains:

```text
index.html
api/
assets/
```

Then the candidate paths are relative to the selected target.

| Target URL | Candidate Path |
|---|---|
| `/` | `/index.html` |
| `/portal/` | `/portal/index.html` |
| `/portal/admin/` | `/portal/admin/index.html` |

Run a scan against the deepest base path:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/portal/admin/ \
  -w ~/dirsearch-labs/portal-wordlist.txt
```

Compare the output with the previous scans.

Do not assume that a root-level scan automatically explores every application subdirectory.

---

## 10. Common Target URL Mistakes

| Mistake | Explanation |
|---|---|
| Scanning only the domain root | Applications may exist under separate paths |
| Ignoring an application base path | Requests may be sent to the wrong location |
| Assuming every directory is automatically scanned | Recursive discovery requires separate configuration |
| Confusing a directory URL with a file URL | `/portal/` and `/portal/index.html` are different targets |
| Using an incorrect scheme | HTTP and HTTPS are different connection protocols |
| Forgetting the target port | A service may run on a non-standard port |
| Assuming root discovery covers nested applications | A wordlist entry must match the path being tested |

---

## 11. Practical Tasks

### Task 1 — Root Target

- [ ] Start the local web server.
- [ ] Scan `http://127.0.0.1:8000/`.
- [ ] Identify the root-level discoveries.
- [ ] Record the status codes.

### Task 2 — Portal Target

- [ ] Create the portal application structure.
- [ ] Verify `/portal/` using curl.
- [ ] Scan `http://127.0.0.1:8000/portal/`.
- [ ] Identify the portal discoveries.
- [ ] Compare the results with the root scan.

### Task 3 — Nested Target

- [ ] Scan `http://127.0.0.1:8000/portal/admin/`.
- [ ] Observe how the base path changes the generated requests.
- [ ] Verify one discovered resource manually.

### Task 4 — Analysis

- [ ] Explain the difference between root and subdirectory scans.
- [ ] Explain why the same wordlist can produce different results.
- [ ] Identify which target URL is appropriate for the portal application.

---

## 12. Knowledge Check

Answer these questions:

1. What is a base path?
2. What is the difference between `/` and `/portal/`?
3. How does the target URL influence generated requests?
4. Why might a root-level scan fail to discover a resource inside a nested application?
5. Does Dirsearch automatically scan every subdirectory?
6. What is the difference between `/portal/` and `/portal/admin/` as scan targets?
7. Why should you verify the target URL before starting a scan?
8. How can the same wordlist produce different results against different base paths?

---

## 13. Lab Completion Criteria

This lab is complete when:

- You have created a nested portal application.
- You can access the portal through the local web server.
- You have scanned the root URL.
- You have scanned the portal base path.
- You have compared root and nested scan results.
- You understand how target URLs affect path generation.

**Expected Result:** You can select the correct target URL for a web application and explain how its base path influences Dirsearch discovery.

---

## 14. Next Lab

**Lab 05 — Basic Wordlist Usage**

In the next lab, you will explore how wordlists control directory and file discovery.

You will practice:

- Selecting built-in wordlists.
- Creating custom wordlists.
- Comparing small and large wordlists.
- Understanding wordlist quality.
- Observing how candidate paths affect scan results.

---

## 15. Official References

- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch Options Reference](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [MDN — URI Paths](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Path)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>