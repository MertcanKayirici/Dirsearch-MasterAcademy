

# Quiz 04 — Answer Key
## Part 04: Recursion and Filtering

**Academy:** Dirsearch Master Academy  
**Quiz:** Quiz 04 — Recursion and Filtering  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points

---

## 1. Answer Summary

| Question | Correct Answer | Points |
|---|---|---:|
| 01 | B | 5 |
| 02 | A | 5 |
| 03 | A | 5 |
| 04 | B | 5 |
| 05 | B | 5 |
| 06 | A | 5 |
| 07 | A | 5 |
| 08 | A | 5 |
| 09 | B | 5 |
| 10 | A | 5 |
| 11 | B | 5 |
| 12 | A | 5 |
| 13 | A | 5 |
| 14 | A | 5 |
| 15 | A | 5 |
| 16 | A | 5 |
| 17 | A | 5 |
| 18 | A | 5 |
| 19 | A | 5 |
| 20 | B | 5 |

---

## 2. Detailed Explanations

### Question 01 — Recursive Scanning

**Correct Answer: B**

Recursive scanning allows Dirsearch to continue discovery inside directories identified during the initial scan.

For example, if `/admin/` is discovered, recursive scanning can investigate paths beneath that directory.

### Question 02 — Enabling Recursion

**Correct Answer: A**

```bash
-r
```

The `-r` option enables recursive scanning.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -r
```

### Question 03 — Scanning Discovered Directories

**Correct Answer: A**

When a directory such as `/admin/` is discovered, Dirsearch may use it as another starting point for content discovery.

This can reveal nested resources that would not be found by scanning only the root path.

### Question 04 — Maximum Recursion Depth

**Correct Answer: B**

```bash
--max-recursion-depth
```

This option limits how deeply Dirsearch can continue recursive discovery.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -r --max-recursion-depth 2
```

This helps prevent excessive recursive exploration.

### Question 05 — Controlling Recursion Depth

**Correct Answer: B**

Recursion can significantly increase the number of requests generated during a scan.

Limiting recursion depth helps control:

- Request volume.
- Execution time.
- Assessment scope.
- Unnecessary directory exploration.

### Question 06 — Recursion Status Codes

**Correct Answer: A**

```bash
--recursion-status
```

This option specifies which HTTP response status codes can trigger recursive scanning.

It allows the tester to control which discovered responses are considered suitable for further directory exploration.

### Question 07 — Deep Recursive Scanning

**Correct Answer: A**

The `--deep-recursive` option controls deeper recursive discovery behavior.

It is useful when the assessment requires exploring nested directory structures beyond the initial discovery level.

### Question 08 — Force Recursive Scanning

**Correct Answer: A**

```bash
--force-recursive
```

This option forces recursive scanning behavior when normal recursive discovery conditions are not met.

It can be useful when the tester deliberately wants to explore additional paths within the defined assessment scope.

### Question 09 — Subdirectory Configuration

**Correct Answer: B**

```bash
--subdirs
```

This option specifies subdirectories to scan.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --subdirs admin,api
```

This helps focus discovery on selected application paths.

### Question 10 — Excluding Subdirectories

**Correct Answer: A**

```bash
--exclude-subdirs
```

This option excludes specified subdirectories from recursive scanning.

It helps prevent Dirsearch from exploring paths that are outside the assessment scope or are not relevant to the current task.

### Question 11 — HTTP 200

**Correct Answer: B**

HTTP 200 generally indicates that the server successfully handled the request.

However, a 200 response does not guarantee that the requested resource exists as expected. Soft-404 behavior can produce misleading results.

### Question 12 — HTTP 404

**Correct Answer: A**

HTTP 404 indicates that the requested resource was not found.

It is a common response during content discovery when a candidate path does not correspond to an available resource.

### Question 13 — Including Status Codes

**Correct Answer: A**

```bash
-i
```

The `-i` option includes response status codes in the output.

This makes it easier to interpret the HTTP responses returned by the target.

### Question 14 — Excluding Status Codes

**Correct Answer: A**

```bash
-x
```

The `-x` option excludes specified HTTP status codes from the results.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -x 404
```

This can help reduce irrelevant output.

### Question 15 — Status Code Filtering

**Correct Answer: A**

Status code filtering helps focus the results on responses relevant to the assessment.

It can reduce noise, but status codes should not be treated as definitive proof that a resource exists or is accessible.

### Question 16 — Excluding Response Sizes

**Correct Answer: A**

```bash
--exclude-sizes
```

This option excludes responses based on their size.

It is useful when the application repeatedly returns responses with identical or otherwise irrelevant sizes.

### Question 17 — Minimum and Maximum Response Size

**Correct Answer: A**

The options:

```bash
--min-response-size
--max-response-size
```

allow response size boundaries to be configured.

This helps narrow the results to responses within a selected size range.

### Question 18 — Excluding Response Text

**Correct Answer: A**

```bash
--exclude-text
```

This option excludes responses containing specified text.

For example, an application may return a generic error message for nonexistent paths. Excluding responses containing that message can help reduce false positives.

### Question 19 — Soft-404 Responses

**Correct Answer: A**

A soft-404 occurs when a nonexistent resource returns a response that looks successful, often with HTTP 200.

For example:

```text
GET /this-path-does-not-exist

HTTP/1.1 200 OK
```

The response may contain a generic page explaining that the requested content was not found.

This can confuse automated discovery tools.

### Question 20 — Wildcard and Soft-404 Behavior

**Correct Answer: B**

If nonexistent paths consistently return HTTP 200 with the same generic response, the application may be using soft-404 or wildcard response behavior.

The tester should:

1. Compare responses for known existing and nonexistent paths.
2. Examine response sizes.
3. Inspect response content.
4. Identify repeated response patterns.
5. Configure appropriate filtering.
6. Manually verify interesting findings.

A status code alone is not sufficient to confirm a discovered resource.

---

## 3. Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 90–100 | Excellent | Continue to Part 05 |
| 80–85 | Good | Review missed questions |
| 70–75 | Pass | Review weak topics |
| 50–65 | Needs Improvement | Repeat relevant lessons and labs |
| 0–45 | Insufficient | Revisit Part 04 fundamentals |

**Important:** A passing score demonstrates theoretical understanding. Practical recursive scanning and response analysis are still necessary.

---

## 4. Recommended Review Areas

| Topic | Review Focus |
|---|---|
| Recursive scanning | `-r` |
| Recursion depth | `--max-recursion-depth` |
| Recursion status | `--recursion-status` |
| Deep recursion | `--deep-recursive` |
| Forced recursion | `--force-recursive` |
| Subdirectory scanning | `--subdirs` |
| Subdirectory exclusion | `--exclude-subdirs` |
| Status code inclusion | `-i` |
| Status code exclusion | `-x` |
| Response size filtering | `--exclude-sizes` |
| Size boundaries | `--min-response-size`, `--max-response-size` |
| Text filtering | `--exclude-text` |
| Soft-404 analysis | Response comparison and verification |

---

## 5. Completion Checklist

- [ ] All 20 questions have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Recursive scanning is understood.
- [ ] Recursion depth configuration is understood.
- [ ] Recursion status configuration is understood.
- [ ] Subdirectory scanning is understood.
- [ ] HTTP status code filtering is understood.
- [ ] Response size filtering is understood.
- [ ] Text-based filtering is understood.
- [ ] Soft-404 behavior is understood.
- [ ] A score of at least 70 has been achieved.

---

## 6. Next Step

After completing Quiz 04, continue with:

**Part 05 — Performance and Proxy**

Next quiz:

`06_Quizzes/Part_05_Performance_and_Proxy/Quiz_05.md`

