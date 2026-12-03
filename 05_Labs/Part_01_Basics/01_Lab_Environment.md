# Lab 01 — Lab Environment

## 1. Lab Overview

This lab establishes the local environment that will be used throughout the Dirsearch Master Academy practical exercises.

Before performing directory and file discovery, you need:

- A working Python environment.
- A correctly installed Dirsearch instance.
- A local web server to scan.
- A predictable directory structure containing test files.
- A terminal for executing commands and inspecting results.

All exercises in this lab use a local web application running on your own machine.

**Target:** `http://127.0.0.1:8000`

**Difficulty:** Beginner

**Estimated Time:** 20–30 minutes

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Understand the components of a local Dirsearch lab.
2. Prepare a dedicated workspace.
3. Create a sample web application directory structure.
4. Start a local HTTP server.
5. Verify that the server is accessible.
6. Identify the target URL and its base path.
7. Understand why local testing is useful for learning web content discovery.

---

## 3. Lab Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows, Linux, or WSL Ubuntu |
| Python | Python 3.11 or later |
| Dirsearch | Current installed version |
| Terminal | PowerShell, CMD, Bash, or WSL Terminal |
| Web Server | Python HTTP server |
| Network | Localhost access |
| Browser | Any modern browser |

### 3.1 Verify Python

Run:

```bash
python3 --version
```

On Windows, you can also use:

```powershell
python --version
```

Expected output example:

```text
Python 3.11.x
```

The exact version may differ as long as it satisfies the current Dirsearch requirements.

### 3.2 Verify Dirsearch

If you cloned the official repository, navigate to its directory:

```bash
cd dirsearch
```

Run:

```bash
python3 dirsearch.py -h
```

If the help output appears, Dirsearch can be executed.

For an extended list of options:

```bash
python3 dirsearch.py -hh
```

If Dirsearch is installed as a command:

```bash
dirsearch -h
```

---

## 4. Create the Lab Workspace

Create a dedicated directory for the practical exercises.

```bash
mkdir -p ~/dirsearch-labs
cd ~/dirsearch-labs
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\dirsearch-labs"
Set-Location "$HOME\dirsearch-labs"
```

This directory will contain the local web application and any lab-related files.

Recommended structure:

```text
dirsearch-labs/
└── lab-webroot/
    ├── index.html
    ├── about.html
    ├── robots.txt
    ├── admin/
    │   └── index.html
    ├── assets/
    │   └── style.css
    ├── api/
    │   └── status.json
    └── backup/
        └── notes.txt
```

---

## 5. Create the Sample Web Application

Create the webroot directory:

```bash
mkdir -p lab-webroot/admin
mkdir -p lab-webroot/assets
mkdir -p lab-webroot/api
mkdir -p lab-webroot/backup
```

Create the homepage:

```bash
cat > lab-webroot/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Dirsearch Training Lab</title>
</head>
<body>
    <h1>Welcome to the Dirsearch Training Lab</h1>
    <p>This is a local environment for authorized security training.</p>
</body>
</html>
EOF
```

Create an additional page:

```bash
cat > lab-webroot/about.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>About</title>
</head>
<body>
    <h1>About This Lab</h1>
    <p>This page is part of the sample application.</p>
</body>
</html>
EOF
```

Create the admin page:

```bash
cat > lab-webroot/admin/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Admin Training Page</title>
</head>
<body>
    <h1>Admin Area</h1>
    <p>This is a simulated administrative page.</p>
</body>
</html>
EOF
```

Create a stylesheet:

```bash
cat > lab-webroot/assets/style.css <<'EOF'
body {
    font-family: Arial, sans-serif;
    margin: 40px;
}
EOF
```

Create a JSON resource:

```bash
cat > lab-webroot/api/status.json <<'EOF'
{
    "application": "Dirsearch Training Lab",
    "status": "running",
    "environment": "local"
}
EOF
```

Create a text resource:

```bash
cat > lab-webroot/backup/notes.txt <<'EOF'
This is a sample text file for directory discovery exercises.
EOF
```

Create a robots file:

```bash
cat > lab-webroot/robots.txt <<'EOF'
User-agent: *
Disallow: /admin/
Disallow: /backup/
EOF
```

These are intentionally created training resources. They do not contain real credentials or sensitive information.

### Windows PowerShell Alternative

If you are using PowerShell, create the same directory structure:

```powershell
New-Item -ItemType Directory -Force lab-webroot/admin
New-Item -ItemType Directory -Force lab-webroot/assets
New-Item -ItemType Directory -Force lab-webroot/api
New-Item -ItemType Directory -Force lab-webroot/backup
```

You can create each file using `Set-Content`:

```powershell
Set-Content lab-webroot/index.html '<h1>Dirsearch Training Lab</h1>'
Set-Content lab-webroot/about.html '<h1>About This Lab</h1>'
Set-Content lab-webroot/admin/index.html '<h1>Admin Area</h1>'
Set-Content lab-webroot/assets/style.css 'body { font-family: Arial; }'
Set-Content lab-webroot/api/status.json '{"application":"Dirsearch Training Lab","status":"running"}'
Set-Content lab-webroot/backup/notes.txt 'Sample backup directory resource.'
Set-Content lab-webroot/robots.txt 'User-agent: *`nDisallow: /admin/`nDisallow: /backup/'
```

---

## 6. Start the Local Web Server

Navigate into the webroot directory:

```bash
cd ~/dirsearch-labs/lab-webroot
```

Start Python's built-in HTTP server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Expected output:

```text
Serving HTTP on 127.0.0.1 port 8000
```

The local web server is now listening on port `8000`.

<blockquote>
  **Important:** Keep this terminal open while performing the exercises. The server runs in the foreground and stops when you terminate the process with `Ctrl+C`.
</blockquote>

---

## 7. Verify the Web Server

Open a browser and visit:

```text
http://127.0.0.1:8000
```

You should see:

```text
Welcome to the Dirsearch Training Lab
```

Test an additional page:

```text
http://127.0.0.1:8000/about.html
```

Test the admin directory:

```text
http://127.0.0.1:8000/admin/
```

Test the JSON resource:

```text
http://127.0.0.1:8000/api/status.json
```

You should be able to access each resource.

### Verify Using curl

If `curl` is installed, run:

```bash
curl -i http://127.0.0.1:8000/
```

Check a specific resource:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

The response should contain an HTTP status code and the requested resource content.

---

## 8. Understand the Lab Architecture

The lab environment consists of three main components:

| Component | Responsibility |
|---|---|
| Dirsearch | Sends HTTP requests and discovers available paths |
| Python HTTP Server | Hosts the sample web application |
| Lab Webroot | Contains the directories and files being discovered |

The request flow:

```text
Dirsearch
    |
    | HTTP Requests
    v
127.0.0.1:8000
    |
    v
Python HTTP Server
    |
    v
lab-webroot/
    |
    v
HTTP Responses
    |
    v
Dirsearch Results
```

Dirsearch does not directly inspect the local filesystem. It discovers resources by sending HTTP requests to the web server and analyzing the responses.

---

## 9. Lab Tasks

Complete the following tasks before moving to the next lab.

### Task 1 — Environment Verification

- [ ] Verify your Python version.
- [ ] Verify that Dirsearch starts successfully.
- [ ] Create the `dirsearch-labs` workspace.

### Task 2 — Webroot Preparation

- [ ] Create the `lab-webroot` directory.
- [ ] Create the `admin` directory.
- [ ] Create the `assets` directory.
- [ ] Create the `api` directory.
- [ ] Create the `backup` directory.
- [ ] Create the sample HTML, CSS, JSON, and TXT files.

### Task 3 — Server Verification

- [ ] Start the Python HTTP server on port `8000`.
- [ ] Open `http://127.0.0.1:8000` in your browser.
- [ ] Open `/about.html`.
- [ ] Open `/admin/`.
- [ ] Open `/api/status.json`.
- [ ] Retrieve `/robots.txt` using curl.

### Task 4 — Understand the Environment

Answer these questions:

1. Which component hosts the sample web application?
2. What is the target URL?
3. Which port is the web server using?
4. What is the purpose of the `lab-webroot` directory?
5. Does Dirsearch directly read files from the server's filesystem?
6. Why should you keep the web server running during the exercises?

---

## 10. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `python3` command not found | Python is not installed or not in PATH | Install Python or use the appropriate executable |
| Port 8000 is already in use | Another process is using the port | Stop the conflicting process or select another port |
| Browser cannot connect | Server is not running | Start the Python HTTP server |
| `404 Not Found` | Incorrect resource path | Verify the directory and filename |
| Dirsearch command not found | Dirsearch is not installed as a global command | Run `python3 dirsearch.py` from the repository |
| Permission denied | Insufficient directory permissions | Check workspace permissions |

To use another port, for example `8080`:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

The corresponding target URL becomes:

```text
http://127.0.0.1:8080
```

---

## 11. Lab Completion Criteria

This lab is complete when:

- Python and Dirsearch are available.
- The local webroot structure has been created.
- The Python HTTP server starts successfully.
- The homepage and sample resources are accessible.
- You understand the relationship between Dirsearch, the web server, and the target application.

**Expected Result:** A working local web application that can be used as the target for the upcoming Dirsearch exercises.

---

## 12. Next Lab

**Lab 02 — Dirsearch Installation**

In the next lab, you will:

- Install Dirsearch from the official repository.
- Understand the available installation methods.
- Verify the installed version.
- Inspect the command-line help.
- Confirm that Dirsearch is ready for practical scanning.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>