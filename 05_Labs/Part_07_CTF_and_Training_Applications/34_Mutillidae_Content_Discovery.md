# Lab 34 — Mutillidae Content Discovery

## 1. Lab Overview

In this lab, you will use Dirsearch to perform content discovery against **OWASP Mutillidae II**.

Mutillidae II is an intentionally vulnerable web application designed for web security training. It provides a practical environment containing application pages, training modules, authentication features, and different security configurations.

Unlike the static application from Lab 32 and the DVWA environment from Lab 33, Mutillidae provides a different application structure and navigation model.

You will explore its publicly accessible resources, identify application paths, test common file extensions, examine response behavior, and compare unauthenticated and authenticated requests.

The objective is to understand how Dirsearch can help map the content structure of a deliberately vulnerable web application.

**Difficulty:** Intermediate

**Estimated Time:** 90–120 minutes

**Target:** Local Mutillidae II installation

**Main Tool:** Dirsearch

**Supporting Tools:** Docker, curl, browser Developer Tools

### Learning Objectives

By the end of this lab, you should be able to:

- Deploy Mutillidae II using Docker Compose.
- Understand the application's main components.
- Identify the application entry point and navigation structure.
- Establish a baseline using manual HTTP requests.
- Create a focused Mutillidae wordlist.
- Perform directory and file discovery.
- Test common web application extensions.
- Interpret redirects and access restrictions.
- Understand session-based authentication.
- Compare authenticated and unauthenticated responses.
- Verify discovered resources manually.
- Generate and inspect scan reports.
- Document findings without exposing session information.

### Lab Environment

| Component | Value |
|---|---|
| Application | OWASP Mutillidae II |
| Deployment | Docker Compose |
| Repository | `webpwnized/mutillidae-dockerhub` |
| Target hostname | `mutillidae.localhost` |
| Target URL | `http://mutillidae.localhost/` |
| Main service | Apache / PHP |
| Database | MySQL |
| Discovery tool | Dirsearch |
| Wordlist | Custom Mutillidae wordlist |
| Target type | Local training application |

**Authorization requirement:** This lab is intended exclusively for your own local Mutillidae installation. Never expose this deliberately vulnerable application to an untrusted network or the public Internet.

---

## 2. Understanding Mutillidae II

Mutillidae II is an OWASP training project that provides a deliberately vulnerable web application.

It includes multiple training challenges and application features that help users understand web security concepts.

### 2.1 Why Use Mutillidae?

Mutillidae offers a different environment from DVWA.

| Feature | DVWA | Mutillidae II |
|---|---|---|
| PHP application | Yes | Yes |
| Database dependency | Yes | Yes |
| Authentication | Yes | Yes |
| Training modules | Yes | Yes |
| Security configuration | Security levels | Secure and insecure modes |
| Application navigation | Module-oriented | Extensive training menu |
| Built-in hints | Available | Available |
| Content discovery practice | Yes | Yes |

Mutillidae is particularly useful for practicing discovery against an application with a broader navigation structure.

### 2.2 Application Components

The application contains different types of resources.

| Resource Type | Examples |
|---|---|
| Application pages | Home and information pages |
| Authentication | Login and account-related pages |
| Training modules | Vulnerability exercise pages |
| Shared components | Application classes and includes |
| Static resources | CSS, JavaScript, and images |
| Database-related functionality | Database setup and application data |
| Supporting services | MySQL, LDAP, administration interfaces |

Not every component is necessarily accessible through the web application.

A source-code directory does not automatically represent an accessible HTTP directory.

### 2.3 Why Perform Content Discovery?

Content discovery helps identify resources that are not immediately visible through application navigation.

Examples include:

- Unlinked application pages.
- Additional PHP endpoints.
- Documentation files.
- Static assets.
- Configuration-related paths.
- Administrative pages.
- Training module endpoints.

The objective is to discover and document these resources, not to exploit them.

---

## 3. Prepare the Environment

### 3.1 Check Docker

Verify Docker:

```bash
docker version
```

Verify Docker Compose:

```bash
docker compose version
```

Both commands should return version information.

### 3.2 Clone the Docker Repository

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs
cd ~/dirsearch-labs
```

Clone the Docker deployment repository:

```bash
git clone https://github.com/webpwnized/mutillidae-dockerhub.git
```

Navigate into the repository:

```bash
cd mutillidae-dockerhub
```

This repository provides a Docker Compose configuration for the Mutillidae application and its supporting services.

### 3.3 Inspect the Compose Configuration

Before starting the containers, inspect:

```bash
cat docker-compose.yml
```

Pay particular attention to the `ports` sections.

The upstream deployment documents several exposed services:

| Host Port | Service |
|---|---|
| 80 | Mutillidae HTTP |
| 443 | Mutillidae HTTPS |
| 81 | phpMyAdmin |
| 82 | phpLDAPadmin |
| 389 | LDAP |

The database service is intended to communicate through the Docker network rather than being exposed as a public database service.

### Important: Restrict Host Port Bindings

The upstream Compose configuration may publish ports on all host interfaces, depending on the current configuration.

For this academy lab, restrict published host ports to the local loopback interface.

For example, a web service mapping should use this format:

```yaml
ports:
  - "127.0.0.1:80:80"
  - "127.0.0.1:443:443"
  - "127.0.0.1:8080:8080"
```

Apply the same loopback restriction to any additional administration ports you intend to use.

Do not expose phpMyAdmin, phpLDAPadmin, or LDAP to your local network unnecessarily.

Preserve the existing container configuration, service definitions, and internal networks. Only adjust the host port bindings required for local access.

If you are unsure about a Compose configuration change, inspect the resulting configuration before starting it:

```bash
docker compose config
```

### 3.4 Start Mutillidae

Start the services:

```bash
docker compose up -d
```

Check the containers:

```bash
docker compose ps
```

The application and supporting services should appear in the container list.

### 3.5 Inspect Logs

If a container fails:

```bash
docker compose logs
```

To follow the logs:

```bash
docker compose logs -f
```

Use `CTRL + C` to stop following the logs.

This does not stop the containers.

---

## 4. Access and Initialize Mutillidae

### 4.1 Understand the Target Hostname

The official Docker deployment expects the application to be accessed using:

```text
mutillidae.localhost
```

This hostname is useful because the application expects that host name when generating and processing requests.

Open:

```text
http://mutillidae.localhost/
```

The `.localhost` hostname is intended to resolve to the local machine in modern browser environments.

If it does not resolve correctly, verify local hostname resolution and the Docker port mappings.

You can also test the local web service directly:

```bash
curl -i http://127.0.0.1/
```

However, for the main Dirsearch exercise, use the expected hostname:

```text
http://mutillidae.localhost/
```

### 4.2 First-Time Database Initialization

On the first visit, the application may display a warning that the database is unavailable or has not been initialized.

This is expected in the documented Docker deployment.

Use the database setup link displayed by the application.

The setup process invokes the database initialization functionality.

Alternatively, the deployment documentation provides this local initialization request:

```bash
curl http://127.0.0.1/set-up-database.php
```

After initialization, reload:

```text
http://mutillidae.localhost/
```

### 4.3 Verify the Application

Confirm that:

- The home page loads.
- The application navigation is visible.
- The database initialization warning is gone.
- Training pages can be opened.
- The application responds normally.

Do not begin the discovery scan until the application is working correctly.

---

## 5. Explore the Application Manually

Before running Dirsearch, inspect the application through the browser.

### 5.1 Inspect the Navigation Menu

Open:

```text
http://mutillidae.localhost/
```

Explore the navigation menu.

Identify:

- Home page.
- Application information.
- Authentication-related links.
- Training categories.
- Vulnerability exercise pages.
- Security configuration options.
- Application help and hints.

Do not execute vulnerability exercises as part of this lab.

Your objective is to understand the application's navigation and identify candidate paths.

### 5.2 Inspect Browser Requests

Open Developer Tools:

```text
F12
```

Navigate to the Network tab.

Reload the application.

Inspect the requests and record:

- Requested URLs.
- HTTP methods.
- Status codes.
- Content types.
- Redirects.
- Static resources.
- PHP endpoints.

This provides a useful reference for constructing your wordlist.

### 5.3 Create an Observation File

Create:

```text
mutillidae-observations.md
```

Record:

```text
Application:
OWASP Mutillidae II

Target:
http://mutillidae.localhost/

Deployment:
Docker Compose

Database:
Initialized / Not Initialized

Observed application pages:
-

Observed training categories:
-

Observed static resources:
-

Authentication behavior:
-

Additional observations:
-
```

---

## 6. Establish an HTTP Baseline

A baseline describes how the application responds before automated discovery begins.

### 6.1 Inspect the Home Page

Run:

```bash
curl -i http://mutillidae.localhost/
```

Inspect:

- HTTP status code.
- Server response headers.
- Content type.
- Redirect behavior.
- Response body.

### 6.2 Inspect a Known Application Page

Use a URL observed in the browser's Network panel.

For example:

```bash
curl -i http://mutillidae.localhost/index.php
```

Compare the response with the home page.

### 6.3 Inspect a Missing Resource

Run:

```bash
curl -i http://mutillidae.localhost/this-resource-should-not-exist/
```

Record:

- Status code.
- Response size.
- Content type.
- Response body.

This request provides a reference for interpreting later results.

### 6.4 Record the Baseline

Create:

```text
baseline.md
```

Use this structure:

```text
Target:
http://mutillidae.localhost/

Home page:
Status:
Content-Type:
Response size:

Known application page:
Path:
Status:
Content-Type:
Response size:

Missing resource:
Path:
Status:
Content-Type:
Response size:

Redirect behavior:
-

Notes:
-
```

---

## 7. Create a Custom Wordlist

Create the wordlist directory:

```bash
mkdir -p ~/dirsearch-labs/mutillidae/wordlists
```

Create:

```text
mutillidae-paths.txt
```

Add these candidate entries:

```text
index.php
home.php
login.php
logout.php
register.php
user-info.php
user-info
documentation
docs
includes
classes
javascript
styles
images
index
robots.txt
favicon.ico
```

These are candidate names for discovery exercises.

The actual application structure may differ by version. A candidate appearing in the wordlist does not mean that the corresponding resource exists.

### 7.1 Inspect the Wordlist

```bash
cat ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt
```

Count the entries:

```bash
wc -l ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt
```

### 7.2 Why Use a Custom Wordlist?

A focused wordlist is useful because it:

- Reduces unnecessary requests.
- Makes results easier to interpret.
- Reflects the application's observed structure.
- Helps compare manual and automated discovery.
- Provides a reproducible starting point.

A good wordlist should be based on the target application's technologies and observed behavior.

---

## 8. Perform the First Dirsearch Scan

Navigate to your Dirsearch installation:

```bash
cd ~/dirsearch
```

Run the basic scan:

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt
```

### 8.1 Understand the Results

Pay attention to:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Redirects.
- Content types.
- Unexpected errors.

Do not assume that every result represents a unique application resource.

### 8.2 Record the Results

Create:

```text
unauthenticated-results.md
```

Record:

```text
Target:
http://mutillidae.localhost/

Authentication:
Unauthenticated

Discovered paths:
-

Status codes:
-

Redirects:
-

Interesting responses:
-

Manual verification:
-

Notes:
-
```

### 8.3 Interpret Common Responses

| Status | Possible Meaning |
|---|---|
| 200 | The server returned a successful response |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 401 | Authentication required |
| 403 | Access forbidden |
| 404 | Resource not found |
| 500 | Internal server error |

A successful response does not automatically mean that a resource is sensitive.

A forbidden response does not automatically mean that the resource is nonexistent.

Always verify the response manually.

---

## 9. Perform Extension Discovery

Mutillidae is a PHP application and also uses static resources.

Test common extensions:

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt \
  -e php,txt,html,js,css
```

### 9.1 Understand the Extensions

| Extension | Typical Purpose |
|---|---|
| `.php` | Server-side PHP |
| `.txt` | Text files |
| `.html` | Static HTML |
| `.js` | JavaScript |
| `.css` | Stylesheets |

### 9.2 Compare the Results

Compare the basic scan and extension scan.

Record:

- New file candidates.
- Repeated paths.
- Different status codes.
- Different response sizes.
- Unexpected redirects.

### 9.3 Inspect Interesting Results

Choose a discovered PHP path and verify it manually:

```bash
curl -i http://mutillidae.localhost/REPLACE_WITH_DISCOVERED_PATH
```

Replace the placeholder with an actual result.

Check whether the response matches the expected application behavior.

---

## 10. Discover Additional Application Resources

Now create a second wordlist based on the paths you observed in the application.

Create:

```text
mutillidae-observed-paths.txt
```

Add candidate names from the visible navigation and Network panel.

For example:

```text
index.php
login.php
logout.php
set-up-database.php
user-info.php
```

These are examples, not a guaranteed list of active endpoints.

### 10.1 Why Create a Second Wordlist?

The first wordlist was based on general application conventions.

The second wordlist is based on actual observations.

This is an important distinction.

```text
General Application Knowledge
             |
             v
       Initial Wordlist
             |
             v
      First Dirsearch Scan
             |
             v
      Browser Inspection
             |
             v
      Observed Endpoints
             |
             v
       Refined Wordlist
             |
             v
       Second Scan
```

### 10.2 Run the Refined Scan

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-observed-paths.txt
```

Compare the results with the first scan.

Document which paths were discovered only after refining the wordlist.

---

## 11. Understand Authentication

Mutillidae provides account-related functionality.

Some application pages may behave differently depending on whether a user is authenticated.

### 11.1 Inspect the Login Interface

Open the application's login page using the navigation menu.

Observe:

- Login form.
- Form action.
- HTTP method.
- Input names.
- Cookies.
- Redirect behavior.

Do not assume that every application version uses identical login routes or credentials.

Use the account functionality provided by your local installation.

### 11.2 Understand Session Cookies

After logging in, inspect the browser's cookies.

Open:

```text
Developer Tools → Application/Storage → Cookies
```

Alternatively, inspect the login request and subsequent requests in the Network panel.

Record:

- Cookie names.
- Cookie attributes.
- Session-related values.
- Whether the cookie changes after authentication.

Do not publish actual session values.

### 11.3 Authentication and Authorization

Remember the distinction:

| Concept | Meaning |
|---|---|
| Authentication | Identifies the user |
| Authorization | Determines what the user can access |
| Session | Maintains information about the authenticated interaction |
| Cookie | Carries session-related information between requests |

A valid session does not necessarily grant access to every application resource.

---

## 12. Perform an Authenticated Scan

Only perform this exercise if your local Mutillidae installation provides a working account and you have successfully authenticated.

### 12.1 Obtain Your Local Session Cookie

1. Log in to Mutillidae through the browser.
2. Open Developer Tools.
3. Navigate to the Network panel.
4. Select a request made after login.
5. Inspect its request headers.
6. Identify the session-related cookie.
7. Copy only the cookie information needed for your own local test.

Use the cookie names and values actually observed in your browser.

Do not assume that every Mutillidae version uses the same session cookie name.

### 12.2 Set the Cookie Temporarily

For illustration, suppose your browser shows a cookie named `PHPSESSID`.

You can temporarily define:

```bash
export MUTILLIDAE_COOKIE='PHPSESSID=YOUR_SESSION_VALUE'
```

Replace the placeholder with your actual local session cookie.

If the application uses multiple required cookies, include the relevant cookie pairs separated by semicolons.

### 12.3 Run the Authenticated Scan

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt \
  -H "Cookie: $MUTILLIDAE_COOKIE"
```

### 12.4 Compare the Results

Compare the authenticated scan with the unauthenticated scan.

Look for:

- Changed status codes.
- Different redirects.
- Different response sizes.
- Newly accessible pages.
- Resources that remain restricted.

Record the findings:

```text
Target:
http://mutillidae.localhost/

Authentication:
Authenticated local session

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

### 12.5 Remove the Temporary Variable

When finished:

```bash
unset MUTILLIDAE_COOKIE
```

Remember that environment variables do not prevent all forms of accidental secret exposure.

Avoid including real cookies in command history, scripts, screenshots, or reports.

---

## 13. Analyze Redirects and Application Behavior

Redirects can make content discovery more difficult.

For example, an application may redirect a user to a login page or another application route.

### 13.1 Inspect the Initial Response

```bash
curl -i http://mutillidae.localhost/REPLACE_WITH_DISCOVERED_PATH
```

Look for:

```http
HTTP/1.1 302 Found
Location: ...
```

Record the destination.

### 13.2 Follow Redirects

```bash
curl -i -L http://mutillidae.localhost/REPLACE_WITH_DISCOVERED_PATH
```

Compare the final response with the original response.

### 13.3 What Should You Look For?

- Does the resource redirect to another page?
- Does the redirect depend on authentication?
- Does the final response contain the expected content?
- Is the response a generic application page?
- Does the resource return a different status after login?

### 13.4 Understand the Difference

| Observation | Possible Interpretation |
|---|---|
| 302 to login | Authentication may be required |
| 301 to another path | Canonical URL or permanent redirect |
| 403 | Access is denied |
| 200 with generic content | Application may be returning a common response |
| 500 | Application or server-side processing error |

A redirect should be investigated, not automatically classified as a missing resource.

---

## 14. Identify Soft 404 and Generic Responses

Some applications return similar responses for nonexistent paths.

This can create false positives during content discovery.

### 14.1 Test a Nonexistent Path

```bash
curl -i http://mutillidae.localhost/definitely-not-a-real-page/
```

Record:

- Status code.
- Response size.
- Content type.
- Response body.

### 14.2 Compare With a Discovered Path

```bash
curl -i http://mutillidae.localhost/REPLACE_WITH_DISCOVERED_PATH
```

Compare the two responses.

### 14.3 Interpret the Difference

Consider:

- Are the response bodies identical?
- Are the response sizes similar?
- Is the content type different?
- Does one response redirect?
- Does one response contain an application-specific page?

A `200 OK` response alone does not prove that the requested resource exists.

For more advanced filtering, revisit:

- Lab 19 — Status Code Filtering
- Lab 20 — Response Size and Text Filters
- Lab 21 — Soft 404 and Wildcard Responses

---

## 15. Save and Inspect Reports

Create a report directory:

```bash
mkdir -p ~/dirsearch-labs/mutillidae/reports
```

### 15.1 Generate a JSON Report

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt \
  -O json \
  -o ~/dirsearch-labs/mutillidae/reports/unauthenticated.json
```

### 15.2 Generate a CSV Report

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt \
  -O csv \
  -o ~/dirsearch-labs/mutillidae/reports/unauthenticated.csv
```

### 15.3 Generate an Authenticated Report

After obtaining a valid local session:

```bash
python3 dirsearch.py \
  -u http://mutillidae.localhost/ \
  -w ~/dirsearch-labs/mutillidae/wordlists/mutillidae-paths.txt \
  -H "Cookie: $MUTILLIDAE_COOKIE" \
  -O json \
  -o ~/dirsearch-labs/mutillidae/reports/authenticated.json
```

### 15.4 Inspect the Reports

List the report files:

```bash
ls -lh ~/dirsearch-labs/mutillidae/reports/
```

Inspect JSON:

```bash
python3 -m json.tool \
  ~/dirsearch-labs/mutillidae/reports/unauthenticated.json
```

Inspect CSV:

```bash
head -n 10 \
  ~/dirsearch-labs/mutillidae/reports/unauthenticated.csv
```

### Important: Report Security

Before sharing a report, inspect it for:

- Session cookies.
- Authentication headers.
- Internal environment details.
- Sensitive request information.
- Local account information.

Never publish active session values.

Report formats and their internal structures can vary by Dirsearch version. Inspect the generated output before writing scripts that process it.

---

## 16. Manual Verification

Automated discovery produces candidates.

Manual verification determines whether those candidates represent meaningful application resources.

Choose at least five results from your scan.

For each result:

1. Copy the discovered path.
2. Request it using curl.
3. Record the status code.
4. Inspect the response headers.
5. Inspect the response body.
6. Check whether it redirects.
7. Compare it with the missing-path baseline.
8. Record your conclusion.

### Verification Table

| Discovered Path | Status | Redirect | Content Type | Verified |
|---|---|---|---|---|
| Resource 1 | Record | Record | Record | Yes / No |
| Resource 2 | Record | Record | Record | Yes / No |
| Resource 3 | Record | Record | Record | Yes / No |
| Resource 4 | Record | Record | Record | Yes / No |
| Resource 5 | Record | Record | Record | Yes / No |

### What Counts as a Verified Discovery?

A verified discovery should have a response that is meaningfully different from the application's missing-resource behavior.

For example:

- A valid application page.
- A real static file.
- A distinct application endpoint.
- A resource with a meaningful redirect.
- A protected resource that behaves differently after authentication.

Document ambiguous results instead of automatically classifying them as valid findings.

---

## 17. Troubleshooting

### Problem 1 — Docker Containers Do Not Start

Check:

```bash
docker compose ps
```

Inspect:

```bash
docker compose logs
```

Possible causes:

- Docker is not running.
- A required port is already occupied.
- A container failed during initialization.
- An image could not be downloaded.

### Problem 2 — Port 80 Is Already in Use

Check:

```bash
sudo ss -ltnp
```

Look for a process listening on port 80.

You may need to stop a conflicting local web server or change the host port mapping while preserving the required application configuration.

If you change the host port, update the target URL accordingly.

### Problem 3 — `mutillidae.localhost` Does Not Resolve

Test:

```bash
getent hosts mutillidae.localhost
```

Then test the local service:

```bash
curl -i http://127.0.0.1/
```

Inspect the Docker port mappings.

Do not assume that a failed hostname request means the container is stopped.

### Problem 4 — Database Initialization Warning

The first visit may show a database initialization warning.

Use the application's database setup link or the documented local setup request:

```bash
curl http://127.0.0.1/set-up-database.php
```

Reload the application afterward.

### Problem 5 — Dirsearch Cannot Connect

Check:

- Container status.
- Host port mapping.
- Target hostname.
- Target protocol.
- Local DNS resolution.
- Whether the application is responding through curl.

### Problem 6 — Too Many Similar Results

Possible cause:

The application may return generic responses for nonexistent paths.

Solution:

- Inspect a known missing path.
- Compare response sizes.
- Compare response bodies.
- Review redirect behavior.
- Use appropriate filtering only after understanding the baseline.

### Problem 7 — Authenticated Scan Does Not Change the Results

Possible causes:

- The session cookie is incorrect.
- The session has expired.
- The cookie header is incomplete.
- The application does not require authentication for the tested paths.
- The selected paths are publicly accessible.

Obtain a fresh session and inspect the browser's actual requests.

### Problem 8 — Unexpected Server Errors

A `500 Internal Server Error` may indicate application-side problems.

Inspect the container logs:

```bash
docker compose logs www
```

Do not automatically interpret a server error as a valid discovered resource.

---

## 18. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Exposing Mutillidae publicly | The application is deliberately vulnerable | Restrict access to loopback |
| Ignoring the expected hostname | Application behavior may depend on the host | Use `mutillidae.localhost` |
| Starting scans before database initialization | The application may return setup warnings | Initialize the database first |
| Using only generic wordlists | Application-specific paths may be missed | Build a focused wordlist |
| Treating every 200 as a valid resource | Generic responses can create false positives | Verify response content |
| Treating every redirect as a missing page | Redirects may be part of normal application behavior | Inspect the destination |
| Reusing an expired cookie | Requests may become unauthenticated | Obtain a fresh session |
| Publishing session values | Session cookies are authentication credentials | Redact sensitive information |
| Ignoring the baseline | False positives become harder to identify | Test a missing path first |
| Assuming source directories are web-accessible | Filesystem paths and HTTP paths differ | Verify with curl |
| Ignoring application version differences | Paths and behavior may change | Record the installed version |
| Sharing unreviewed reports | Reports may contain sensitive data | Inspect and sanitize output |

---

## 19. Practical Exercises

### Exercise 1 — Environment Preparation

- [ ] Verify Docker.
- [ ] Verify Docker Compose.
- [ ] Clone the Mutillidae Docker deployment repository.
- [ ] Inspect the Compose configuration.
- [ ] Restrict published ports to loopback.
- [ ] Start the containers.
- [ ] Verify the application hostname.
- [ ] Initialize the database.

### Exercise 2 — Application Reconnaissance

- [ ] Open the home page.
- [ ] Inspect the navigation menu.
- [ ] Identify training categories.
- [ ] Inspect browser Network requests.
- [ ] Identify PHP endpoints.
- [ ] Identify static resources.
- [ ] Document your observations.

### Exercise 3 — Baseline Analysis

- [ ] Inspect the home page with curl.
- [ ] Inspect a known application page.
- [ ] Request a nonexistent path.
- [ ] Record status codes.
- [ ] Record response sizes.
- [ ] Compare response bodies.

### Exercise 4 — Basic Discovery

- [ ] Create a custom wordlist.
- [ ] Run Dirsearch.
- [ ] Record discovered resources.
- [ ] Identify redirects.
- [ ] Identify forbidden responses.
- [ ] Manually verify at least five results.

### Exercise 5 — Extension Discovery

- [ ] Test PHP files.
- [ ] Test text files.
- [ ] Test HTML files.
- [ ] Test JavaScript files.
- [ ] Test CSS files.
- [ ] Compare the results.

### Exercise 6 — Wordlist Refinement

- [ ] Inspect the application navigation.
- [ ] Identify additional candidate paths.
- [ ] Create a second wordlist.
- [ ] Run another scan.
- [ ] Compare both scans.
- [ ] Document newly discovered resources.

### Exercise 7 — Authentication Analysis

- [ ] Inspect the login interface.
- [ ] Log in using a local training account if available.
- [ ] Inspect session cookies.
- [ ] Run an authenticated scan.
- [ ] Compare authenticated and unauthenticated results.
- [ ] Remove temporary cookie variables.
- [ ] Verify that no active session values appear in your reports.

### Exercise 8 — Reporting

- [ ] Generate a JSON report.
- [ ] Generate a CSV report.
- [ ] Inspect the report contents.
- [ ] Verify selected findings.
- [ ] Create a comparison table.
- [ ] Document ambiguous results.
- [ ] Sanitize reports before sharing.

---

## 20. Independent Challenge

Perform a small content discovery assessment without copying the example wordlist.

Your task is to build a wordlist using information gathered from the Mutillidae application itself.

### Challenge Requirements

1. Explore the application manually.
2. Identify at least ten candidate paths.
3. Create a custom wordlist.
4. Run Dirsearch against the local application.
5. Identify at least five interesting responses.
6. Manually verify those responses.
7. Compare the results with a missing-resource baseline.
8. Save the results in JSON format.
9. Write a short assessment summary.

### Expected Assessment Summary

Use this structure:

```text
# Mutillidae Content Discovery Assessment

## Target
http://mutillidae.localhost/

## Environment
Local Docker Compose deployment

## Discovery Method
Dirsearch

## Wordlist
Custom application-specific wordlist

## Authentication
Unauthenticated / Authenticated

## Findings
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

Do not execute vulnerability payloads or exploit discovered resources. This challenge focuses on content discovery and HTTP response analysis.

---

## 21. Knowledge Check

**Q1.** What is OWASP Mutillidae II?

**Q2.** Why is Mutillidae useful for content discovery practice?

**Q3.** Which Docker repository is used in this lab?

**Q4.** Why does the deployment expect the hostname `mutillidae.localhost`?

**Q5.** Which service is responsible for hosting the Mutillidae web application?

**Q6.** Why should host port bindings be restricted to loopback?

**Q7.** Why might the application display a database initialization warning on first access?

**Q8.** What is the purpose of inspecting the application through browser Developer Tools?

**Q9.** Why should you establish a baseline before running Dirsearch?

**Q10.** Why is an application-specific wordlist useful?

**Q11.** Does every directory in the source code have to be accessible through HTTP?

**Q12.** Why might a discovered PHP page return a redirect?

**Q13.** What is the difference between authentication and authorization?

**Q14.** Why should session cookies be treated as sensitive information?

**Q15.** Why can authenticated and unauthenticated scans produce different results?

**Q16.** What is a soft 404 response?

**Q17.** Why is a `200 OK` response not sufficient proof that a resource exists?

**Q18.** What should you inspect when a response returns `302 Found`?

**Q19.** Why should a discovered resource be manually verified?

**Q20.** What is the purpose of comparing response sizes and bodies?

**Q21.** Why should generated reports be inspected before sharing?

**Q22.** What is the difference between general wordlist discovery and wordlist refinement based on observed application paths?

---

## 22. Lab Completion Criteria

This lab is complete when:

- You can deploy Mutillidae II using Docker Compose.
- You can restrict the environment to local access.
- You can initialize the application database.
- You understand the application's basic navigation.
- You can inspect HTTP requests using browser Developer Tools.
- You can establish an HTTP baseline.
- You can create a custom wordlist.
- You can perform basic content discovery.
- You can perform extension discovery.
- You can refine a wordlist using observed application paths.
- You understand authentication-related behavior.
- You can compare authenticated and unauthenticated responses.
- You can identify potential false positives.
- You can manually verify discovered resources.
- You can generate and inspect JSON and CSV reports.
- You can document findings without exposing sensitive session information.

**Expected Result:** You can perform a structured Dirsearch content discovery assessment against a local Mutillidae II application and explain how application structure, authentication, redirects, and response behavior influence the results.

---

## 23. Cleanup

Navigate to the Docker repository:

```bash
cd ~/dirsearch-labs/mutillidae-dockerhub
```

Stop the containers:

```bash
docker compose down
```

This removes the Compose containers and network.

Named volumes may remain so that persistent data can be retained.

If you intentionally want to remove the persistent volumes and reset the training environment:

```bash
docker compose down -v
```

**Warning:** Removing volumes deletes persistent application data, including database and LDAP data stored in those volumes.

Only use this command when you want a complete reset.

---

## 24. Official References

- [OWASP Mutillidae II — OWASP Project](https://owasp.org/projects/mutillidae-ii)
- [OWASP Mutillidae II — Project Information](https://owasp.github.io/www-project-mutillidae-ii/)
- [Mutillidae DockerHub Deployment — Official Repository](https://github.com/webpwnized/mutillidae-dockerhub)
- [Mutillidae Docker Build Repository](https://github.com/webpwnized/mutillidae-docker)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Docker Compose — Official Documentation](https://docs.docker.com/compose/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>