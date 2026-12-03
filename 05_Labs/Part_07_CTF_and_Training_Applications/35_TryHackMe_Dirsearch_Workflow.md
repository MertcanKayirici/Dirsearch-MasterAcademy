# Lab 35 — TryHackMe Dirsearch Workflow

## 1. Lab Overview

In this lab, you will apply Dirsearch in a TryHackMe training environment.

Previous labs focused on local applications such as DVWA and Mutillidae. This lab moves the workflow to a remote, isolated training machine provided by TryHackMe.

You will learn how to:

- Prepare a TryHackMe attack environment.
- Deploy an assigned target machine.
- Identify the target IP address.
- Verify network connectivity.
- Identify an accessible web service.
- Establish an HTTP baseline.
- Select an appropriate wordlist.
- Perform controlled content discovery with Dirsearch.
- Interpret discovered paths and HTTP responses.
- Verify results manually.
- Save and document your findings.
- Terminate the target machine after completing the exercise.

This lab does not depend on a particular TryHackMe room. You will use a room that provides a web application or web server on a machine assigned to your account.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Platform:** TryHackMe

**Main Tool:** Dirsearch

**Supporting Tools:** AttackBox, OpenVPN, curl, browser Developer Tools

**Target:** A web application hosted on your assigned TryHackMe machine.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand the difference between an AttackBox and a target machine.
- Connect to the TryHackMe training network.
- Identify the IP address of an assigned machine.
- Verify HTTP service availability.
- Establish a baseline before scanning.
- Run Dirsearch against an authorized target.
- Choose a suitable wordlist.
- Interpret HTTP status codes and redirects.
- Recognize potential false positives.
- Manually verify discovered resources.
- Save scan results.
- Document a repeatable content discovery workflow.

### Authorization Requirement

Only scan machines and applications explicitly assigned to you within your active TryHackMe training environment.

Do not scan:

- The TryHackMe website itself.
- Other users' machines.
- Unassigned machines.
- Infrastructure outside your assigned lab environment.
- Public IP addresses unrelated to the exercise.

TryHackMe's acceptable-use rules restrict testing to assigned lab environments and systems for which you have authorization.

---

## 2. Understanding the TryHackMe Environment

TryHackMe provides isolated training environments containing virtual machines and applications.

For this lab, you need two logical components:

1. An attack machine.
2. A target machine.

### 2.1 AttackBox

The AttackBox is a cloud-based Linux environment provided by TryHackMe.

You can use it to:

- Run Dirsearch.
- Execute curl requests.
- Inspect HTTP responses.
- Manage wordlists.
- Save reports.
- Interact with assigned target machines.

The AttackBox is your working environment.

### 2.2 Target Machine

The target machine is the virtual machine deployed by a room or task.

It may contain:

- A web server.
- A web application.
- Static files.
- Application directories.
- Training resources.
- Other services relevant to the room.

The target machine is the system against which you perform the authorized exercise.

### 2.3 AttackBox vs. Target Machine

| Component | Purpose |
|---|---|
| AttackBox | Runs your tools |
| Target Machine | Hosts the training application |
| TryHackMe VPN | Connects your own machine to the training network |
| Dirsearch | Discovers web application paths |
| curl | Manually verifies HTTP responses |
| Browser | Inspects the target application |

The AttackBox and target machine are separate systems.

Do not confuse the AttackBox IP address with the target machine IP address.

### 2.4 Network Communication

A simplified training environment looks like this:

```text
+--------------------------+
|       Your Browser       |
|                          |
|       TryHackMe          |
+------------+-------------+
             |
             v
+--------------------------+
|       AttackBox          |
|                          |
|  Dirsearch               |
|  curl                    |
|  Browser                 |
+------------+-------------+
             |
             | Training Network
             |
             v
+--------------------------+
|      Target Machine      |
|                          |
|  Web Server              |
|  Web Application         |
|  Application Resources   |
+--------------------------+
```

The AttackBox or your VPN-connected machine communicates with the target through the TryHackMe training network.

---

## 3. Prepare the TryHackMe Environment

### 3.1 Open a Suitable Room

Open a TryHackMe room that provides a deployable target machine with a web application or web server.

The room should explicitly permit interaction with the target web service.

Read the room instructions before starting.

Identify:

- Which machine must be deployed.
- Which target services are in scope.
- Whether HTTP or HTTPS is available.
- Whether authentication is required.
- Whether the room specifies restrictions on scanning.
- Whether the room provides a recommended attack environment.

Do not assume every TryHackMe room contains a web application.

### 3.2 Start the Target Machine

In the selected room:

1. Locate the task containing the deployable machine.
2. Select the machine start option.
3. Wait for the machine to finish initializing.
4. Locate the active machine information.
5. Record the assigned IP address.

The IP address is assigned dynamically and may change between deployments.

For this reason, never hardcode an example IP address from documentation.

Use the address displayed by your active room.

### 3.3 Start the AttackBox

If you are using the browser-based AttackBox:

1. Select **Start AttackBox**.
2. Wait for the environment to load.
3. Open a terminal.
4. Verify that the terminal is working.

The AttackBox provides a ready-to-use environment for interacting with training machines.

### 3.4 Alternative: Use Your Own Machine

You can also use your own Linux environment when connected to the TryHackMe network through the supported VPN connection.

The general process is:

1. Open the TryHackMe access page.
2. Download your VPN configuration.
3. Install OpenVPN if necessary.
4. Connect using your assigned configuration.
5. Verify the VPN connection.
6. Start the target machine.
7. Use the assigned target IP.

Example Linux connection:

```bash
sudo openvpn /path/to/your-configuration.ovpn
```

Use the actual configuration file downloaded from your account.

Do not share your VPN configuration file or credentials.

### 3.5 Verify Your Connection

Check your network interfaces:

```bash
ip addr
```

Inspect your routing table:

```bash
ip route
```

If you use OpenVPN, verify that the VPN interface is present and that the relevant target traffic is routed through the training network.

The exact interface name may differ.

---

## 4. Verify the Target Machine

For the rest of this lab, use the target IP displayed in your active TryHackMe room.

In the following examples, replace:

```text
TARGET_IP
```

with the actual assigned address.

### 4.1 Define a Target Variable

In your terminal:

```bash
export TARGET_IP="YOUR_ASSIGNED_TARGET_IP"
```

Verify the value:

```bash
echo "$TARGET_IP"
```

This variable is a convenience for the commands in this lab.

It does not authorize scanning any address other than your assigned target.

### 4.2 Check Basic Connectivity

Try:

```bash
ping -c 4 "$TARGET_IP"
```

Possible outcomes:

- Replies are received.
- Requests time out.
- The host does not respond to ICMP.

A failed ping does not necessarily mean that the machine is unavailable.

The target may block ICMP while still accepting HTTP connections.

### 4.3 Test the Web Service

If the room identifies HTTP on port 80, run:

```bash
curl -i "http://$TARGET_IP/"
```

If the room identifies HTTPS on port 443, run:

```bash
curl -ik "https://$TARGET_IP/"
```

Use HTTPS only when it is part of the assigned target's service configuration.

The `-k` option disables certificate verification. It may be useful for a training service using a self-signed certificate, but it should not be used as a general production security practice.

### 4.4 Record the Target Information

Create a local notes file:

```text
tryhackme-target-notes.md
```

Record:

```text
Platform:
TryHackMe

Room:
Your selected room

Target IP:
Assigned machine IP

Target port:
Observed web service port

Protocol:
HTTP / HTTPS

Attack environment:
AttackBox / Own machine with VPN

Machine status:
Running

Notes:
-
```

Do not include your VPN credentials or private configuration data.

---

## 5. Identify the Web Application

Before scanning, understand what is running on the target.

### 5.1 Open the Application in a Browser

Open the target URL using the browser inside the AttackBox or your VPN-connected environment.

For an HTTP service on port 80:

```text
http://TARGET_IP/
```

For HTTPS on port 443:

```text
https://TARGET_IP/
```

Observe:

- Page title.
- Application name.
- Login interface.
- Navigation menu.
- Visible links.
- Application technology indicators.
- Redirect behavior.

Do not attempt to bypass authentication or exploit vulnerabilities in this lab.

### 5.2 Inspect the HTTP Response

Run:

```bash
curl -i "http://$TARGET_IP/"
```

Inspect:

- Status code.
- Server headers.
- Content type.
- Response body.
- Redirect location.

### 5.3 Inspect the HTML

You can inspect the page source with:

```bash
curl -s "http://$TARGET_IP/" | head -n 40
```

Look for:

- HTML comments.
- Referenced JavaScript files.
- Referenced CSS files.
- Application links.
- Form actions.
- Publicly visible paths.

These observations can help you build a more relevant wordlist.

### 5.4 Inspect the Browser Network Panel

Open Developer Tools:

```text
F12
```

Select the Network tab and reload the application.

Observe the requests made by the browser.

Record:

- Requested paths.
- HTTP methods.
- Status codes.
- Content types.
- Redirects.
- Static resources.

This information can help you identify candidate paths for content discovery.

---

## 6. Establish an HTTP Baseline

A baseline describes how the target normally responds.

You should establish one before running Dirsearch.

### 6.1 Inspect the Main Page

```bash
curl -i "http://$TARGET_IP/"
```

Record the status code and response size.

### 6.2 Inspect a Known Page

Choose a page that is visibly linked from the application.

For example:

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_KNOWN_PATH"
```

Replace the placeholder with a path observed in the application.

### 6.3 Inspect a Missing Path

Run:

```bash
curl -i "http://$TARGET_IP/this-path-should-not-exist/"
```

Record:

- HTTP status.
- Response size.
- Content type.
- Redirect behavior.
- Response body.

### 6.4 Understand Why the Baseline Matters

A web application may return:

- `404 Not Found` for missing paths.
- `200 OK` with a generic error page.
- `302 Found` to a login page.
- `403 Forbidden` for restricted resources.

Without a baseline, these responses can be difficult to interpret.

Create:

```text
http-baseline.md
```

Use:

```text
Target:
http://TARGET_IP/

Main page:
Status:
Response size:
Content type:

Known application page:
Path:
Status:
Response size:

Missing path:
Status:
Response size:
Redirect:

Notes:
-
```

---

## 7. Prepare Dirsearch

Before scanning, verify that Dirsearch is available.

### 7.1 Check the Installation

```bash
python3 --version
```

Navigate to your Dirsearch installation:

```bash
cd ~/dirsearch
```

Check the tool:

```bash
python3 dirsearch.py -h
```

If Dirsearch is not installed in your AttackBox, use the installation instructions from Lab 02.

### 7.2 Verify the Full Help

```bash
python3 dirsearch.py -hh
```

Review the options relevant to this exercise:

- Target URL.
- Wordlist.
- Extensions.
- HTTP method.
- Status filters.
- Threads.
- Rate limits.
- Timeouts.
- Output formats.

### 7.3 Create a Lab Workspace

```bash
mkdir -p ~/dirsearch-labs/tryhackme
cd ~/dirsearch-labs/tryhackme
```

Create directories:

```bash
mkdir -p wordlists reports notes
```

This keeps your scan data separate from the Dirsearch installation.

---

## 8. Select an Appropriate Wordlist

The wordlist should match the target application.

For an initial assessment, use a small general-purpose wordlist.

If the SecLists collection is available in your environment, a suitable starting point may be:

```text
/usr/share/seclists/Discovery/Web-Content/common.txt
```

Check whether the file exists:

```bash
ls -lh /usr/share/seclists/Discovery/Web-Content/common.txt
```

If it is unavailable, use a wordlist already installed in your environment or create a small custom wordlist.

### 8.1 Create a Custom Wordlist

Create:

```text
wordlists/tryhackme-basic.txt
```

Example entries:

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

These are generic candidates.

Their presence in a wordlist does not mean they exist on the target.

### 8.2 Why Start Small?

A small wordlist helps you:

- Validate the target URL.
- Understand response behavior.
- Reduce unnecessary requests.
- Identify configuration problems.
- Establish a baseline for larger scans.

Once the workflow is understood, you can use a larger wordlist if the room's instructions and target scope permit it.

---

## 9. Perform the First Dirsearch Scan

Before running Dirsearch, confirm:

- The target IP belongs to your active room.
- The target web service is reachable.
- The room permits this type of testing.
- The selected target URL is correct.

Run a small scan:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt
```

### 9.1 Observe the Results

Pay attention to:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Redirects.
- Errors.
- Request timing.

### 9.2 Record the Results

Create:

```text
notes/initial-scan.md
```

Record:

```text
Target:
Assigned target IP

Wordlist:
tryhackme-basic.txt

Authentication:
Unauthenticated

Discovered paths:
-

HTTP status codes:
-

Redirects:
-

Potential false positives:
-

Notes:
-
```

### 9.3 Interpret the Output

A result such as:

```text
200
```

means that the server returned a successful response.

A result such as:

```text
301
```

or:

```text
302
```

indicates a redirect.

A result such as:

```text
403
```

indicates that access was denied.

A result such as:

```text
404
```

indicates that the server reported the requested resource as missing.

The status code alone does not establish whether a result is important.

---

## 10. Perform Extension Discovery

If the target is a PHP application, test relevant PHP and static file extensions.

For example:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt \
  -e php,html,txt,js,css
```

Do not use extensions blindly.

Select extensions based on:

- The visible application.
- The server technology.
- The room description.
- Resources observed in browser requests.

### 10.1 Compare Results

Compare the first scan with the extension scan.

Record:

- Newly discovered files.
- Repeated paths.
- Different status codes.
- Different response sizes.
- Unexpected redirects.

### 10.2 Understand Extension Handling

Dirsearch supports extension handling through its extension options and wordlist behavior.

Review:

- Lab 07 — Extension Discovery
- Lab 08 — EXT Token and Force Extensions

These labs explain how extension candidates are generated.

---

## 11. Perform Controlled Recursive Discovery

Some web applications contain nested directories.

If the initial scan identifies a directory, you may need to inspect it separately.

Only perform recursive discovery when it is appropriate for the active room and its scope.

### 11.1 Identify a Candidate Directory

Choose a directory discovered during your initial scan.

For example:

```text
/assets/
```

Verify it manually:

```bash
curl -i "http://$TARGET_IP/assets/"
```

### 11.2 Scan the Directory

If the directory is part of the assigned application and the room permits the additional requests:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/assets/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt
```

### 11.3 Use Recursive Scanning Carefully

If the room permits a broader recursive assessment, use a limited depth:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt \
  -r \
  --max-recursion-depth 2
```

A recursion depth of two is used here as a training example.

Do not increase the depth or request volume without considering the room's instructions and target stability.

### 11.4 Record Recursive Results

Document:

- Parent directory.
- Discovered child paths.
- Response codes.
- Whether the child paths were manually verified.

Recursive discovery can generate substantially more requests than a single-level scan.

---

## 12. Understand Authentication Behavior

Some TryHackMe targets provide web applications that require authentication.

Before performing authenticated discovery, determine whether the room explicitly provides access to an account.

### 12.1 Inspect the Login Interface

Open the application's login page.

Observe:

- Login URL.
- Form action.
- HTTP method.
- Input field names.
- Session cookies.
- Redirect behavior.

Use only credentials supplied by the room or accounts you are authorized to use.

### 12.2 Inspect Session Cookies

After logging in, open browser Developer Tools.

Navigate to:

```text
Application / Storage → Cookies
```

Alternatively, inspect a request made after login in the Network panel.

Identify the relevant session cookie.

Do not publish:

- Session identifiers.
- Authentication cookies.
- Passwords.
- VPN credentials.
- Private configuration values.

### 12.3 Use an Authorized Cookie

If the room permits authenticated content discovery, you can pass your own session cookie to Dirsearch.

Example:

```bash
export THM_COOKIE='SESSION_COOKIE_NAME=YOUR_SESSION_VALUE'
```

Then:

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt \
  -H "Cookie: $THM_COOKIE"
```

Replace the example cookie with the actual cookie required by your assigned application.

Do not assume every application uses the same cookie name.

### 12.4 Remove the Temporary Variable

When finished:

```bash
unset THM_COOKIE
```

If the room does not provide or require authenticated access, skip this section.

---

## 13. Interpret Results and Identify False Positives

Automated discovery can produce results that need further investigation.

### 13.1 Compare Against a Missing Path

Run:

```bash
curl -i "http://$TARGET_IP/this-resource-does-not-exist/"
```

Compare the response with a discovered path:

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_PATH"
```

Inspect:

- Status code.
- Response size.
- Content type.
- Response body.
- Redirect destination.

### 13.2 Common Response Patterns

| Response | Possible Interpretation |
|---|---|
| 200 | Successful response |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 401 | Authentication required |
| 403 | Access denied |
| 404 | Resource not found |
| 500 | Server-side error |

### 13.3 Understand Generic Responses

A target may return a generic page for unknown paths.

For example, two different URLs might return:

```text
HTTP 200
```

with nearly identical response bodies.

This may indicate a soft 404 or wildcard response.

Do not automatically classify every `200` response as a valid discovery.

### 13.4 Use Filters Only After Establishing the Baseline

You can use Dirsearch filtering options after understanding the application's normal responses.

Relevant options include:

- `-x` / `--exclude-status`
- `--exclude-sizes`
- `--exclude-text`
- `--exclude-regex`
- `--auto-calibration`

Do not apply filters blindly.

A poorly selected filter can hide valid discoveries.

---

## 14. Manually Verify Discovered Resources

Select at least five interesting results.

For each result:

1. Copy the discovered path.
2. Request it using curl.
3. Record the HTTP status.
4. Inspect response headers.
5. Inspect the response body.
6. Check redirect behavior.
7. Compare with the missing-path baseline.
8. Document your conclusion.

### Verification Example

```bash
curl -i "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_PATH"
```

For a redirect, inspect the initial response first.

Then, if useful:

```bash
curl -i -L "http://$TARGET_IP/REPLACE_WITH_DISCOVERED_PATH"
```

### Verification Table

| Discovered Path | Status | Response Size | Redirect | Verified |
|---|---|---|---|---|
| Resource 1 | Record | Record | Record | Yes / No |
| Resource 2 | Record | Record | Record | Yes / No |
| Resource 3 | Record | Record | Record | Yes / No |
| Resource 4 | Record | Record | Record | Yes / No |
| Resource 5 | Record | Record | Record | Yes / No |

### What Makes a Discovery Interesting?

A resource may be interesting because it:

- Is a real application page.
- Is not linked in the visible navigation.
- Returns a meaningful redirect.
- Requires authentication.
- Contains application documentation.
- Exposes a distinct static resource.
- Behaves differently from a nonexistent path.

A discovery is not automatically a vulnerability.

Document what you observed without making unsupported security conclusions.

---

## 15. Save Scan Results

Create a report directory:

```bash
mkdir -p ~/dirsearch-labs/tryhackme/reports
```

### 15.1 Generate a JSON Report

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt \
  -O json \
  -o ~/dirsearch-labs/tryhackme/reports/initial-scan.json
```

### 15.2 Generate a CSV Report

```bash
python3 ~/dirsearch/dirsearch.py \
  -u "http://$TARGET_IP/" \
  -w ~/dirsearch-labs/tryhackme/wordlists/tryhackme-basic.txt \
  -O csv \
  -o ~/dirsearch-labs/tryhackme/reports/initial-scan.csv
```

### 15.3 Inspect the Reports

List the files:

```bash
ls -lh ~/dirsearch-labs/tryhackme/reports/
```

Inspect JSON:

```bash
python3 -m json.tool \
  ~/dirsearch-labs/tryhackme/reports/initial-scan.json
```

Inspect CSV:

```bash
head -n 10 \
  ~/dirsearch-labs/tryhackme/reports/initial-scan.csv
```

Report schemas may vary between versions.

Inspect the generated report before writing scripts that depend on specific field names.

### 15.4 Protect Your Evidence

Before sharing or uploading reports, inspect them for:

- Session cookies.
- Authentication headers.
- Passwords.
- VPN configuration details.
- Private room information.
- Sensitive target data.

Keep your notes focused on the authorized training exercise.

---

## 16. Troubleshooting

### Problem 1 — AttackBox Does Not Start

Possible causes:

- Temporary platform issue.
- Browser compatibility problem.
- Network restrictions.
- AttackBox deployment failure.

Check the TryHackMe help documentation and the room's environment instructions.

### Problem 2 — Target Machine Does Not Respond

Check:

- Whether the target machine is running.
- Whether the deployment has completed.
- Whether the target IP is current.
- Whether your AttackBox or VPN connection is active.

Do not assume that the IP from a previous deployment is still valid.

### Problem 3 — Ping Fails

ICMP may be blocked.

Test the web service directly:

```bash
curl -i "http://$TARGET_IP/"
```

### Problem 4 — Target Web Page Does Not Load

Check:

- Correct target IP.
- Correct protocol.
- Correct port.
- Target machine status.
- VPN or AttackBox connectivity.

If the room specifies a non-default web port, include it in the URL.

For example:

```text
http://TARGET_IP:PORT/
```

Use only the port identified by the room or otherwise confirmed within the assigned target.

### Problem 5 — Dirsearch Cannot Connect

Verify the target manually:

```bash
curl -i "http://$TARGET_IP/"
```

If curl also fails, investigate connectivity before changing Dirsearch options.

### Problem 6 — No Results Are Discovered

Possible causes:

- Incorrect wordlist.
- Incorrect base URL.
- Wrong web service port.
- Authentication requirement.
- Target application behavior.
- Response filtering.
- Target machine initialization.

Start with a small wordlist and inspect the application manually.

### Problem 7 — Too Many False Positives

Possible cause:

The application returns generic responses for nonexistent paths.

Solution:

- Establish a missing-path baseline.
- Compare response sizes.
- Compare response bodies.
- Inspect redirects.
- Adjust filters only after understanding the behavior.

### Problem 8 — VPN Connectivity Is Unstable

Check:

```bash
ip addr
ip route
```

Verify the VPN connection status through the TryHackMe access page.

If necessary, follow the platform's current VPN troubleshooting instructions.

### Problem 9 — Target Machine Stops Responding

The machine may have expired or been terminated.

Return to the room and inspect its current status.

Restart it only if the room permits another deployment.

---

## 17. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Scanning the wrong IP | The target may belong to another environment | Use the active room's IP |
| Using an old IP | Machine addresses may change | Recheck deployment information |
| Confusing AttackBox and target | They are separate machines | Record both roles |
| Ignoring room instructions | The room defines the authorized scope | Read the task first |
| Scanning the TryHackMe platform | Platform infrastructure is outside the target scope | Scan only assigned machines |
| Starting with a huge wordlist | Results are harder to interpret | Begin with a small list |
| Ignoring the HTTP baseline | False positives may be missed | Test a missing path |
| Treating every 200 as valid | Generic responses may be returned | Verify response content |
| Treating every redirect as missing | Redirects can be meaningful | Inspect the destination |
| Using authentication cookies incorrectly | Requests may remain unauthenticated | Inspect actual browser requests |
| Ignoring request volume | Excessive traffic can disrupt training services | Use controlled settings |
| Leaving machines running | Resources remain allocated unnecessarily | Terminate the target |
| Publishing session values | Credentials may be exposed | Redact sensitive data |

---

## 18. Practical Exercises

### Exercise 1 — Environment Preparation

- [ ] Open a suitable TryHackMe room.
- [ ] Read the room instructions.
- [ ] Identify the authorized target.
- [ ] Start the target machine.
- [ ] Record the assigned IP.
- [ ] Start the AttackBox or connect through VPN.
- [ ] Verify connectivity.

### Exercise 2 — HTTP Reconnaissance

- [ ] Open the target in a browser.
- [ ] Inspect the main page.
- [ ] Run curl against the root path.
- [ ] Inspect response headers.
- [ ] Identify the HTTP status.
- [ ] Inspect a known application path.
- [ ] Inspect a missing path.
- [ ] Record the baseline.

### Exercise 3 — Basic Dirsearch

- [ ] Verify Dirsearch installation.
- [ ] Create a workspace.
- [ ] Create a small wordlist.
- [ ] Run an initial scan.
- [ ] Record discovered paths.
- [ ] Interpret the HTTP responses.
- [ ] Identify potential false positives.

### Exercise 4 — Extension Discovery

- [ ] Identify the application's likely technology.
- [ ] Select relevant extensions.
- [ ] Run an extension scan.
- [ ] Compare the results.
- [ ] Verify selected files manually.

### Exercise 5 — Recursive Discovery

- [ ] Identify a discovered directory.
- [ ] Verify it manually.
- [ ] Run a separate directory scan.
- [ ] If permitted, perform limited recursion.
- [ ] Record nested resources.
- [ ] Compare the results.

### Exercise 6 — Authentication Analysis

- [ ] Identify whether the application requires login.
- [ ] Use only authorized room credentials.
- [ ] Inspect session cookies.
- [ ] Run an authenticated scan if appropriate.
- [ ] Compare the responses.
- [ ] Remove temporary cookie variables.
- [ ] Ensure that sensitive information is not included in reports.

### Exercise 7 — Reporting

- [ ] Generate JSON output.
- [ ] Generate CSV output.
- [ ] Inspect the generated files.
- [ ] Verify at least five discovered resources.
- [ ] Record the results.
- [ ] Redact sensitive information.

### Exercise 8 — Cleanup

- [ ] Save your notes.
- [ ] Save the required reports.
- [ ] Remove temporary authentication variables.
- [ ] Terminate the target machine.
- [ ] Disconnect the VPN if it is no longer needed.
- [ ] Confirm that the target is no longer running.

---

## 19. Independent Challenge

Complete a content discovery assessment using a TryHackMe room that provides an authorized web application.

Do not copy commands blindly.

Build the workflow using the information available in your selected room.

### Challenge Requirements

1. Select an appropriate room.
2. Identify the assigned target.
3. Verify the web service.
4. Establish a baseline.
5. Create a custom wordlist.
6. Run Dirsearch.
7. Perform extension discovery where relevant.
8. Identify at least five interesting results.
9. Verify those results manually.
10. Save a JSON report.
11. Write a short assessment summary.
12. Terminate the target machine.

### Expected Assessment Report

Use this structure:

```text
# TryHackMe Content Discovery Assessment

## Platform
TryHackMe

## Room
Room name

## Target
Assigned target IP

## Web Service
Protocol:
Port:

## Attack Environment
AttackBox / VPN-connected machine

## Discovery Tool
Dirsearch

## Wordlist
Wordlist name

## Authentication
Unauthenticated / Authenticated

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

Do not include private VPN configuration, session cookies, passwords, or unrelated target information in the report.

---

## 20. Knowledge Check

**Q1.** What is the purpose of the TryHackMe AttackBox?

**Q2.** What is the difference between an AttackBox and a target machine?

**Q3.** Why does the target IP address need to be obtained from the active room?

**Q4.** What is the purpose of the TryHackMe VPN?

**Q5.** Why should you read the room instructions before scanning?

**Q6.** What should you verify before running Dirsearch?

**Q7.** Why might ping fail while HTTP remains accessible?

**Q8.** Why should you inspect the target manually before scanning?

**Q9.** What is an HTTP baseline?

**Q10.** Why should you test a nonexistent path?

**Q11.** How does a custom wordlist help content discovery?

**Q12.** Why should extensions be selected based on the application?

**Q13.** What is the purpose of recursive discovery?

**Q14.** Why should recursion be limited in a training environment?

**Q15.** What is the difference between authentication and authorization?

**Q16.** Why are session cookies sensitive?

**Q17.** Why can authenticated and unauthenticated scans produce different results?

**Q18.** What does a `302 Found` response indicate?

**Q19.** Why does a `200 OK` response not automatically prove that a resource exists?

**Q20.** What is a soft 404 response?

**Q21.** Why is manual verification necessary?

**Q22.** Why should JSON and CSV reports be inspected before sharing?

**Q23.** Why should the target machine be terminated after the exercise?

**Q24.** Which systems are authorized for testing under this lab?

---

## 21. Lab Completion Criteria

This lab is complete when:

- You understand the TryHackMe training environment.
- You can distinguish the AttackBox from the target machine.
- You can deploy an assigned target.
- You can connect through the AttackBox or supported VPN.
- You can identify the current target IP.
- You can verify the target web service.
- You can establish an HTTP baseline.
- You can prepare a focused wordlist.
- You can run Dirsearch against the assigned target.
- You can perform extension discovery.
- You understand controlled recursive discovery.
- You can interpret redirects and status codes.
- You can identify potential false positives.
- You can manually verify discovered resources.
- You can generate and inspect reports.
- You can protect authentication information.
- You can terminate the target after the exercise.

**Expected Result:** You can independently perform a controlled Dirsearch content discovery workflow against a web application hosted on a machine assigned to you by TryHackMe.

---

## 22. Cleanup

Before leaving the room, complete the following steps.

### 22.1 Remove Temporary Variables

```bash
unset TARGET_IP
unset THM_COOKIE
```

### 22.2 Save Your Work

Ensure that your reports and notes are saved.

If you are using a temporary AttackBox environment, do not assume that local files will persist after the environment is stopped.

Copy only permitted training notes and sanitized reports to your own workspace.

### 22.3 Terminate the Target Machine

Return to the TryHackMe room.

Select the target machine's **Terminate** option.

This releases the active machine resources.

### 22.4 Disconnect from VPN

If you used your own machine with OpenVPN and no longer need the connection, stop the VPN process.

For a foreground OpenVPN session:

```text
CTRL + C
```

Verify that the VPN connection has ended.

---

## 23. Official References

- [TryHackMe — Official Website](https://tryhackme.com/)
- [TryHackMe — AttackBox Explained](https://help.tryhackme.com/en/articles/6721845-the-attackbox-explained)
- [TryHackMe — Networks Explained](https://help.tryhackme.com/en/articles/8991552-networks-explained-vpn-attackbox-and-security-tips)
- [TryHackMe — OpenVPN Room](https://tryhackme.com/room/openvpn)
- [TryHackMe — Acceptable Use Policy](https://tryhackme.com/legal/acceptable-use-policy)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>