# Lab 36 — HTB Web Enumeration Workflow

## 1. Lab Overview

In this lab, you will apply Dirsearch in a Hack The Box (HTB) training environment.

You will work with a machine assigned to your HTB account and perform a structured web content discovery assessment.

Unlike the previous TryHackMe lab, this exercise introduces the HTB connection environment, including Pwnbox and OpenVPN access.

You will learn how to:

- Understand the HTB lab environment.
- Connect to an assigned HTB machine.
- Identify the target IP address.
- Verify an available web service.
- Inspect the application manually.
- Establish an HTTP response baseline.
- Prepare a focused wordlist.
- Perform basic content discovery.
- Discover files using extension handling.
- Investigate nested directories.
- Interpret authentication-related responses.
- Identify potential false positives.
- Manually verify discovered resources.
- Generate and document scan reports.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Platform:** Hack The Box

**Main Tool:** Dirsearch

**Supporting Tools:** Pwnbox, OpenVPN, curl, browser Developer Tools

**Target:** An active HTB machine or an explicitly authorized HTB Academy target.

### Learning Objectives

By the end of this lab, you should be able to:

- Distinguish Pwnbox from the target machine.
- Connect to the appropriate HTB network.
- Identify the currently assigned target IP.
- Verify HTTP and HTTPS services.
- Inspect web application behavior.
- Establish a reliable baseline.
- Perform controlled Dirsearch scans.
- Select relevant extensions and wordlists.
- Analyze HTTP response behavior.
- Verify discovered resources manually.
- Save and interpret scan reports.
- Document your findings professionally.

### Authorization Requirement

Only interact with machines and services that HTB explicitly assigns to your account or that are otherwise within your authorized training scope.

Do not scan:

- The public Hack The Box website.
- Other users' machines.
- Unassigned public IP addresses.
- Infrastructure outside the assigned lab.
- Any third-party service that is not explicitly authorized.

This lab focuses on content discovery, not exploitation or privilege escalation.

---

## 2. Understanding the HTB Environment

Hack The Box provides several training environments.

For this exercise, you will use a standalone machine or an Academy target that provides an accessible web application.

### 2.1 HTB Machines

HTB Machines are standalone targets designed to provide practical security training.

Depending on the machine, you may encounter:

- Linux web servers.
- Windows web servers.
- PHP applications.
- CMS platforms.
- Custom web applications.
- Administrative interfaces.
- Static resources.
- Application-specific directories.

The machine's assigned IP address is the destination for your assessment.

### 2.2 Pwnbox

Pwnbox is a browser-based Linux environment provided by HTB.

It is based on Parrot Security and includes commonly used security tools.

You can use Pwnbox to:

- Run Dirsearch.
- Execute curl requests.
- Inspect HTTP responses.
- Manage wordlists.
- Save reports.
- Communicate with assigned HTB targets.

Pwnbox is your attack environment, not the target.

### 2.3 OpenVPN

You can also connect to HTB using your own Linux environment through an HTB-provided OpenVPN configuration.

This allows your local machine to communicate with the assigned training network.

The general connection process is:

1. Select the correct HTB lab category.
2. Download the appropriate VPN configuration.
3. Connect using OpenVPN.
4. Wait for the connection to initialize.
5. Start your assigned target.
6. Verify connectivity.

Example:

```bash
sudo openvpn /path/to/your-htb-configuration.ovpn
```

Wait for:

```text
Initialization Sequence Completed
```

Keep the VPN process running while you use the connection.

### 2.4 Pwnbox vs. OpenVPN

| Feature | Pwnbox | OpenVPN |
|---|---|---|
| Environment | Browser-based Linux | Your own machine |
| Tool installation | Common tools preinstalled | You manage tools |
| Network access | Integrated with HTB | Through VPN |
| Local file access | Pwnbox filesystem | Your own filesystem |
| Setup | Start Pwnbox | Configure OpenVPN |
| Best use | Quick training sessions | Persistent personal workflow |

Use one connection route at a time.

Running multiple active HTB VPN connections can cause routing and connectivity problems.

### 2.5 Network Overview

```text
+-----------------------------+
|       HTB Platform          |
|                             |
|  Machine Deployment         |
|  Target IP Assignment       |
+--------------+--------------+
               |
               |
               v
+-----------------------------+
|       Attack Environment    |
|                             |
|  Pwnbox or Local Linux      |
|                             |
|  Dirsearch                  |
|  curl                       |
|  Browser                    |
|  Wordlists                  |
+--------------+--------------+
               |
               | HTB VPN Network
               |
               v
+-----------------------------+
|        HTB Target           |
|                             |
|  Web Server                 |
|  Web Application            |
|  Directories                |
|  Static Resources           |
+-----------------------------+
```

---

## 3. Prepare the HTB Environment

### 3.1 Select a Suitable Target

Choose an HTB machine or Academy exercise that:

- Is available to your account.
- Provides an assigned target.
- Has an accessible HTTP or HTTPS service.
- Allows web enumeration as part of the exercise.
- Does not prohibit the use of automated discovery tools.

Read the machine or module instructions before proceeding.

Identify:

- Target deployment method.
- Assigned IP address.
- Web service port.
- Whether the service uses HTTP or HTTPS.
- Whether authentication is required.
- Any restrictions on automated requests.

Do not assume that every HTB machine exposes a web service.

### 3.2 Start the Target Machine

Open the selected machine or Academy exercise.

Start the target using the platform's deployment controls.

Wait until the platform displays the assigned IP address.

Record it immediately.

Example:

```text
Target IP:
Assigned by HTB

Machine:
Selected training machine

Status:
Running
```

The example above intentionally does not contain a real target address.

Machine IP addresses can change after termination, reset, or redeployment.

### 3.3 Start Pwnbox

If you use Pwnbox:

1. Open the HTB connection controls.
2. Select the appropriate lab category.
3. Choose Pwnbox.
4. Select a suitable location and VPN access server.
5. Start Pwnbox.
6. Open its desktop.
7. Launch a terminal.

Pwnbox connects to the selected HTB environment automatically.

Check your account's current Pwnbox usage and availability before starting an instance.

### 3.4 Alternative: Connect Through OpenVPN

If you use your own Linux environment:

```bash
sudo openvpn /path/to/your-htb-configuration.ovpn
```

Check network interfaces:

```bash
ip addr
```

Check routing:

```bash
ip route
```

The VPN interface name may vary.

Do not assume that the VPN is working merely because OpenVPN starts. Wait for successful initialization and verify access to the assigned target.

### 3.5 Record Your Environment

Create a notes file:

```text
htb-target-notes.md
```

Record:

```text
# HTB Target Information

Platform:
Hack The Box

Machine / Module:
Selected target

Target IP:
Assigned target IP

Target Port:
Observed web service port

Protocol:
HTTP / HTTPS

Attack Environment:
Pwnbox / Local Linux with OpenVPN

Connection:
Connected / Not Connected

Authentication:
Required / Not Required / Unknown

Scope Restrictions:
-

Notes:
-
```

Never store your VPN private configuration or session credentials in a public repository.

---

## 4. Verify the Target

For the following commands, use the IP address displayed by your active HTB target.

### 4.1 Define a Target Variable

```bash
export TARGET_IP="YOUR_ASSIGNED_TARGET_IP"
```

Verify:

```bash
echo "$TARGET_IP"
```

This makes the remaining commands easier to read.

It does not replace the need to confirm that the address belongs to your active target.

### 4.2 Check Network Connectivity

You can attempt an ICMP check:

```bash
ping -c 4 "$TARGET_IP"
```

Possible outcomes:

- The target responds.
- The target does not respond.
- Requests time out.

A failed ping does not prove that the target is offline.

Some machines block ICMP while allowing TCP connections.

### 4.3 Verify the Web Service

If the assigned target provides HTTP on port 80:

```bash
curl -i "http://$TARGET_IP/"
```

For HTTPS on port 443:

```bash
curl -ik "https://$TARGET_IP/"
```

If the room identifies another web service port, include that port in the URL.

Example:

```text
http://TARGET_IP:PORT/
```

Use only ports confirmed by the training environment.

### 4.4 Inspect the Response

Look for:

- HTTP status code.
- Server header.
- Content type.
- Redirect location.
- Response body.
- Application title.

Example:

```bash
curl -s -D - "http://$TARGET_IP/" -o /dev/null
```

This displays response headers without printing the response body.

### 4.5 Troubleshoot Connectivity

If the target is unreachable, check:

```bash
ip addr
ip route
```

Then verify:

- The target is still running.
- You are using the current assigned IP.
- Your VPN is connected to the correct HTB environment.
- You are not running conflicting VPN connections.
- The web service uses the expected port.

Do not start changing Dirsearch parameters until basic connectivity works.

---

## 5. Identify the Web Application

Before running Dirsearch, inspect the application manually.

### 5.1 Open the Target in a Browser

Navigate to:

```text
http://TARGET_IP/
```

Or, if HTTPS is configured:

```text
https://TARGET_IP/
```

Observe:

- Application name.
- Page title.
- Navigation menu.
- Login interface.
- Visible directories or links.
- Static resources.
- Redirect behavior.

### 5.2 Inspect the HTML Source

Use curl:

```bash
curl -s "http://$TARGET_IP/" | head -n 60
```

Look for:

- HTML comments.
- CSS references.
- JavaScript references.
- Form actions.
- Links to application resources.
- Application-specific naming conventions.

Example HTML references might include:

```html
<link rel="stylesheet" href="/assets/css/main.css">
<script src="/assets/js/app.js"></script>
<a href="/login">Login</a>
```

These paths can provide useful candidates for further inspection.

### 5.3 Inspect Browser Requests

Open Developer Tools:

```text
F12
```

Select the Network tab and reload the page.

Observe:

| Field | What to Inspect |
|---|---|
| Request URL | Requested resource |
| Method | GET, POST, etc. |
| Status | HTTP response code |
| Content Type | HTML, CSS, JavaScript, JSON |
| Location | Redirect destination |
| Initiator | Resource that triggered the request |

Record relevant paths.

Do not assume that every browser request represents a hidden directory. Many requests are ordinary application resources.

### 5.4 Identify the Application's Technology

Look for indicators such as:

- `.php` file references.
- `.aspx` paths.
- `.jsp` resources.
- JavaScript frameworks.
- CMS-specific URLs.
- Server response headers.

Technology indicators help you select more relevant extensions.

They are clues, not definitive proof of the server-side implementation.

---

## 6. Establish an HTTP Baseline

A baseline helps you understand how the target behaves before content discovery.

### 6.1 Inspect the Root Path

```bash
curl -i "http://$TARGET_IP/"
```

Record the response.

### 6.2 Inspect a Known Resource

Use a path observed in the browser or application source.

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_KNOWN_PATH"
```

### 6.3 Inspect a Nonexistent Path

```bash
curl -i "http://$TARGET_IP/this-path-should-not-exist/"
```

Record:

- Status code.
- Response size.
- Content type.
- Redirect behavior.
- Response body.

### 6.4 Compare the Responses

| Request | Status | Response Size | Behavior |
|---|---|---|---|
| Root path | Record | Record | Main application |
| Known resource | Record | Record | Existing resource |
| Missing path | Record | Record | Baseline for missing resources |

### 6.5 Why the Baseline Matters

A target may return:

- `200 OK` for an existing resource.
- `301 Moved Permanently` for a redirected path.
- `302 Found` for a login redirect.
- `403 Forbidden` for a restricted resource.
- `404 Not Found` for a missing resource.

Some applications return generic pages for nonexistent paths.

Without a baseline, Dirsearch results may contain false positives.

Save your findings in:

```text
notes/http-baseline.md
```

---

## 7. Prepare Dirsearch

### 7.1 Verify Python

```bash
python3 --version
```

### 7.2 Navigate to Dirsearch

If Dirsearch is already installed:

```bash
cd ~/dirsearch
```

Check:

```bash
python3 dirsearch.py -h
```

For the full help:

```bash
python3 dirsearch.py -hh
```

If Dirsearch is unavailable, follow the installation procedure from:

**Lab 02 — Dirsearch Installation**

### 7.3 Create a Workspace

```bash
mkdir -p ~/dirsearch-labs/htb
cd ~/dirsearch-labs/htb
```

Create the required directories:

```bash
mkdir -p wordlists reports notes
```

Suggested structure:

```text
htb/
├── wordlists/
│   └── htb-basic.txt
├── reports/
│   ├── initial-scan.json
│   └── extension-scan.json
└── notes/
    ├── target-information.md
    ├── http-baseline.md
    └── assessment-summary.md
```

---

## 8. Prepare a Focused Wordlist

Start with a small wordlist.

A focused wordlist makes it easier to understand the results and identify configuration problems.

### 8.1 Use an Existing Wordlist

If SecLists is installed, check for:

```text
/usr/share/seclists/Discovery/Web-Content/common.txt
```

Verify:

```bash
ls -lh /usr/share/seclists/Discovery/Web-Content/common.txt
```

If the file is unavailable, use another installed wordlist or create your own.

### 8.2 Create a Custom Wordlist

Create:

```text
wordlists/htb-basic.txt
```

Example:

```text
admin
api
assets
backup
config
dashboard
docs
images
index
login
logout
panel
robots.txt
server-status
uploads
```

These are generic discovery candidates.

Their presence does not imply that they exist on the target.

### 8.3 Adapt the Wordlist to the Application

Consider the information collected during manual inspection.

For example:

- If the application uses PHP, consider PHP-related candidates.
- If the application exposes an API, consider API-related paths.
- If the application has an administrative interface, consider relevant administrative path names.
- If the application references static resources, include their parent directories.

Do not add random entries without considering the target.

### 8.4 Record the Wordlist

Document:

```text
Wordlist:
htb-basic.txt

Number of entries:
Record count

Selection reason:
Based on observed application behavior

Extensions:
Selected based on application indicators
```

---

## 9. Perform the Initial Dirsearch Scan

Before scanning, verify:

- The target belongs to your active HTB session.
- The web service is reachable.
- The target URL is correct.
- The machine instructions permit automated discovery.

Run:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt
```

### 9.1 Analyze the Output

Pay attention to:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Redirects.
- Errors.
- Request timing.

Do not immediately classify every result as important.

### 9.2 Record the Initial Results

Create:

```text
notes/initial-scan.md
```

Use:

```text
# Initial Dirsearch Scan

Target:
Assigned HTB target

Protocol:
HTTP / HTTPS

Wordlist:
htb-basic.txt

Authentication:
Unauthenticated

Discovered Resources:
-

Status Codes:
-

Redirects:
-

Potential False Positives:
-

Notes:
-
```

### 9.3 Understand the Result

For example:

```text
200
```

indicates a successful HTTP response.

```text
301
```

indicates a permanent redirect.

```text
302
```

indicates a temporary redirect.

```text
403
```

indicates that access was denied.

```text
404
```

indicates that the server reported the resource as missing.

The response code should always be interpreted in the context of the application.

---

## 10. Perform Extension Discovery

Extension discovery can reveal files that are not linked from the main application.

### 10.1 Identify Relevant Extensions

Select extensions based on observed technology indicators.

Examples:

| Extension | Possible Use |
|---|---|
| `.php` | PHP application |
| `.html` | Static HTML |
| `.txt` | Text resources |
| `.js` | JavaScript |
| `.css` | Stylesheets |
| `.json` | JSON resources |
| `.xml` | XML resources |

Do not assume every extension is relevant.

### 10.2 Run an Extension Scan

Example:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt \
  -e php,html,txt,js,css
```

### 10.3 Compare the Results

Compare the initial scan with the extension scan.

Record:

- Newly discovered files.
- Repeated paths.
- Different response codes.
- Different response sizes.
- Unexpected redirects.

### 10.4 Understand Extension Generation

Dirsearch supports several extension-handling mechanisms.

Review:

- `-e`
- `%EXT%`
- `-f`
- `--overwrite-extensions`

These options do not all behave identically.

Refer to:

- Lab 07 — Extension Discovery
- Lab 08 — EXT Token and Force Extensions

---

## 11. Investigate Nested Directories

A discovered directory may contain additional resources.

Do not assume that finding a directory reveals everything beneath it.

### 11.1 Select a Discovered Directory

Choose a directory returned by Dirsearch.

For example:

```text
/assets/
```

This is only an illustrative path. Use a path actually discovered on your target.

### 11.2 Verify It Manually

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_DIRECTORY/"
```

Record the response.

### 11.3 Scan the Directory Separately

If the directory is within the authorized scope:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_DIRECTORY/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt
```

### 11.4 Use Limited Recursion

If the machine instructions permit recursive discovery:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt \
  -r \
  --max-recursion-depth 2
```

This example uses a limited recursion depth.

Recursive scans can increase the number of requests substantially.

Use them only when they are appropriate for the active target.

### 11.5 Record the Hierarchy

Example:

```text
Target
|
+-- Discovered Directory A
|   |
|   +-- Resource 1
|   +-- Resource 2
|
+-- Discovered Directory B
    |
    +-- Resource 3
```

Replace the example names with actual verified resources.

---

## 12. Analyze Authentication Behavior

Some HTB web applications expose different resources depending on whether the user is authenticated.

### 12.1 Inspect the Login Page

If the application presents a login interface, inspect:

- Login URL.
- Form action.
- HTTP method.
- Input field names.
- Redirect behavior.
- Session cookie names.

Do not attempt to guess credentials or bypass authentication as part of this lab.

### 12.2 Use Authorized Credentials

If the machine or Academy exercise explicitly provides credentials, use them according to the exercise instructions.

After logging in, inspect the browser's Network panel.

Find a request that includes the authenticated session.

### 12.3 Inspect Session Cookies

In browser Developer Tools, inspect the application's cookie storage.

Alternatively, inspect the request headers in the Network panel.

A session cookie may look conceptually like:

```text
Cookie: SESSION_NAME=SESSION_VALUE
```

The actual name and value depend on the application.

Do not publish session values.

### 12.4 Pass an Authorized Cookie to Dirsearch

Example:

```bash
export HTB_COOKIE='SESSION_NAME=YOUR_SESSION_VALUE'
```

Run:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt \
  -H "Cookie: $HTB_COOKIE"
```

Only use this workflow when the exercise authorizes authenticated content discovery.

### 12.5 Compare Authenticated and Unauthenticated Results

| Property | Unauthenticated | Authenticated |
|---|---|---|
| Session | No valid session | Valid session |
| Access | Public resources | Resources available to the account |
| Redirects | May redirect to login | May reach application pages |
| Response behavior | Application-dependent | Application-dependent |

Different results do not automatically indicate a vulnerability.

They may simply reflect normal access control.

### 12.6 Remove the Temporary Cookie

```bash
unset HTB_COOKIE
```

Do not save the cookie in a public report or repository.

---

## 13. Analyze HTTP Responses and False Positives

Automated content discovery requires interpretation.

### 13.1 Compare a Discovered Resource with a Missing Path

Discovered resource:

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_PATH"
```

Missing path:

```bash
curl -i "http://$TARGET_IP/this-resource-does-not-exist/"
```

Compare:

- Status code.
- Response size.
- Content type.
- Response body.
- Redirect location.

### 13.2 Recognize Common Responses

| Status | Meaning | Investigation |
|---|---|---|
| 200 | OK | Inspect the response body |
| 301 | Moved Permanently | Inspect the redirect destination |
| 302 | Found | Check whether authentication is involved |
| 401 | Unauthorized | Determine whether authentication is required |
| 403 | Forbidden | Record the restriction |
| 404 | Not Found | Compare with the baseline |
| 500 | Internal Server Error | Record the behavior without assuming its cause |

### 13.3 Understand Soft 404 Responses

Some applications return a generic response even when a requested path does not exist.

For example:

```text
GET /random-path/
HTTP/1.1 200 OK
```

The application may return its standard error page with a successful HTTP status.

This is commonly called a soft 404.

### 13.4 Use Dirsearch Filters Carefully

Relevant filtering options include:

- `-x` / `--exclude-status`
- `--exclude-sizes`
- `--exclude-text`
- `--exclude-regex`
- `--auto-calibration`

Do not apply filters before understanding the target's normal response behavior.

A filter can hide valid resources if it is configured incorrectly.

### 13.5 Document Uncertain Results

Use three categories:

| Category | Meaning |
|---|---|
| Verified | Manually confirmed as a distinct resource |
| Unverified | Discovered by Dirsearch but not inspected |
| Potential False Positive | Appears similar to the missing-path baseline |

This prevents uncertain results from being presented as confirmed discoveries.

---

## 14. Manually Verify Discovered Resources

Select at least five interesting results from your scan.

For each result:

1. Copy the discovered path.
2. Request it with curl.
3. Inspect response headers.
4. Inspect the response body.
5. Record the status code.
6. Inspect redirects.
7. Compare it with the baseline.
8. Record whether it is verified.

### 14.1 Basic Verification

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_PATH"
```

### 14.2 Follow Redirects

To inspect the final destination:

```bash
curl -i -L "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_PATH"
```

First inspect the initial response when the redirect itself is important.

### 14.3 Verification Table

| Path | Status | Response Size | Redirect | Result |
|---|---|---|---|---|
| Resource 1 | Record | Record | Record | Verified / Unverified |
| Resource 2 | Record | Record | Record | Verified / Unverified |
| Resource 3 | Record | Record | Record | Verified / Unverified |
| Resource 4 | Record | Record | Record | Verified / Unverified |
| Resource 5 | Record | Record | Record | Verified / Unverified |

### 14.4 What Makes a Resource Interesting?

A resource may be interesting because it:

- Is not linked from the main page.
- Contains application documentation.
- Is a distinct API endpoint.
- Returns a meaningful redirect.
- Requires authentication.
- Exposes a separate static resource.
- Behaves differently from nonexistent paths.

A discovered resource is not automatically a security vulnerability.

Your task is to document observable behavior accurately.

---

## 15. Save Scan Reports

Create the report directory if it does not already exist:

```bash
mkdir -p ~/dirsearch-labs/htb/reports
```

### 15.1 Generate JSON Output

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt \
  -O json \
  -o ~/dirsearch-labs/htb/reports/initial-scan.json
```

### 15.2 Generate CSV Output

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/htb/wordlists/htb-basic.txt \
  -O csv \
  -o ~/dirsearch-labs/htb/reports/initial-scan.csv
```

### 15.3 Inspect JSON

```bash
python3 -m json.tool \
  ~/dirsearch-labs/htb/reports/initial-scan.json
```

### 15.4 Inspect CSV

```bash
head -n 10 \
  ~/dirsearch-labs/htb/reports/initial-scan.csv
```

### 15.5 Inspect the Report Schema

Do not assume that every Dirsearch version uses an identical JSON structure.

Inspect the generated file before writing scripts that depend on particular field names.

For additional report-processing practice, review:

- Lab 26 — Save and Interpret Reports
- Lab 27 — JSON and CSV Results

### 15.6 Protect Your Reports

Before sharing results, inspect them for:

- Session cookies.
- Authentication headers.
- Passwords.
- Private target information.
- VPN configuration details.
- Sensitive application data.

Only retain and share information that is permitted by the training environment.

---

## 16. Troubleshooting

### Problem 1 — Pwnbox Does Not Start

Possible causes:

- Platform availability.
- Account usage limits.
- Incorrect environment selection.
- Temporary deployment problems.

Check the HTB connection controls and current Pwnbox availability.

### Problem 2 — OpenVPN Does Not Connect

Verify:

- Correct configuration file.
- Correct access server.
- Network connectivity.
- Successful OpenVPN initialization.
- Whether another VPN connection is active.

### Problem 3 — Target Is Unreachable

Check:

```bash
ip addr
ip route
```

Then confirm that the target machine is running and that the IP address is current.

### Problem 4 — Ping Fails

The target may block ICMP.

Try the confirmed web service directly:

```bash
curl -i "http://$TARGET_IP/"
```

### Problem 5 — HTTP Does Not Respond

Check:

- Target IP.
- Web service port.
- HTTP or HTTPS protocol.
- Target machine status.
- VPN routing.

If the room identifies a different port, include it in the URL.

### Problem 6 — Dirsearch Cannot Connect

Run:

```bash
curl -i "http://$TARGET_IP/"
```

If curl also fails, investigate connectivity before changing Dirsearch options.

### Problem 7 — No Results Are Found

Possible causes:

- Incorrect base URL.
- Incorrect wordlist.
- Wrong protocol.
- Wrong web service port.
- Authentication requirement.
- Application-specific behavior.

Inspect the application manually and verify your baseline.

### Problem 8 — Too Many False Positives

Possible cause:

The application returns generic responses for nonexistent paths.

Solution:

- Compare response sizes.
- Compare response bodies.
- Inspect redirect destinations.
- Establish a missing-path baseline.
- Apply filters carefully.

### Problem 9 — Authenticated Results Are Missing

Check:

- Whether the session is still valid.
- Whether the cookie name is correct.
- Whether the cookie value is current.
- Whether the application requires additional headers.
- Whether the request uses the expected protocol.

Do not assume that copying one cookie always reproduces a complete authenticated browser session.

### Problem 10 — VPN Routing Is Unstable

Multiple active VPN connections may interfere with routing.

Use one HTB connection route at a time and verify the active server configuration.

Refer to HTB's connection troubleshooting documentation.

---

## 17. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Using an old target IP | The machine may have been redeployed | Use the active target IP |
| Confusing Pwnbox and target | They serve different purposes | Record their roles |
| Using the wrong VPN configuration | The target network may be unreachable | Select the correct lab connection |
| Running multiple VPN routes | Routing can become unstable | Use one route at a time |
| Ignoring machine instructions | Automated scanning may be restricted | Read the scope first |
| Scanning unrelated HTB infrastructure | It is outside the assigned scope | Scan only the assigned target |
| Starting with a huge wordlist | Results become harder to interpret | Begin with a focused list |
| Ignoring the baseline | False positives may be missed | Test a nonexistent path |
| Treating every 200 as valid | Soft 404 responses may exist | Inspect the response body |
| Treating 403 as a confirmed vulnerability | Access denial alone proves nothing | Document the observed behavior |
| Using irrelevant extensions | Unnecessary requests are generated | Select extensions based on evidence |
| Using unlimited recursion | Request volume can grow quickly | Use controlled depth |
| Publishing session cookies | Authentication can be compromised | Redact sensitive values |
| Ignoring report contents | Sensitive data may be exposed | Inspect reports before sharing |

---

## 18. Practical Exercises

### Exercise 1 — HTB Environment Setup

- [ ] Select an appropriate HTB machine or Academy exercise.
- [ ] Read the target instructions.
- [ ] Start the target.
- [ ] Record the assigned IP address.
- [ ] Start Pwnbox or connect through OpenVPN.
- [ ] Verify the connection.
- [ ] Identify the web service.

### Exercise 2 — Manual Web Inspection

- [ ] Open the target in a browser.
- [ ] Inspect the page title.
- [ ] Inspect the HTML source.
- [ ] Inspect visible links.
- [ ] Review the Network panel.
- [ ] Record relevant paths.
- [ ] Identify likely application technologies.

### Exercise 3 — HTTP Baseline

- [ ] Request the root path.
- [ ] Request a known resource.
- [ ] Request a nonexistent path.
- [ ] Record response headers.
- [ ] Record response sizes.
- [ ] Compare redirect behavior.
- [ ] Save the baseline.

### Exercise 4 — Basic Dirsearch

- [ ] Verify Dirsearch installation.
- [ ] Create a workspace.
- [ ] Create a custom wordlist.
- [ ] Run an initial scan.
- [ ] Record discovered resources.
- [ ] Interpret status codes.
- [ ] Identify potential false positives.

### Exercise 5 — Extension Discovery

- [ ] Identify relevant extensions.
- [ ] Run an extension scan.
- [ ] Compare the results.
- [ ] Record newly discovered files.
- [ ] Verify selected resources manually.

### Exercise 6 — Nested Directory Discovery

- [ ] Select a discovered directory.
- [ ] Verify it manually.
- [ ] Scan it separately.
- [ ] Use limited recursion if permitted.
- [ ] Record nested paths.
- [ ] Compare the results.

### Exercise 7 — Authentication Analysis

- [ ] Determine whether authentication is required.
- [ ] Use only authorized credentials.
- [ ] Inspect the browser session.
- [ ] Identify relevant cookies.
- [ ] Run an authenticated scan if permitted.
- [ ] Compare authenticated and unauthenticated results.
- [ ] Remove temporary cookie variables.

### Exercise 8 — Reporting

- [ ] Generate a JSON report.
- [ ] Generate a CSV report.
- [ ] Inspect both files.
- [ ] Select five interesting resources.
- [ ] Verify them manually.
- [ ] Write an assessment summary.
- [ ] Remove sensitive information.

### Exercise 9 — Cleanup

- [ ] Save your notes.
- [ ] Save sanitized reports.
- [ ] Remove temporary environment variables.
- [ ] Stop the target machine.
- [ ] Terminate Pwnbox if used.
- [ ] Disconnect OpenVPN if used.
- [ ] Verify that no unnecessary session remains active.

---

## 19. Independent Challenge

Perform an independent content discovery assessment against an HTB machine assigned to your account.

Choose a target that provides an accessible web application.

Do not follow the commands mechanically. Adapt your workflow to the actual application.

### Challenge Requirements

1. Select an authorized HTB target.
2. Establish the correct connection.
3. Identify the assigned target IP.
4. Verify the web service.
5. Inspect the application manually.
6. Establish an HTTP baseline.
7. Prepare a custom wordlist.
8. Run an initial Dirsearch scan.
9. Perform extension discovery where relevant.
10. Investigate at least one discovered directory.
11. Identify at least five interesting resources.
12. Verify the resources manually.
13. Save a JSON report.
14. Write an assessment summary.
15. Terminate the target and clean up.

### Expected Assessment Report

```text
# HTB Web Content Discovery Assessment

## Platform
Hack The Box

## Machine / Module
Selected target

## Target
Assigned target IP

## Connection Method
Pwnbox / OpenVPN

## Web Service
Protocol:
Port:

## Application
Observed application:
Technology indicators:

## Discovery Tool
Dirsearch

## Wordlist
Selected wordlist:

## Extensions
Selected extensions:

## Authentication
Authenticated / Unauthenticated

## Discovered Resources
-

## HTTP Response Analysis
-

## Redirect Analysis
-

## False Positive Analysis
-

## Manual Verification
-

## Limitations
-

## Conclusion
-
```

Do not include session cookies, passwords, VPN credentials, or unrelated target information.

---

## 20. Knowledge Check

**Q1.** What is the purpose of Pwnbox?

**Q2.** What is the difference between Pwnbox and the target machine?

**Q3.** What does OpenVPN provide in the HTB environment?

**Q4.** Why should you use the target IP displayed by the active machine?

**Q5.** Why can multiple VPN connections cause routing problems?

**Q6.** Why should you inspect the machine instructions before scanning?

**Q7.** What should you verify before running Dirsearch?

**Q8.** Why might a target respond to HTTP but not ping?

**Q9.** What is an HTTP baseline?

**Q10.** Why should you inspect the application manually?

**Q11.** How can HTML source reveal useful discovery candidates?

**Q12.** Why should extensions be selected based on application indicators?

**Q13.** What is the purpose of recursive discovery?

**Q14.** Why should recursion be limited?

**Q15.** Why might authenticated and unauthenticated scans return different results?

**Q16.** Why are session cookies sensitive?

**Q17.** What is the difference between a `401` and a `403` response?

**Q18.** Why does a `200 OK` response not always indicate a valid resource?

**Q19.** What is a soft 404?

**Q20.** Why should a discovered path be manually verified?

**Q21.** Why should response sizes be compared?

**Q22.** What is the purpose of JSON and CSV reports?

**Q23.** Why should report contents be inspected before sharing?

**Q24.** What should you do after completing the assessment?

---

## 21. Lab Completion Criteria

This lab is complete when:

- You understand the HTB training environment.
- You can distinguish Pwnbox from the target machine.
- You can connect through Pwnbox or OpenVPN.
- You can identify the active target IP.
- You can verify the web service.
- You can inspect the application manually.
- You can establish an HTTP baseline.
- You can create a focused wordlist.
- You can perform a basic Dirsearch scan.
- You can perform extension discovery.
- You understand nested directory discovery.
- You can interpret HTTP status codes.
- You can identify potential false positives.
- You can manually verify discovered resources.
- You can generate JSON and CSV reports.
- You can document your findings.
- You can protect authentication information.
- You can clean up the training environment.

**Expected Result:** You can independently perform a controlled Dirsearch content discovery assessment against an HTB machine assigned to your account.

---

## 22. Cleanup

### 22.1 Remove Temporary Variables

```bash
unset TARGET_IP
unset HTB_COOKIE
```

### 22.2 Save Your Reports

Confirm that your notes and reports are saved in your intended workspace.

Remember that temporary Pwnbox environments may not preserve local files after termination.

### 22.3 Stop the Target Machine

Return to the active HTB machine page.

Use the platform's **Stop Machine** control when you have finished.

### 22.4 Terminate Pwnbox

If you used Pwnbox, terminate the instance when you no longer need it.

This prevents unnecessary session usage.

### 22.5 Disconnect OpenVPN

If you used your own machine, stop the OpenVPN process:

```text
CTRL + C
```

Verify that the connection has ended.

---

## 23. Official References

- [Hack The Box — Official Website](https://www.hackthebox.com/)
- [HTB Help Center — Introduction to Starting Point](https://help.hackthebox.com/en/articles/6007919-introduction-to-starting-point)
- [HTB Help Center — Introduction to Pwnbox](https://help.hackthebox.com/en/articles/5185608-introduction-to-pwnbox)
- [HTB Help Center — Introduction to Lab Access](https://help.hackthebox.com/en/articles/5185687-introduction-to-lab-access)
- [HTB Help Center — Connection Troubleshooting](https://help.hackthebox.com/en/articles/5185536-connection-troubleshooting)
- [HTB Academy — Attacking Web Applications with Ffuf](https://academy.hackthebox.com/course/preview/attacking-web-applications-with-ffuf)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>