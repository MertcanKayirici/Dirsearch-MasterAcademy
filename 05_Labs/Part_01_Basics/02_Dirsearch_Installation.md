# Lab 02 — Dirsearch Installation

## 1. Lab Overview

In this lab, you will install Dirsearch and prepare it for the practical exercises in the Dirsearch Master Academy.

You will use the official Dirsearch repository and learn how to:

- Obtain the source code.
- Install the required dependencies.
- Run Dirsearch from its repository.
- Verify the installation.
- Inspect the available command-line options.
- Troubleshoot common installation problems.

**Difficulty:** Beginner

**Estimated Time:** 15–25 minutes

**Target:** Local Dirsearch installation

**Prerequisite:** Lab 01 — Lab Environment

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Identify the official Dirsearch repository.
2. Clone the project using Git.
3. Install Python dependencies.
4. Execute Dirsearch from the source directory.
5. Verify that the installation works.
6. Understand the difference between source-based and package-based installation.

---

## 3. Installation Requirements

Before installing Dirsearch, verify that the following tools are available.

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs Dirsearch |
| Git | Downloads the source repository |
| pip | Installs Python dependencies |
| Terminal | Executes installation commands |

### 3.1 Check Python

Linux / WSL:

```bash
python3 --version
```

Windows:

```powershell
python --version
```

Expected output example:

```text
Python 3.11.x
```

### 3.2 Check Git

```bash
git --version
```

Expected output example:

```text
git version 2.x.x
```

### 3.3 Check pip

Linux / WSL:

```bash
python3 -m pip --version
```

Windows:

```powershell
python -m pip --version
```

If these commands work, you can continue.

---

## 4. Clone the Official Repository

Dirsearch is an open-source project maintained on GitHub.

Official repository:

https://github.com/maurosoria/dirsearch

Navigate to the directory where you want to install Dirsearch.

Clone the repository:

```bash
git clone https://github.com/maurosoria/dirsearch.git --depth 1
```

Move into the project directory:

```bash
cd dirsearch
```

The `--depth 1` option creates a shallow clone containing the latest repository snapshot rather than the complete Git history.

### 4.1 Verify the Repository

Run:

```bash
git remote -v
```

Expected output should reference:

```text
https://github.com/maurosoria/dirsearch.git
```

Check the repository files:

```bash
ls
```

On Windows PowerShell:

```powershell
Get-ChildItem
```

You should see project files and directories, including:

```text
dirsearch.py
requirements.txt
config.ini
README.md
docs/
lib/
```

The exact repository layout may change between versions.

---

## 5. Install Python Dependencies

Navigate to the repository root if you are not already there.

Install the dependencies:

```bash
python3 -m pip install -r requirements.txt
```

On Windows:

```powershell
python -m pip install -r requirements.txt
```

This command reads `requirements.txt` and installs the Python packages required by the project.

Wait for the installation to complete.

### 5.1 Why Are Dependencies Necessary?

Dirsearch relies on external Python packages for functionality such as:

- HTTP communication.
- Asynchronous request handling.
- Terminal output.
- Configuration processing.
- Supporting application features.

The exact dependency list is maintained in the repository and can change between releases.

### 5.2 Optional: Use a Virtual Environment

A virtual environment isolates Python packages from other Python projects.

Create one:

```bash
python3 -m venv .venv
```

Activate it on Linux / WSL:

```bash
source .venv/bin/activate
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies inside the environment:

```bash
python -m pip install -r requirements.txt
```

When activated, your terminal usually displays the environment name:

```text
(.venv)
```

To leave the environment:

```bash
deactivate
```

**Recommendation:** Use a virtual environment when you want to keep the academy's Python dependencies isolated.

---

## 6. Run Dirsearch

From the repository root, execute:

```bash
python3 dirsearch.py -h
```

On Windows:

```powershell
python dirsearch.py -h
```

If the installation is successful, Dirsearch displays its command-line help.

For extended help:

```bash
python3 dirsearch.py -hh
```

The extended help provides additional information about available options.

### 6.1 Understand the Entry Point

The main executable file is:

```text
dirsearch.py
```

It acts as the command-line entry point.

When you execute:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000
```

Python starts the Dirsearch application and passes the supplied arguments to it.

---

## 7. Verify the Installation Version

Use:

```bash
python3 dirsearch.py --version
```

If the installed version supports the option, it should display the current version.

You can also inspect the repository's Git state:

```bash
git log -1 --oneline
```

This shows the latest commit available in your local clone.

Remember that a Git commit identifier and an application version are different things.

---

## 8. Optional: Install Dirsearch Using pip

Dirsearch can also be installed directly from its GitHub repository:

```bash
python3 -m pip install git+https://github.com/maurosoria/dirsearch.git
```

After installation, you can execute:

```bash
dirsearch -h
```

On Windows:

```powershell
dirsearch -h
```

### 8.1 Source Installation vs Package Installation

| Method | Execution | Main Advantage |
|---|---|---|
| Git clone | `python3 dirsearch.py` | Direct access to source code |
| pip from GitHub | `dirsearch` | Convenient command-line execution |

For this academy, the Git clone method is recommended because it makes the project structure and source code accessible for later lessons.

Avoid installing multiple copies without understanding which executable your terminal is using.

---

## 9. Installation Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `python3: command not found` | Python is not available under that command | Try `python` or install Python |
| `git: command not found` | Git is not installed | Install Git |
| `No module named ...` | Dependencies are missing | Install `requirements.txt` |
| `Permission denied` | Insufficient directory permissions | Use a writable directory |
| `pip is not recognized` | pip is unavailable through PATH | Use `python -m pip` |
| `dirsearch: command not found` | Installation directory is not in PATH | Run `python3 dirsearch.py` from the repository |
| Dependency installation fails | Python or package compatibility issue | Check the error and supported Python version |

### 9.1 Missing Python Module

If Dirsearch reports:

```text
ModuleNotFoundError: No module named 'example'
```

Do not immediately install a random package by guessing its name.

First, run:

```bash
python3 -m pip install -r requirements.txt
```

Then retry the command.

### 9.2 Verify Which Executable Is Running

Linux / WSL:

```bash
which dirsearch
```

Windows PowerShell:

```powershell
Get-Command dirsearch
```

This helps identify which installed command your terminal is resolving.

---

## 10. Practical Installation Checklist

Complete each task before moving to the next lab.

### Task 1 — Requirements

- [ ] Verify Python.
- [ ] Verify Git.
- [ ] Verify pip.

### Task 2 — Repository

- [ ] Clone the official Dirsearch repository.
- [ ] Navigate into the repository.
- [ ] Inspect the project files.
- [ ] Verify the Git remote.

### Task 3 — Dependencies

- [ ] Install dependencies using `requirements.txt`.
- [ ] Optionally create a virtual environment.
- [ ] Confirm that dependency installation completes.

### Task 4 — Execution

- [ ] Run `python3 dirsearch.py -h`.
- [ ] Run `python3 dirsearch.py -hh`.
- [ ] Check the version.
- [ ] Inspect the latest Git commit.

---

## 11. Knowledge Check

Answer these questions without looking at the previous sections.

1. What is the official Dirsearch GitHub repository?
2. Which command clones the repository?
3. What is the purpose of `requirements.txt`?
4. Why might you use a Python virtual environment?
5. Which file acts as the main command-line entry point?
6. What is the difference between `-h` and `-hh`?
7. What is the difference between source-based installation and pip installation?
8. Why should you verify which executable your terminal is running?

---

## 12. Lab Completion Criteria

This lab is complete when:

- Python, Git, and pip are available.
- The official repository has been cloned.
- Required Python dependencies have been installed.
- Dirsearch starts successfully.
- You can display the basic and extended help output.
- You understand the installation structure.

**Expected Result:** A working Dirsearch installation ready for local scanning exercises.

---

## 13. Next Lab

**Lab 03 — First Dirsearch Scan**

In the next lab, you will:

- Start the local web server from Lab 01.
- Execute your first Dirsearch scan.
- Understand the basic target option.
- Observe HTTP status codes in the results.
- Compare discovered paths with the actual lab directory structure.

---

## 14. Official References

- [Dirsearch GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Official Installation Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Python Virtual Environments](https://docs.python.org/3/library/venv.html)
- [Python pip Documentation](https://pip.pypa.io/en/stable/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>