# Part 04 — Recursive Discovery and Filters

This part focuses on advanced content discovery techniques using Dirsearch.

You will learn how to enumerate nested application paths, control recursive scanning behavior, define explicit scan locations, and filter responses based on HTTP status codes, response sizes, and response content.

You will also investigate soft 404 and wildcard response behavior to understand how misleading application responses can affect automated discovery.

## Learning Objectives

By completing this part, you will be able to:

- Perform recursive directory and file discovery.
- Control recursion depth and recursion status codes.
- Scan explicitly selected subdirectories.
- Include or exclude HTTP status codes.
- Filter responses using size and content conditions.
- Identify soft 404 and wildcard response behavior.
- Use automatic calibration to reduce misleading results.
- Verify discovered resources through manual HTTP requests.

## Labs

| Lab | Title | Main Topics |
|---|---|---|
| 16 | [Recursive Scanning](16_Recursive_Scanning.md) | Recursive discovery, `-r`, nested paths |
| 17 | [Recursion Depth and Status](17_Recursion_Depth_and_Status.md) | `--max-recursion-depth`, `--recursion-status` |
| 18 | [Subdirectory Scanning](18_Subdirectory_Scanning.md) | `--subdirs`, explicit scan locations |
| 19 | [Status Code Filtering](19_Status_Code_Filtering.md) | `-i`, `-x`, HTTP status filtering |
| 20 | [Response Size and Text Filters](20_Response_Size_and_Text_Filters.md) | `--exclude-sizes`, `--min-response-size`, `--max-response-size`, `--exclude-text`, `--exclude-regex` |
| 21 | [Soft 404 and Wildcard Responses](21_Soft_404_and_Wildcard_Responses.md) | Soft 404, wildcard responses, `--auto-calibration` |

## Recommended Learning Order

Complete the labs in numerical order.

The progression is designed to move from basic recursive discovery toward more advanced response analysis:

1. **Recursive Discovery:** Learn how Dirsearch continues enumeration into discovered directories.
2. **Recursion Control:** Configure recursion depth and eligible response status codes.
3. **Targeted Scanning:** Define specific subdirectories to include in an assessment.
4. **Status Filtering:** Control which HTTP status codes are included or excluded.
5. **Response Filtering:** Analyze response sizes and content to reduce irrelevant results.
6. **False Positive Analysis:** Identify soft 404 and wildcard behavior and investigate automatic calibration.

## Practice Environment

The labs use local training applications and controlled HTTP responses.

Recommended environment:

- Python 3.11+
- Dirsearch
- curl
- A local HTTP server
- Custom wordlists
- A terminal environment

All exercises should be performed against local training applications or systems for which you have explicit authorization.

## Completion Criteria

Part 04 is complete when you can:

- [ ] Perform recursive scans.
- [ ] Configure recursion depth.
- [ ] Select recursion status codes.
- [ ] Scan multiple explicit subdirectories.
- [ ] Include and exclude HTTP status codes.
- [ ] Apply response size filters.
- [ ] Apply text and regular expression filters.
- [ ] Recognize soft 404 responses.
- [ ] Identify wildcard response behavior.
- [ ] Use automatic calibration.
- [ ] Manually verify potentially valid discoveries.

## Next Part

**Part 05 — Performance and Proxy**

The next part focuses on controlling scan performance, managing request rates, handling connection problems, and routing requests through HTTP and SOCKS proxies.

Upcoming labs:

- Lab 22 — Thread Configuration
- Lab 23 — Rate Limit and Retry Handling
- Lab 24 — Timeout and Connection Errors
- Lab 25 — HTTP and SOCKS Proxy

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>