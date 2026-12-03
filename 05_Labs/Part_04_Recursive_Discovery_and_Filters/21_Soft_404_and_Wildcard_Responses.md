# Lab 21 — Soft 404 and Wildcard Responses

## 1. Lab Overview

In this lab, you will learn how to identify soft 404 responses and wildcard response behavior during web content discovery.

A web application does not always return an HTTP 404 status code when a requested resource does not exist.

Some applications return:

```http
HTTP/1.1 200 OK
```

even when the requested path is invalid.

Other applications return a generic response for every unknown URL. This behavior can make automated content discovery tools report many misleading results.

These situations are commonly associated with:

- Soft 404 responses.
- Wildcard responses.
- Generic error pages.
- Application fallback routes.
- Dynamic response content.

Dirsearch provides automatic calibration to help identify and filter certain wildcard or soft-404 response patterns.

In this lab, you will:

- Understand the difference between hard 404 and soft 404 responses.
- Identify wildcard response behavior.
- Compare responses from existing and nonexistent paths.
- Establish a baseline using manual requests.
- Analyze response status codes, sizes, and content.
- Use `--auto-calibration`.
- Compare calibrated and uncalibrated scans.
- Verify potentially interesting results manually.

**Difficulty:** Intermediate

**Estimated Time:** 45–60 minutes

**Target:** Local training application

**Prerequisites:**

- Lab 19 — Status Code Filtering
- Lab 20 — Response Size and Text Filters

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain what a hard 404 response is.
2. Explain what a soft 404 response is.
3. Understand wildcard response behavior.
4. Recognize generic responses returned for nonexistent paths.
5. Compare existing and nonexistent resources.
6. Establish a baseline before scanning.
7. Understand the purpose of automatic calibration.
8. Use `--auto-calibration`.
9. Compare scan results with and without calibration.
10. Manually verify potentially valid discoveries.

---

## 3. Understanding HTTP 404 Responses

When a requested resource does not exist, a web server commonly returns:

```http
HTTP/1.1 404 Not Found
```

Example:

```bash
curl -i http://127.0.0.1:8000/this-page-does-not-exist/
```

A typical response might contain:

```http
HTTP/1.1 404 Not Found
Content-Type: text/html

<html>
<body>
<h1>404 Not Found</h1>
</body>
</html>
```

This is known as a hard 404 response.

The HTTP status code clearly indicates that the requested resource was not found.

### Why Does This Matter?

Content discovery tools use HTTP responses to help identify potentially interesting resources.

A conventional 404 response is generally easy to distinguish from a successful response.

However, not every application follows this behavior.

---

## 4. Understanding Soft 404 Responses

A soft 404 occurs when an application returns content indicating that a resource does not exist but uses a successful HTTP status code.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<html>
<body>
<h1>Page Not Found</h1>
<p>The requested resource does not exist.</p>
</body>
</html>
```

The application returns HTTP 200, but the page content indicates that the resource is missing.

### Hard 404 vs. Soft 404

| Characteristic | Hard 404 | Soft 404 |
|---|---|---|
| HTTP status | Usually 404 | Often 200 |
| Resource exists | No | No |
| Error message | Usually present | Usually present |
| Can mislead automated discovery | Less likely | More likely |
| Requires content analysis | Sometimes | Often |

### Example

Imagine scanning these paths:

```text
/admin/
/dashboard/
/private/
/random-page/
/unknown-resource/
```

The application returns:

```text
/admin/              200
/dashboard/          200
/private/            200
/random-page/        200
/unknown-resource/   200
```

If all responses contain the same generic missing-page message, the status code alone cannot distinguish real resources from nonexistent ones.

This is why response analysis is important.

---

## 5. Understanding Wildcard Responses

Wildcard response behavior occurs when an application or server responds to many different paths with a common response pattern.

For example:

```text
/random-one/       200
/random-two/       200
/random-three/     200
/random-four/      200
```

All paths might return the same generic application page.

This can happen because of:

- Application routing rules.
- Single-page application fallback behavior.
- Custom error handling.
- Reverse proxy configuration.
- Web server rewrite rules.
- Generic application responses.

### Example Response

```html
<html>
<body>
<h1>Welcome to the Application</h1>
<p>The requested page is unavailable.</p>
</body>
</html>
```

The same response may be returned regardless of the requested path.

### Why Is This a Problem?

A directory discovery tool may interpret every HTTP 200 response as a potentially valid resource.

The result could contain hundreds or thousands of misleading entries.

Example:

```text
200  /admin/
200  /dashboard/
200  /private/
200  /random/
200  /unknown/
200  /anything/
```

The output appears interesting, but most of these paths may not represent real resources.

---

## 6. Soft 404 vs. Wildcard Responses

These concepts are related but not identical.

| Concept | Description |
|---|---|
| Hard 404 | A missing resource returns an HTTP 404 status. |
| Soft 404 | A missing resource returns a success status with missing-page content. |
| Wildcard response | Many different paths return a common or similar response pattern. |

A wildcard response may produce soft 404 behavior, but not every wildcard response is necessarily a soft 404.

For example, an application might return its normal homepage for every unknown path.

That is wildcard behavior even if the page does not explicitly display a not-found message.

---

## 7. Understanding Automatic Calibration

Dirsearch provides:

```text
--auto-calibration
```

This option enables automatic calibration to help identify wildcard or soft-404 response behavior.

The tool can use calibration requests to establish a response pattern and help avoid reporting responses that resemble the detected generic behavior.

### Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  --auto-calibration
```

### Example

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/soft404-wordlist.txt \
  --auto-calibration
```

### Important Considerations

- Calibration helps identify certain repetitive response patterns.
- It does not guarantee that every false positive will be removed.
- Dynamic pages may produce different responses for similar requests.
- A legitimate resource may resemble a generic response.
- Manual verification is still necessary.

Automatic calibration should be treated as an aid to response analysis, not a guarantee of perfect discovery.

---

## 8. Preparing the Training Environment

For this lab, you will create a local application with three different response behaviors:

1. A normal application with valid resources.
2. A soft 404 response.
3. A wildcard response for unknown paths.

Create a workspace:

```bash
mkdir -p ~/dirsearch-labs/soft404-lab
cd ~/dirsearch-labs/soft404-lab
```

Create:

```text
server.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class TrainingHandler(BaseHTTPRequestHandler):

    def send_page(self, status, body):
        body_bytes = body.encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body_bytes)))
        self.end_headers()

        if self.command != "HEAD":
            self.wfile.write(body_bytes)

    def do_GET(self):
        path = self.path.split("?")[0]

        if path == "/":
            self.send_page(
                200,
                "<html><body><h1>Training Portal</h1></body></html>"
            )

        elif path == "/admin/":
            self.send_page(
                200,
                "<html><body><h1>Admin Dashboard</h1>"
                "<p>Administrative interface.</p></body></html>"
            )

        elif path == "/api/":
            self.send_page(
                200,
                "<html><body><h1>API Documentation</h1>"
                "<p>API endpoint information.</p></body></html>"
            )

        elif path == "/about/":
            self.send_page(
                200,
                "<html><body><h1>About Training Portal</h1>"
                "<p>Application information.</p></body></html>"
            )

        elif path.startswith("/soft404/"):
            self.send_page(
                200,
                "<html><body><h1>Page Not Found</h1>"
                "<p>The requested resource does not exist.</p>"
                "</body></html>"
            )

        else:
            self.send_page(
                200,
                "<html><body><h1>Welcome to Training Portal</h1>"
                "<p>The requested page is unavailable.</p>"
                "</body></html>"
            )

    def do_HEAD(self):
        self.do_GET()

    def log_message(self, format, *args):
        print(f"[{self.command}] {self.path}")


server = HTTPServer(("127.0.0.1", 8000), TrainingHandler)

print("Soft 404 lab server running at http://127.0.0.1:8000")

server.serve_forever()
```

### Understanding the Training Endpoints

| Endpoint | Behavior | Purpose |
|---|---|---|
| `/` | Normal 200 response | Application homepage |
| `/admin/` | Normal 200 response | Valid resource |
| `/api/` | Normal 200 response | Valid resource |
| `/about/` | Normal 200 response | Valid resource |
| `/soft404/anything/` | 200 with not-found content | Soft 404 behavior |
| Any other unknown path | Generic 200 response | Wildcard behavior |

The server intentionally returns HTTP 200 for nonexistent paths.

This simulates application behavior that can confuse automated content discovery tools.

---

## 9. Start the Training Server

Start the application:

```bash
cd ~/dirsearch-labs/soft404-lab
python3 server.py
```

Keep the server running.

Target:

```text
http://127.0.0.1:8000/
```

Open another terminal.

### Verify a Valid Resource

```bash
curl -i http://127.0.0.1:8000/admin/
```

Expected behavior:

```text
HTTP 200
Admin Dashboard
```

### Verify a Soft 404 Resource

```bash
curl -i http://127.0.0.1:8000/soft404/missing-page/
```

Expected behavior:

```text
HTTP 200
Page Not Found
```

### Verify a Wildcard Response

```bash
curl -i http://127.0.0.1:8000/random-page/
```

Expected behavior:

```text
HTTP 200
Welcome to Training Portal
```

Now try another nonexistent path:

```bash
curl -i http://127.0.0.1:8000/another-random-page/
```

The application returns the same generic response pattern.

---

## 10. Prepare a Wordlist

Create:

```text
~/dirsearch-labs/soft404-wordlist.txt
```

Add:

```text
admin/
api/
about/
dashboard/
private/
random/
unknown/
soft404/
soft404/missing-page/
soft404/test/
```

Inspect the wordlist:

```bash
cat ~/dirsearch-labs/soft404-wordlist.txt
```

The wordlist contains:

- Valid application paths.
- Nonexistent paths.
- Paths that trigger soft 404 behavior.
- Paths that trigger wildcard responses.

---

## 11. Exercise 1 — Perform an Uncalibrated Scan

Run a normal scan without automatic calibration.

```bash
cd ~/dirsearch

python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/soft404-wordlist.txt
```

Observe the results.

Because the training application returns HTTP 200 for many nonexistent paths, the scan may report multiple paths as successful responses.

### Record Your Findings

| Path | Status | Response Content | Expected Classification |
|---|---:|---|---|
| `/admin/` | | | Valid |
| `/api/` | | | Valid |
| `/about/` | | | Valid |
| `/dashboard/` | | | Wildcard |
| `/private/` | | | Wildcard |
| `/random/` | | | Wildcard |
| `/unknown/` | | | Wildcard |
| `/soft404/missing-page/` | | | Soft 404 |
| `/soft404/test/` | | | Soft 404 |

Use the actual results from your scan.

### Questions

1. How many paths returned HTTP 200?
2. Which paths are actually valid resources?
3. Which paths represent wildcard behavior?
4. Which paths represent soft 404 behavior?
5. Why is the status code insufficient to classify these results?

---

## 12. Exercise 2 — Compare Response Content

Now inspect several responses manually.

Valid resource:

```bash
curl -sS http://127.0.0.1:8000/admin/
```

Wildcard response:

```bash
curl -sS http://127.0.0.1:8000/dashboard/
```

Another wildcard response:

```bash
curl -sS http://127.0.0.1:8000/private/
```

Soft 404 response:

```bash
curl -sS http://127.0.0.1:8000/soft404/missing-page/
```

Compare the returned HTML.

### Analysis

You should notice:

- Valid resources have their own content.
- Wildcard paths return a common application response.
- Soft 404 paths return a not-found message with HTTP 200.

### Tasks

- [ ] Inspect at least two valid resources.
- [ ] Inspect at least two wildcard paths.
- [ ] Inspect at least two soft 404 paths.
- [ ] Record their response content.
- [ ] Explain how the responses differ.

---

## 13. Exercise 3 — Compare Response Sizes

Use curl to measure downloaded body sizes.

```bash
curl -sS -o /dev/null \
  -w "Size: %{size_download} bytes\n" \
  http://127.0.0.1:8000/admin/
```

Repeat for:

```text
/api/
/about/
/dashboard/
/private/
/random/
/soft404/missing-page/
/soft404/test/
```

Record your observations.

| Path | Response Size | Response Type |
|---|---:|---|
| `/admin/` | | Valid |
| `/api/` | | Valid |
| `/about/` | | Valid |
| `/dashboard/` | | Wildcard |
| `/private/` | | Wildcard |
| `/random/` | | Wildcard |
| `/soft404/missing-page/` | | Soft 404 |
| `/soft404/test/` | | Soft 404 |

### Questions

1. Do wildcard paths have matching response sizes?
2. Do soft 404 paths have matching response sizes?
3. Can response size help identify generic responses?
4. Why should you also compare response content?

---

## 14. Exercise 4 — Use Automatic Calibration

Now run the scan with automatic calibration enabled.

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/soft404-wordlist.txt \
  --auto-calibration
```

Observe the output.

Compare the calibrated scan with the uncalibrated scan.

### Record Your Findings

| Observation | Without Calibration | With Calibration |
|---|---|---|
| Valid resources | | |
| Wildcard responses | | |
| Soft 404 responses | | |
| Number of reported results | | |
| False positives | | |

### Questions

1. Did automatic calibration change the reported results?
2. Were any generic responses filtered?
3. Were all valid resources retained?
4. Did calibration remove every misleading response?
5. Why should you not assume calibration is perfect?

**Important:** Calibration behavior depends on how the application responds to the calibration requests and how those responses compare with candidate responses. Do not assume a particular result count. Record the actual behavior of your installed Dirsearch version.

---

## 15. Exercise 5 — Investigate Calibration Limitations

Automatic calibration is useful, but it has limitations.

Consider these situations:

### Scenario A — Dynamic Content

The application includes a changing request identifier:

```text
Request ID: 12345
```

Another request returns:

```text
Request ID: 67890
```

The responses may have different sizes even though they represent the same generic page.

### Scenario B — Similar Valid Pages

Two legitimate resources might return similar HTML templates.

For example:

```text
/admin/
/dashboard/
```

Both may share navigation, CSS references, and footer content.

### Scenario C — Generic Homepage Fallback

The application returns its homepage for every unknown path.

This can make nonexistent paths appear valid.

### Tasks

For each scenario, explain:

1. Why automatic calibration might have difficulty identifying the behavior.
2. Which response characteristics you would inspect.
3. How you would verify a suspected resource manually.
4. Why manual verification remains important.

---

## 16. Exercise 6 — Combine Calibration with Other Filters

Automatic calibration can be used alongside other filtering options.

For example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/soft404-wordlist.txt \
  --auto-calibration \
  --exclude-text "Page Not Found"
```

This enables automatic calibration and also excludes responses containing the specified text.

You can also test response size filtering:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/soft404-wordlist.txt \
  --auto-calibration \
  --exclude-sizes 100B
```

The size value is illustrative. Replace it with a size observed in your environment.

### Tasks

- Run the calibrated scan.
- Add a text filter.
- Compare the output.
- Add a size filter.
- Compare the output again.
- Explain which filtering method helped identify the unwanted responses.

Do not combine filters blindly. Add them one at a time so you can understand their individual effects.

---

## 17. Manual Verification Workflow

When a scan reports a potentially valid resource, verify it.

### Step 1 — Request the Discovered Path

```bash
curl -i http://127.0.0.1:8000/admin/
```

### Step 2 — Request a Random Nonexistent Path

```bash
curl -i http://127.0.0.1:8000/random-path-that-does-not-exist/
```

### Step 3 — Compare Status Codes

Check whether both requests return the same status.

### Step 4 — Compare Response Sizes

```bash
curl -sS -o /dev/null \
  -w "%{size_download}\n" \
  http://127.0.0.1:8000/admin/
```

Repeat for the random nonexistent path.

### Step 5 — Compare Response Bodies

```bash
curl -sS http://127.0.0.1:8000/admin/
```

```bash
curl -sS http://127.0.0.1:8000/random-path-that-does-not-exist/
```

### Step 6 — Classify the Result

Determine whether the response represents:

- A valid resource.
- A hard 404.
- A soft 404.
- A wildcard response.
- An uncertain result requiring further investigation.

### Verification Principle

A successful HTTP status code does not automatically prove that a resource exists.

Always evaluate the complete response behavior.

---

## 18. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Treating every HTTP 200 as a valid resource | Soft 404 and wildcard responses may also return 200. | Inspect response content. |
| Ignoring response size | Similar response sizes can reveal repetitive behavior. | Establish a size baseline. |
| Assuming equal sizes prove identical content | Different pages can have equal sizes. | Compare actual response bodies. |
| Assuming calibration removes every false positive | Dynamic or unusual responses can evade simple pattern detection. | Verify results manually. |
| Assuming calibration only affects nonexistent paths | Legitimate resources can resemble generic responses. | Review important discoveries after calibration. |
| Applying filters without a baseline | You may not understand which responses were removed. | Run an unfiltered scan first. |
| Using a very small wordlist | You may not observe enough response patterns. | Include valid and invalid paths. |
| Ignoring application routing behavior | Framework fallbacks can produce misleading results. | Compare random paths with known resources. |
| Confusing soft 404 with wildcard behavior | They describe related but different response patterns. | Analyze both status and content behavior. |

---

## 19. Practical Exercises

### Exercise 1 — Identify Hard 404 and Soft 404

- [ ] Request a nonexistent path.
- [ ] Identify its HTTP status code.
- [ ] Inspect its response body.
- [ ] Determine whether it is a hard or soft 404.
- [ ] Explain your classification.

### Exercise 2 — Identify Wildcard Responses

- [ ] Request three different nonexistent paths.
- [ ] Compare their status codes.
- [ ] Compare their response sizes.
- [ ] Compare their response bodies.
- [ ] Determine whether the application uses wildcard behavior.

### Exercise 3 — Establish a Baseline

- [ ] Run Dirsearch without calibration.
- [ ] Record all reported paths.
- [ ] Identify valid resources.
- [ ] Identify suspected false positives.
- [ ] Save your observations.

### Exercise 4 — Enable Automatic Calibration

- [ ] Run the same scan with `--auto-calibration`.
- [ ] Record the results.
- [ ] Compare the result count.
- [ ] Identify which response patterns changed.
- [ ] Explain the differences.

### Exercise 5 — Manual Verification

- [ ] Select three potentially valid discoveries.
- [ ] Request each path with curl.
- [ ] Request random nonexistent paths.
- [ ] Compare response content.
- [ ] Classify each result.

### Exercise 6 — Build a Reliable Workflow

Create a short workflow that includes:

1. Baseline scanning.
2. Random-path testing.
3. Response comparison.
4. Automatic calibration.
5. Manual verification.
6. Result documentation.

Explain why you selected each step.

---

## 20. Knowledge Check

**Q1.** What is a hard 404 response?

**Q2.** What is a soft 404 response?

**Q3.** Can an application return HTTP 200 for a nonexistent resource?

**Q4.** What is wildcard response behavior?

**Q5.** Why can wildcard responses create false positives?

**Q6.** What is the purpose of `--auto-calibration`?

**Q7.** Does automatic calibration guarantee that all false positives will be removed?

**Q8.** Why should you compare a suspected resource with a random nonexistent path?

**Q9.** Can two different responses have the same response size?

**Q10.** Why is response content important during soft 404 analysis?

**Q11.** What is the difference between soft 404 and wildcard behavior?

**Q12.** Why should you run a baseline scan before enabling filters?

**Q13.** Why is manual verification still necessary after calibration?

**Q14.** What should you do when a response cannot be confidently classified?

---

## 21. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Every path returns HTTP 200 | Application uses wildcard or fallback responses. | Compare random paths with known resources. |
| Too many results appear | Generic responses may be reported as discoveries. | Inspect response content and enable calibration. |
| Calibration does not remove all misleading results | Responses may be dynamic or inconsistent. | Use manual verification and additional filters. |
| Valid resources disappear after calibration | Their responses may resemble the calibration pattern. | Investigate manually and compare response bodies. |
| Response sizes change between requests | Dynamic content or compression may affect measurements. | Compare multiple samples and inspect headers. |
| No results appear after calibration | The application may have a broad generic response pattern. | Review the baseline and test individual paths. |
| Results are difficult to classify | Multiple response patterns may exist. | Group paths by status, size, and content. |

---

## 22. Lab Completion Criteria

This lab is complete when:

- You understand hard 404 responses.
- You understand soft 404 responses.
- You understand wildcard response behavior.
- You can identify generic responses.
- You can compare valid and nonexistent paths.
- You can establish a response baseline.
- You can use `--auto-calibration`.
- You can compare calibrated and uncalibrated scans.
- You can verify discoveries manually.
- You can explain the limitations of automatic calibration.

**Expected Result:** You can recognize soft 404 and wildcard response patterns, use Dirsearch automatic calibration, and distinguish potentially valid resources from misleading responses through manual verification.

---

## 23. Next Part — Performance and Proxy

You have completed **Part 04 — Recursive Discovery and Filters**.

In the next part, you will focus on scan performance, request control, connection behavior, and proxy configuration.

The next lab is:

**Lab 22 — Thread Configuration**

Topics include:

- Understanding Dirsearch concurrency.
- Configuring `-t` / `--threads`.
- Comparing scan configurations.
- Understanding the relationship between concurrency and target load.
- Choosing appropriate settings for controlled assessments.
- Avoiding unnecessary request pressure.

---

## 24. Official References

- [Dirsearch — Usage Guide: Auto Calibration and Filters](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>