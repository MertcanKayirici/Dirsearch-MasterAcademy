

# Dirsearch Installation

## 1. Introduction

Before using Dirsearch, you need to prepare a working environment and install the required dependencies.

Dirsearch is an open-source web path discovery tool written in Python. It can be installed from its official GitHub repository or through Python's package installation system.

In this lesson, you will learn:

- Dirsearch system requirements.
- How to install Python.
- How to clone the official repository.
- How to install Dirsearch using pip.
- How to verify the installation.
- How to run your first basic command.
- How to troubleshoot common installation problems.

All installation and testing exercises should be performed on your own machine or in an environment you are authorized to use.

## 2. System Requirements

Before installing Dirsearch, make sure your environment meets the requirements.

### 2.1 Python

The current official Dirsearch project requires **Python 3.11 or newer**.

Check your installed Python version:

```bash
python3 --version
```

On Windows, you can also use:

```powershell
python --version
```

Example output:

```text
Python 3.12.4
```

If your installed version is older than the required version, install a supported Python release before continuing.

### 2.2 Git

Git is required if you want to clone the official repository.

Check whether Git is installed:

```bash
git --version
```

Example output:

```text
git version 2.45.1
```

If Git is not installed, download it from:

[Git Official Website](https://git-scm.com/)

### 2.3 Operating System

Dirsearch is a Python-based application and supports common development environments.

You can use it on:

- Linux
- Windows
- macOS

The exact installation process may differ depending on your operating system and Python environment.

## 3. Installation Methods

There are multiple ways to install Dirsearch.

The two common approaches are:

1. Cloning the official GitHub repository.
2. Installing directly from the GitHub repository using pip.

For this academy, we will primarily use the repository installation method because it provides access to the source code, documentation, and project structure.

## 4. Method 1 — Clone the Official Repository

### Step 1 — Open a Terminal

Open your terminal application.

Examples:

| Operating System | Terminal |
|---|---|
| Linux | Terminal |
| Windows | PowerShell or Windows Terminal |
| macOS | Terminal |

### Step 2 — Clone the Repository

Run:

```bash
git clone https://github.com/maurosoria/dirsearch.git --depth 1
```

This command downloads the latest available repository snapshot from the official project.

The `--depth 1` option creates a shallow clone containing the latest commit rather than the full Git history.

### Step 3 — Enter the Project Directory

```bash
cd dirsearch
```

### Step 4 — Inspect the Project Files

List the directory contents:

Linux/macOS:

```bash
ls
```

Windows PowerShell:

```powershell
Get-ChildItem
```

You should find project files and directories, including:

```text
dirsearch/
├── dirsearch.py
├── config.ini
├── requirements.txt
├── README.md
├── docs/
└── ...
```

The exact repository structure may change between releases.

### Step 5 — Run Dirsearch

Execute:

```bash
python3 dirsearch.py -h
```

On Windows, you may use:

```powershell
python dirsearch.py -h
```

If the installation is working, Dirsearch should display its help information.

## 5. Method 2 — Install Using pip

You can also install Dirsearch directly from the official GitHub repository using pip.

Run:

```bash
pip3 install git+https://github.com/maurosoria/dirsearch.git
```

After installation, execute:

```bash
dirsearch -h
```

This method installs the project as a Python package and makes its command-line entry point available when the installation environment is configured correctly.

### 5.1 Why Use pip?

Using pip can be convenient when:

- You want a package-based installation.
- You do not need to work directly with the repository.
- You want to manage the installation through Python's package system.

However, cloning the repository is useful for learning because it allows you to inspect the source code and documentation.

## 6. Using a Python Virtual Environment

A Python virtual environment provides an isolated environment for Python packages.

It helps prevent dependency conflicts between different projects.

Using a virtual environment is recommended when working with Python-based security tools.

### 6.1 Create a Virtual Environment

From the cloned repository directory:

```bash
python3 -m venv .venv
```

On Windows:

```powershell
python -m venv .venv
```

### 6.2 Activate the Environment

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

After activation, your terminal should indicate that the virtual environment is active.

Example:

```text
(.venv) user@machine:~/dirsearch$
```

### 6.3 Install Dependencies

With the virtual environment activated, install the project requirements:

```bash
python -m pip install -r requirements.txt
```

This installs the dependencies listed by the repository.

### 6.4 Run Dirsearch

```bash
python dirsearch.py -h
```

If the help output appears, the tool is ready for basic use.

**Note:** The virtual environment isolates Python packages. It does not replace the need to install Python itself.

## 7. Verifying the Installation

After installing Dirsearch, verify that it works correctly.

### 7.1 Display the Version

Use:

```bash
python3 dirsearch.py --version
```

If you installed Dirsearch through pip, use:

```bash
dirsearch --version
```

### 7.2 Display Basic Help

```bash
python3 dirsearch.py -h
```

### 7.3 Display Full Help

```bash
python3 dirsearch.py -hh
```

The full help output provides more detailed information about available options.

### 7.4 Check the Python Environment

You can inspect the Python executable:

```bash
python3 -c "import sys; print(sys.executable)"
```

This helps identify which Python installation is being used.

## 8. Your First Dirsearch Command

Once Dirsearch is installed, you can run a basic discovery command.

For a local web application running on port 8000:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/
```

This command specifies:

| Component | Meaning |
|---|---|
| `python3` | Runs the Python interpreter |
| `dirsearch.py` | Executes the Dirsearch script |
| `-u` | Specifies the target URL |
| `http://127.0.0.1:8000/` | Defines the local target |

The target must be a running web service for the request to produce meaningful results.

If you do not have a local web application running, you can postpone this practical command until a later lab.

## 9. Understanding the Installation Directory

When you clone Dirsearch, you receive more than just the executable script.

The repository contains project files, configuration, documentation, and other components.

Common elements include:

| File or Directory | Purpose |
|---|---|
| `dirsearch.py` | Main command-line entry point |
| `config.ini` | Configuration file |
| `requirements.txt` | Python dependency list |
| `README.md` | Project overview and instructions |
| `docs/` | Official documentation |
| `tests/` | Project tests, when included in the repository |

The exact contents may change as the project evolves.

Understanding the repository structure will make it easier to troubleshoot problems and explore Dirsearch in later lessons.

## 10. Updating Dirsearch

If you installed Dirsearch by cloning the repository, you can update your local copy using Git.

First, enter the repository directory:

```bash
cd dirsearch
```

Then update the repository:

```bash
git pull
```

This retrieves changes from the configured remote branch.

If you installed Dirsearch using pip, update it from the official GitHub repository with:

```bash
pip3 install --upgrade git+https://github.com/maurosoria/dirsearch.git
```

When using a virtual environment, activate it before updating the installation.

**Important:** If you have made local modifications to the repository, review your Git status before pulling changes.

## 11. Common Installation Problems

Installation problems can occur because of Python versions, dependency conflicts, permissions, or environment configuration.

### 11.1 Python Command Not Found

Example:

```text
python3: command not found
```

Possible causes:

- Python is not installed.
- Python is not available in the system PATH.
- Your operating system uses a different executable name.

Check:

```bash
python --version
```

On Windows, you can also try:

```powershell
py --version
```

### 11.2 Unsupported Python Version

If your Python version is older than the project's requirement, installation may fail.

Check:

```bash
python3 --version
```

Install a supported Python version and ensure that your terminal uses it.

### 11.3 Git Command Not Found

Example:

```text
git: command not found
```

Install Git and reopen your terminal.

Then verify:

```bash
git --version
```

### 11.4 Dependency Installation Errors

If pip reports dependency installation problems, try updating pip:

```bash
python -m pip install --upgrade pip
```

Then install the dependencies again:

```bash
python -m pip install -r requirements.txt
```

Make sure the correct virtual environment is activated.

### 11.5 Permission Errors

Permission errors may occur when installing packages into protected system directories.

A virtual environment is usually a better solution than installing Python packages globally.

Create and activate an isolated environment before installing dependencies.

### 11.6 Command Not Found After pip Installation

If the `dirsearch` command is unavailable after installation, possible causes include:

- The Python Scripts directory is not in PATH.
- The package was installed in a different Python environment.
- The virtual environment is not activated.

Check which Python executable is active:

```bash
python -c "import sys; print(sys.executable)"
```

Also inspect the package installation:

```bash
python -m pip show dirsearch
```

## 12. Practical Exercise

Complete the following tasks on your own machine.

### Exercise 1 — Check Requirements

Run:

```bash
python3 --version
git --version
```

Record the versions displayed by your terminal.

### Exercise 2 — Clone Dirsearch

Clone the official repository:

```bash
git clone https://github.com/maurosoria/dirsearch.git --depth 1
```

Enter the directory:

```bash
cd dirsearch
```

### Exercise 3 — Inspect the Repository

List the files and identify:

- The main Python entry point.
- The dependency file.
- The configuration file.
- The documentation directory.

### Exercise 4 — Verify Dirsearch

Run:

```bash
python3 dirsearch.py -h
```

Then:

```bash
python3 dirsearch.py -hh
```

Observe the difference between the basic and full help outputs.

### Exercise 5 — Prepare a Virtual Environment

Create and activate a virtual environment.

Install the project dependencies and verify that Dirsearch still runs.

## 13. Knowledge Check

**1. What is the minimum Python version required by the current official Dirsearch project?**

A. Python 3.8

B. Python 3.9

C. Python 3.10

D. Python 3.11

**2. Which command clones the official Dirsearch repository?**

A. `git install dirsearch`

B. `git clone https://github.com/maurosoria/dirsearch.git --depth 1`

C. `python install dirsearch`

D. `pip clone dirsearch`

**3. Which command displays basic help information?**

A. `python3 dirsearch.py -h`

B. `python3 dirsearch.py -install`

C. `python3 dirsearch.py -start`

D. `python3 dirsearch.py -run`

**4. What is the primary purpose of a Python virtual environment?**

A. Encrypt HTTP requests.

B. Discover web directories.

C. Isolate Python packages and dependencies.

D. Replace the Python interpreter.

**5. Which file commonly contains Python dependency requirements?**

A. `README.md`

B. `requirements.txt`

C. `LICENSE`

D. `SECURITY.md`

**6. Which command updates a cloned repository from its configured remote?**

A. `git update`

B. `git refresh`

C. `git pull`

D. `git install`

**7. What does the `-u` option specify in a basic Dirsearch command?**

A. The target URL.

B. The username.

C. The update channel.

D. The user-agent header.

## 14. Key Takeaways

- Dirsearch is a Python-based web content discovery tool.
- The current official project requires Python 3.11 or newer.
- Git can be used to clone the official repository.
- Dirsearch can also be installed directly from GitHub using pip.
- Python virtual environments help isolate dependencies.
- The `-h` option displays basic help.
- The `-hh` option displays full help.
- The target URL is specified using the `-u` option.
- Git can update a cloned repository through `git pull`.
- Correct environment configuration makes troubleshooting easier.

## 15. References

- [Dirsearch Official GitHub Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch Official Installation Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/installation.md)
- [Dirsearch Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Python Official Documentation](https://docs.python.org/3/)
- [Python Virtual Environments](https://docs.python.org/3/library/venv.html)
- [Git Official Documentation](https://git-scm.com/doc)

## 16. Next Lesson

Continue to:

[06 — Dirsearch Architecture](06_Dirsearch_Architecture.md)

In the next lesson, you will explore how Dirsearch is organized internally, how its main components work together, and how the tool processes discovery operations.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

