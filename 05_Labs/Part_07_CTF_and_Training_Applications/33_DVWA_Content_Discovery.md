# Lab 33 — DVWA Content Discovery

## 1. Lab Overview

In this lab, you will use Dirsearch to perform content discovery against **Damn Vulnerable Web Application (DVWA)**.

DVWA is an intentionally vulnerable PHP/MariaDB web application designed for security training. It provides a controlled environment for learning about common web application vulnerabilities and testing security tools.

Unlike the static application created in Lab 32, DVWA contains:

- PHP application files.
- Authentication pages.
- Administrative and configuration resources.
- Vulnerability modules.
- Static assets.
- Application documentation.
- Resources that behave differently depending on authentication and application configuration.

You will use Dirsearch to discover accessible paths, compare unauthenticated and authenticated responses, inspect discovered resources, and document your findings.

The objective is to understand how content discovery works against a real training application with authentication and application-level behavior.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Target:** Local DVWA installation

**Main Tool:** Dirsearch

**Supporting Tools:** Docker, curl, browser developer tools

### Learning Objectives

By the end of this lab, you should be able to:

- Install and start DVWA using Docker Compose.
- Understand DVWA's application structure.
- Establish an unauthenticated discovery baseline.
- Create a focused DVWA wordlist.
- Perform directory and file discovery.
- Test relevant file extensions.
- Understand authentication-related redirects.
- Perform an authenticated scan using a test account.
- Compare authenticated and unauthenticated results.
- Interpret HTTP responses and redirects.
- Verify discovered resources manually.
- Save and document scan results.
- Identify limitations of automated content discovery.

### Lab Environment

| Component | Value |
|---|---|
| Application | DVWA |
| Repository | `https://github.com/digininja/DVWA` |
| Target | `http://127.0.0.1:4280` |
| Deployment | Docker Compose |
| Tool | Dirsearch |
| Wordlist | Custom DVWA wordlist |
| Authentication | Local DVWA test account |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against your own local DVWA installation. DVWA is intentionally vulnerable and must not be exposed to the public Internet.

---

## 2. Understanding DVWA

DVWA is designed to provide a deliberately vulnerable web application for security education.

It includes different vulnerability modules and application components that can be explored in a controlled environment.

### 2.1 Why Use DVWA?

Lab 32 used a static web application with files and directories that you created yourself.

DVWA introduces additional complexity:

| Feature | Lab 32 | Lab 33 |
|---|---|---|
| Static files | Yes | Yes |
| PHP application | No | Yes |
| Authentication | No | Yes |
| Dynamic responses | No | Yes |
| Application modules | No | Yes |
| Session handling | No | Yes |
| Database dependency | No | Yes |
| Application redirects | Limited | Yes |

This makes DVWA a useful environment for understanding how Dirsearch behaves against a more realistic web application.

### 2.2 Understanding the Application Structure

The DVWA repository contains several important application directories and files.

Common examples include:

| Resource | General Purpose |
|---|---|
| `index.php` | Main application page |
| `login.php` | Authentication page |
| `setup.php` | Database setup interface |
| `about.php` | Application information |
| `instructions.php` | Application instructions |
| `config/` | Application configuration |
| `docs/` | Documentation |
| `external/` | External resources |
| `hackable/` | Training resources |
| `includes/` | Shared application components |
| `vulnerabilities/` | Vulnerability training modules |

The exact files and directories can change between DVWA versions.

Do not assume that every example in this table will be accessible through HTTP.

A directory existing in the repository does not automatically mean that it is publicly accessible.

---

## 3. Prepare the Environment

### 3.1 Check Docker

Verify that Docker is available:

```bash
docker version
```

Verify Docker Compose:

```bash
docker compose version
```

Both commands should return version information.

If either command fails, resolve the Docker installation before continuing.

### 3.2 Clone the Official DVWA Repository

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs
cd ~/dirsearch-labs
```

Clone the official repository:

```bash
git clone https://github.com/digininja/DVWA.git
```

Navigate into the repository:

```bash
cd DVWA
```

### 3.3 Start DVWA

Start the application:

```bash
docker compose up -d
```

Docker Compose will start the application and its required database service.

Check the running containers:

```bash
docker compose ps
```

You should see the DVWA application and database containers.

### 3.4 Inspect Container Logs

If the application does not start correctly:

```bash
docker compose logs
```

To follow logs while the containers are running:

```bash
docker compose logs -f
```

Use `CTRL + C` to stop following the logs. This does not stop the containers.

### 3.5 Access DVWA

Open:

```text
http://127.0.0.1:4280
```

The official Docker Compose configuration uses port `4280` for the local web interface.

If the page does not load, verify the container status and port mapping before proceeding.

### Important Security Note

DVWA is intentionally vulnerable.

Keep the application bound to the local loopback interface. Do not expose it through a public IP address, public reverse proxy, or Internet-facing server.

---

## 4. Initialize DVWA

When you first access DVWA, you may need to initialize its database.

Open:

```text
http://127.0.0.1:4280/setup.php
```

Follow the application's setup instructions and use the database initialization option.

After initialization, return to the login page:

```text
http://127.0.0.1:4280/login.php
```

The default local training credentials are commonly:

```text
Username: admin
Password: password
```

Use these credentials only inside your local DVWA installation.

If the login does not work, inspect the application logs and setup page rather than repeatedly guessing credentials.

### 4.1 Verify Authentication

Log in through the browser.

After successful authentication, you should reach the DVWA application interface.

Explore the navigation menu and identify the available modules.

### 4.2 Set the Security Level

Open:

```text
http://127.0.0.1:4280/security.php
```

For this lab, select:

```text
Low
```

Save the setting.

The security level controls the behavior of DVWA's vulnerability exercises. It is not a Dirsearch setting.

For this content discovery exercise, keep the application configuration consistent between scans.

---

## 5. Understand the Target

Before scanning, define the target carefully.

Our target is:

```text
http://127.0.0.1:4280/
```

The application is available on the local machine.

### 5.1 Verify Connectivity

Run:

```bash
curl -i http://127.0.0.1:4280/
```

Inspect:

- HTTP status code.
- Response headers.
- Redirect location.
- Response body.

The unauthenticated request may behave differently from a request made through an authenticated browser session.

### 5.2 Inspect the Login Page

Run:

```bash
curl -i http://127.0.0.1:4280/login.php
```

Observe the response.

You should identify the login page and its response headers.

### 5.3 Inspect a Protected Application Page

Try:

```bash
curl -i http://127.0.0.1:4280/index.php
```

Compare the result with the browser session.

The unauthenticated request may redirect to the login page or return another authentication-related response.

### Important Concept: Authentication Redirects

An application may redirect unauthenticated users instead of returning a direct `401 Unauthorized` response.

For example:

```http
HTTP/1.1 302 Found
Location: login.php
```

This does not mean the requested page is missing.

It may mean that authentication is required.

A content discovery tool can encounter this behavior while scanning protected resources.

---

## 6. Establish an Unauthenticated Baseline

Before using a large wordlist, establish how the application responds without authentication.

Create a workspace for this lab:

```bash
mkdir -p ~/dirsearch-labs/dvwa
cd ~/dirsearch-labs/dvwa
```

Create a notes file:

```text
unauthenticated-baseline.md
```

Record:

```text
Target:
http://127.0.0.1:4280/

Authentication:
Not authenticated

Observed login response:
Record status and redirect behavior.

Observed index response:
Record status and redirect behavior.

Observed missing-path response:
Record status and response size.

Notes:
Record any unexpected behavior.
```

### 6.1 Inspect a Missing Path

Run:

```bash
curl -i http://127.0.0.1:4280/this-path-should-not-exist/
```

Record:

- Status code.
- Response size.
- Redirect behavior.
- Response body.

This is important because some applications return similar responses for different nonexistent paths.

### 6.2 Understand the Baseline

A baseline helps you distinguish:

- A real discovered resource.
- A redirect to the login page.
- A generic application response.
- A missing resource.
- An unexpected server response.

Do not begin filtering results until you understand the application's normal behavior.

---

## 7. Create a DVWA Wordlist

Create:

```text
wordlists/dvwa-paths.txt
```

First, create its directory:

```bash
mkdir -p wordlists
```

Add the following entries:

```text
about.php
index.php
instructions.php
login.php
logout.php
security.php
setup.php
config
docs
external
hackable
includes
vulnerabilities
```

This is a focused training wordlist.

It contains candidate paths associated with the DVWA application structure.

### 7.1 Inspect the Wordlist

```bash
cat wordlists/dvwa-paths.txt
```

Count its entries:

```bash
wc -l wordlists/dvwa-paths.txt
```

### 7.2 Why Use a Focused Wordlist?

A focused wordlist helps you:

- Understand the application's structure.
- Reduce unnecessary requests.
- Identify known application resources.
- Compare expected and discovered paths.
- Build a baseline before using larger wordlists.

A larger wordlist is not automatically a better wordlist.

The quality and relevance of candidate paths matter.

---

## 8. Perform the First Dirsearch Scan

Navigate to your Dirsearch installation:

```bash
cd ~/dirsearch
```

Run an unauthenticated scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:4280/ \
  -w ~/dirsearch-labs/dvwa/wordlists/dvwa-paths.txt
```

### 8.1 Observe the Results

Pay attention to:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Redirects.
- Response differences.
- Errors and warnings.

Record the results in:

```text
unauthenticated-results.md
```

### 8.2 What Should You Expect?

Depending on the installed DVWA version and its configuration, you may encounter:

- Publicly accessible pages.
- Login-related pages.
- Authentication redirects.
- Application directories.
- Protected resources.
- Missing paths.

The exact results are not guaranteed to be identical across DVWA versions.

### 8.3 Interpret the Results Carefully

A response such as:

```text
302
```

may indicate a redirect to the login page.

A response such as:

```text
403
```

may indicate that access is denied.

A response such as:

```text
200
```

indicates that the server returned a successful response, but it does not automatically establish that the resource is sensitive or vulnerable.

Always inspect the response.

---

## 9. Perform Extension Discovery

DVWA contains PHP files and may expose other static resources.

Use a focused extension list:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:4280/ \
  -w ~/dirsearch-labs/dvwa/wordlists/dvwa-paths.txt \
  -e php,txt,html,js,css
```

### 9.1 Understand the Extension Selection

| Extension | Typical Purpose |
|---|---|
| `.php` | Server-side PHP application |
| `.txt` | Text resources |
| `.html` | Static HTML documents |
| `.js` | JavaScript resources |
| `.css` | Stylesheets |

The extensions are candidate types for discovery.

They do not guarantee that every path will have a corresponding file.

### 9.2 Compare the Results

Compare the basic scan with the extension scan.

Record:

- Newly discovered files.
- Repeated results.
- Different response codes.
- Different response sizes.
- Resources that remain inaccessible.

### 9.3 Important Wordlist Behavior

Dirsearch's extension handling depends on the wordlist entries and selected extension options.

Do not assume that every wordlist entry automatically receives every extension.

Review Lab 07 and Lab 08 if you need to revisit `%EXT%` and forced extension behavior.

---

## 10. Inspect Application Directories

Now examine the directories discovered during the scan.

Examples include:

```text
/config/
/docs/
/external/
/hackable/
/includes/
/vulnerabilities/
```

These are application path candidates, not guaranteed public resources.

### 10.1 Verify a Directory

For example:

```bash
curl -i http://127.0.0.1:4280/vulnerabilities/
```

Observe the response.

### 10.2 Verify Another Directory

```bash
curl -i http://127.0.0.1:4280/hackable/
```

### 10.3 Compare With a Known Page

```bash
curl -i http://127.0.0.1:4280/login.php
```

Compare:

- Status code.
- Response headers.
- Redirect destination.
- Content type.
- Response body.

### Important

A directory returning `403` does not necessarily mean the directory is empty.

A web server may block directory listing while still allowing access to specific files inside the directory.

Likewise, a directory returning `200` may display an index page or directory listing.

You must distinguish these behaviors.

---

## 11. Understand Authentication and Session Cookies

DVWA uses session-based authentication.

After logging in, the application creates a session that identifies the authenticated user.

The browser stores session-related cookies and sends them with subsequent requests.

A simplified request looks like:

```http
GET /index.php HTTP/1.1
Host: 127.0.0.1:4280
Cookie: PHPSESSID=SESSION_VALUE; security=low
```

### 11.1 Why Does Authentication Matter?

Without a valid session, Dirsearch may only observe the application's unauthenticated behavior.

With a valid session, it may discover additional resources or receive different responses.

Compare:

```text
Unauthenticated Request
          |
          v
Authentication Check
          |
          v
Redirect / Denied
```

With:

```text
Authenticated Request
          |
          v
Valid Session
          |
          v
Application Resource
```

### 11.2 Obtain Your Local Session Cookie

1. Log in to your local DVWA instance using the browser.
2. Open browser Developer Tools.
3. Navigate to the Storage or Application section.
4. Find the cookies associated with `127.0.0.1`.
5. Locate the session cookie, commonly named `PHPSESSID`.
6. Inspect the `security` cookie if present.

Alternatively, inspect the request headers in the browser's Network panel.

Use only cookies belonging to your own local DVWA session.

### Security Warning

Session cookies are authentication credentials.

Do not:

- Publish them in GitHub repositories.
- Add them to screenshots.
- Share them in public reports.
- Store them in committed scripts.
- Include them in publicly shared scan logs.

Use placeholders in documentation.

---

## 12. Perform an Authenticated Scan

For this exercise, use your own local DVWA session.

Set the cookie value in a temporary shell variable:

```bash
export DVWA_COOKIE='PHPSESSID=YOUR_SESSION_VALUE; security=low'
```

Replace the placeholder with your actual local session cookie values.

Do not include angle-bracket placeholders in the actual cookie.

Run Dirsearch:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:4280/ \
  -w ~/dirsearch-labs/dvwa/wordlists/dvwa-paths.txt \
  -H "Cookie: $DVWA_COOKIE"
```

### 12.1 What Changed?

Compare the authenticated scan with the unauthenticated scan.

Look for:

- Different status codes.
- Different redirects.
- Different response sizes.
- Newly accessible resources.
- Resources that still require additional authorization.

### 12.2 Record Your Findings

Create:

```text
authenticated-results.md
```

Use this structure:

```text
Target:
http://127.0.0.1:4280/

Authentication:
Authenticated local DVWA session

Discovered paths:
-

Changed responses:
-

Newly accessible resources:
-

Resources still restricted:
-

Manual verification:
-

Notes:
-
```

### 12.3 Clean Up the Shell Variable

When the exercise is complete:

```bash
unset DVWA_COOKIE
```

Remember that environment variables are not a complete secret-management solution.

Avoid saving real session values in command history, scripts, screenshots, or reports.

---

## 13. Compare Authenticated and Unauthenticated Results

This is one of the most important exercises in the lab.

Create a comparison table:

| Resource | Unauthenticated Result | Authenticated Result | Observation |
|---|---|---|---|
| `/login.php` | Record | Record | Compare behavior |
| `/index.php` | Record | Record | Check authentication |
| `/security.php` | Record | Record | Check access |
| `/vulnerabilities/` | Record | Record | Check directory behavior |
| `/hackable/` | Record | Record | Check access |
| `/setup.php` | Record | Record | Inspect application behavior |

Fill in the table using your actual scan and manual verification results.

### Questions to Consider

1. Which resources were accessible without authentication?
2. Which resources behaved differently after login?
3. Did any redirect disappear after authentication?
4. Did any response change from an error to a successful response?
5. Did some resources remain restricted?
6. Did response sizes change?
7. Were there resources that required more than a valid session?

### Important Distinction

Authentication and authorization are different concepts.

- Authentication identifies the user.
- Authorization determines what the user is allowed to access.

A valid session does not automatically grant access to every application resource.

---

## 14. Analyze Redirect Behavior

Redirects are common in authenticated web applications.

Use curl to inspect redirects without automatically following them:

```bash
curl -i http://127.0.0.1:4280/index.php
```

Look for:

```http
HTTP/1.1 302 Found
Location: login.php
```

Then follow the redirect:

```bash
curl -i -L http://127.0.0.1:4280/index.php
```

Compare the two responses.

### What Is the Difference?

| Command | Behavior |
|---|---|
| `curl -i` | Displays the initial response |
| `curl -i -L` | Follows redirects and displays the resulting responses |

### Why Does This Matter for Dirsearch?

A redirect can affect how a discovery result should be interpreted.

For example:

- A discovered path may redirect to the login page.
- A path may redirect to another application page.
- A path may redirect to a canonical URL.
- A redirect may conceal the final application behavior.

Do not interpret a redirect as proof that the original resource is missing.

---

## 15. Understand False Positives and Response Similarity

Web applications sometimes return similar responses for different paths.

For example:

```text
/random-path-one/
```

and:

```text
/random-path-two/
```

may produce responses with similar status codes and sizes.

This can make discovery results difficult to interpret.

### 15.1 Test a Known Missing Path

```bash
curl -i http://127.0.0.1:4280/definitely-not-a-real-resource/
```

Record the response.

### 15.2 Compare With a Discovered Path

Choose a result from your scan and inspect it:

```bash
curl -i http://127.0.0.1:4280/REPLACE_WITH_DISCOVERED_PATH
```

Compare:

- Status code.
- Response size.
- Response body.
- Redirect destination.
- Content type.

### 15.3 Understand the Result

A matching status code does not necessarily mean two paths behave identically.

A different status code does not automatically establish that a path is important.

Use multiple indicators to evaluate each discovery.

For more detailed filtering and wildcard behavior, revisit:

- Lab 19 — Status Code Filtering
- Lab 20 — Response Size and Text Filters
- Lab 21 — Soft 404 and Wildcard Responses

---

## 16. Save Scan Results

Create a report directory:

```bash
mkdir -p ~/dirsearch-labs/dvwa/reports
```

Generate an unauthenticated JSON report:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:4280/ \
  -w ~/dirsearch-labs/dvwa/wordlists/dvwa-paths.txt \
  -O json \
  -o ~/dirsearch-labs/dvwa/reports/unauthenticated.json
```

Generate an unauthenticated CSV report:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:4280/ \
  -w ~/dirsearch-labs/dvwa/wordlists/dvwa-paths.txt \
  -O csv \
  -o ~/dirsearch-labs/dvwa/reports/unauthenticated.csv
```

### 16.1 Save Authenticated Results

After obtaining a fresh local session cookie, run the authenticated scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:4280/ \
  -w ~/dirsearch-labs/dvwa/wordlists/dvwa-paths.txt \
  -H "Cookie: $DVWA_COOKIE" \
  -O json \
  -o ~/dirsearch-labs/dvwa/reports/authenticated.json
```

### Important: Protect Session Information

Before sharing or committing any reports, inspect them for:

- Session cookies.
- Authentication headers.
- Local credentials.
- Sensitive request information.
- Internal paths or environment details.

Do not assume that a report is safe to publish simply because it is JSON or CSV.

### 16.2 Inspect the Reports

```bash
ls -lh ~/dirsearch-labs/dvwa/reports/
```

Inspect the JSON report:

```bash
python3 -m json.tool \
  ~/dirsearch-labs/dvwa/reports/unauthenticated.json
```

Inspect the CSV report:

```bash
head -n 10 \
  ~/dirsearch-labs/dvwa/reports/unauthenticated.csv
```

Report schemas may vary between versions and output formats.

Inspect the actual output before building automated processing scripts.

---

## 17. Troubleshooting

### Problem 1 — DVWA Does Not Load

Possible causes:

- Docker is not running.
- Containers failed to start.
- Port `4280` is already in use.
- The database container is not ready.

Check:

```bash
docker compose ps
```

Inspect logs:

```bash
docker compose logs
```

### Problem 2 — Database Setup Fails

Possible causes:

- Database container is still initializing.
- Application and database services are not communicating.
- The setup page has not completed initialization.

Inspect the container logs and reload the setup page after the services are ready.

### Problem 3 — Login Does Not Work

Check:

- Whether the database has been initialized.
- Whether the default credentials are still configured.
- Whether the application has redirected to the correct page.
- Whether the browser is retaining an old session.

### Problem 4 — Dirsearch Returns Redirects

Possible cause:

The application requires authentication.

Solution:

Inspect the redirect destination and compare the result with an authenticated request.

### Problem 5 — Authenticated Scan Behaves Like an Unauthenticated Scan

Possible causes:

- The cookie value is incorrect.
- The session has expired.
- The cookie header was not passed correctly.
- The browser and Dirsearch are using different session values.
- The application security setting differs from the expected configuration.

Verify the cookie in the browser and obtain a fresh session if necessary.

### Problem 6 — No Expected Paths Are Discovered

Check:

1. The target URL.
2. The port.
3. The wordlist path.
4. The selected extensions.
5. The response filters.
6. The application's current version.
7. The authentication state.

### Problem 7 — Unexpected 403 Responses

A `403 Forbidden` response does not necessarily mean that a resource does not exist.

Inspect the response body and compare it with other application responses.

### Problem 8 — Session Cookie Stops Working

A session may expire or become invalid after logout, browser changes, or application restarts.

Log in again and obtain a fresh session cookie.

---

## 18. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Exposing DVWA publicly | The application is intentionally vulnerable | Keep it local |
| Skipping database initialization | The application may not function correctly | Complete setup first |
| Scanning before login verification | Authentication behavior is unclear | Establish a baseline |
| Treating every redirect as a missing page | Redirects may indicate authentication requirements | Inspect the destination |
| Reusing expired cookies | Requests may be unauthenticated | Obtain a fresh session |
| Publishing session cookies | Session values can grant account access | Redact authentication data |
| Assuming every directory is accessible | Filesystem structure and HTTP access differ | Verify with curl |
| Treating every 200 response as a finding | Successful responses can be generic | Inspect response content |
| Using an excessively large wordlist immediately | Results become harder to interpret | Start with focused candidates |
| Ignoring application versions | Paths and behavior can change | Record the DVWA version |
| Confusing authentication with authorization | A valid session does not grant unlimited access | Verify access per resource |
| Sharing raw authenticated reports | Reports may contain sensitive request data | Review and sanitize evidence |

---

## 19. Practical Exercises

### Exercise 1 — DVWA Deployment

- [ ] Verify Docker.
- [ ] Verify Docker Compose.
- [ ] Clone the official DVWA repository.
- [ ] Start DVWA.
- [ ] Verify the application on port `4280`.
- [ ] Initialize the database.
- [ ] Log in successfully.
- [ ] Set the security level to Low.

### Exercise 2 — Application Reconnaissance

- [ ] Inspect the login page.
- [ ] Inspect the main application page.
- [ ] Inspect the security settings page.
- [ ] Identify the main application directories.
- [ ] Record the DVWA version if available.
- [ ] Document the target configuration.

### Exercise 3 — Unauthenticated Discovery

- [ ] Create the DVWA wordlist.
- [ ] Run Dirsearch without authentication.
- [ ] Record discovered paths.
- [ ] Identify redirects.
- [ ] Identify access-denied responses.
- [ ] Inspect a missing path manually.

### Exercise 4 — Extension Discovery

- [ ] Test `.php`.
- [ ] Test `.txt`.
- [ ] Test `.html`.
- [ ] Test `.js`.
- [ ] Test `.css`.
- [ ] Compare the extension scan with the basic scan.

### Exercise 5 — Authenticated Discovery

- [ ] Log in through the browser.
- [ ] Obtain your local session cookie.
- [ ] Pass the cookie to Dirsearch.
- [ ] Run an authenticated scan.
- [ ] Compare the results with the unauthenticated scan.
- [ ] Identify changed responses.
- [ ] Remove the temporary shell variable.

### Exercise 6 — Manual Verification

- [ ] Verify a discovered PHP page.
- [ ] Verify a discovered directory.
- [ ] Inspect an authentication redirect.
- [ ] Compare a known resource with a nonexistent path.
- [ ] Record response codes and content types.
- [ ] Explain any unexpected response.

### Exercise 7 — Reporting

- [ ] Generate an unauthenticated JSON report.
- [ ] Generate an unauthenticated CSV report.
- [ ] Generate an authenticated JSON report.
- [ ] Inspect the report contents.
- [ ] Remove or redact sensitive session information.
- [ ] Document the findings.

### Exercise 8 — Independent Challenge

Create a separate discovery workflow using a different focused wordlist.

Your objective is to identify application resources without copying the original wordlist.

1. Review the DVWA application interface.
2. Identify candidate paths based on visible application functionality.
3. Add relevant candidates to a new wordlist.
4. Run an unauthenticated scan.
5. Run an authenticated scan.
6. Compare the results.
7. Verify the most interesting discoveries manually.
8. Document which resources were accessible in each authentication state.

Do not attempt to exploit the discovered resources in this lab. The focus is content discovery and response analysis.

---

## 20. Knowledge Check

**Q1.** What is DVWA, and why is it used in security training?

**Q2.** Why must DVWA remain in a controlled environment?

**Q3.** What is the default local Docker Compose port used by the official DVWA setup?

**Q4.** What is the purpose of the DVWA setup page?

**Q5.** Why should you establish an unauthenticated baseline before scanning?

**Q6.** What is the purpose of a custom wordlist?

**Q7.** Why might an unauthenticated request to `index.php` redirect to the login page?

**Q8.** What is the difference between authentication and authorization?

**Q9.** What is the purpose of the `PHPSESSID` cookie?

**Q10.** Why can an authenticated scan discover different resources from an unauthenticated scan?

**Q11.** Does a `403` response prove that a resource does not exist?

**Q12.** Why should you inspect the `Location` header when a request returns a redirect?

**Q13.** Why is manual verification important after a Dirsearch scan?

**Q14.** What is the difference between a directory existing in the repository and being accessible over HTTP?

**Q15.** Why should session cookies never be published in a GitHub repository?

**Q16.** Why should you compare response bodies and sizes in addition to status codes?

**Q17.** What can cause an authenticated scan to behave like an unauthenticated scan?

**Q18.** Why should reports be inspected before sharing them?

**Q19.** Does discovering a PHP file automatically establish a vulnerability?

**Q20.** What is the main difference between the static application in Lab 32 and DVWA in Lab 33?

---

## 21. Lab Completion Criteria

This lab is complete when:

- You can deploy DVWA locally using Docker Compose.
- You can initialize and access the application.
- You understand the main DVWA application components.
- You can establish an unauthenticated baseline.
- You can create a focused wordlist.
- You can perform basic content discovery.
- You can perform extension discovery.
- You can interpret authentication-related redirects.
- You can perform an authenticated scan using your own session.
- You can compare authenticated and unauthenticated results.
- You can manually verify discovered resources.
- You can generate and inspect JSON and CSV reports.
- You can protect session information in your evidence.

**Expected Result:** You can perform a structured content discovery assessment against a local DVWA installation and explain how authentication changes the application's HTTP responses.

---

## 22. Cleanup

When you finish the lab, navigate to the DVWA repository:

```bash
cd ~/dirsearch-labs/DVWA
```

Stop the application:

```bash
docker compose down
```

This stops and removes the Compose containers and network.

It does not normally remove named volumes unless you explicitly request volume removal.

If you want to inspect the running containers before cleanup:

```bash
docker compose ps
```

If you want to remove the application's persistent database volume as well, understand that this deletes the stored training database data:

```bash
docker compose down -v
```

Use the volume-removal command only when you intentionally want to reset the local DVWA environment.

---

## 23. Official References

- [DVWA — Official GitHub Repository](https://github.com/digininja/DVWA)
- [DVWA — Official README](https://github.com/digininja/DVWA/blob/master/README.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Docker Compose — Official Documentation](https://docs.docker.com/compose/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>