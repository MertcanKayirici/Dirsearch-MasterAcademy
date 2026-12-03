# 20 — Wordlist Case Transformations

## 1. Overview

Wordlist entries are not always written in the same letter case.

A web application may use lowercase paths, uppercase names, or capitalized resource names.

For example, these are different candidate paths:

```text
admin
Admin
ADMIN
```

Dirsearch supports three wordlist case transformations:

- **Lowercase:** Converts entries to lowercase.
- **Uppercase:** Converts entries to uppercase.
- **Capitalization:** Capitalizes the first letter of each entry.

These transformations are controlled by:

| Short Option | Long Option | Purpose |
|---|---|---|
| `-L` | `--lowercase` | Convert entries to lowercase |
| `-U` | `--uppercase` | Convert entries to uppercase |
| `-C` | `--capital` | Capitalize entries |

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand why path capitalization matters.
- Use all three case transformation options.
- Recognize the differences between lowercase, uppercase, and capitalization.
- Understand the impact of transformations on generated candidates.
- Preview wordlist processing before scanning.

---

## 2. Why Case Transformations Matter

URL paths can be case-sensitive.

For example, a server may treat these paths as different:

```text
/admin
/Admin
/ADMIN
```

On a case-sensitive server, these paths may resolve to different resources.

On another server, they may resolve to the same resource.

This behavior depends on the web server, application, and underlying routing or filesystem configuration.

Therefore, testing different capitalization patterns can help discover resources that would otherwise be missed.

### Example

Suppose the original wordlist contains:

```text
admin
login
dashboard
```

A lowercase-only scan generates:

```text
admin
login
dashboard
```

An uppercase transformation generates:

```text
ADMIN
LOGIN
DASHBOARD
```

A capitalization transformation generates:

```text
Admin
Login
Dashboard
```

Each transformation produces a different set of candidate paths.

---

## 3. Lowercase Transformation

The lowercase option is:

```bash
-L
```

Long form:

```bash
--lowercase
```

It converts wordlist entries to lowercase.

### Example

Original wordlist:

```text
Admin
LOGIN
Dashboard
API
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  -L
```

Transformed entries:

```text
admin
login
dashboard
api
```

### When Is It Useful?

Lowercase transformation is useful when:

- The application commonly uses lowercase paths.
- The source wordlist contains inconsistent capitalization.
- You want to normalize entries before discovery.

---

## 4. Uppercase Transformation

The uppercase option is:

```bash
-U
```

Long form:

```bash
--uppercase
```

It converts wordlist entries to uppercase.

### Example

Original wordlist:

```text
admin
login
dashboard
api
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  -U
```

Transformed entries:

```text
ADMIN
LOGIN
DASHBOARD
API
```

### When Is It Useful?

Uppercase transformation is useful when:

- The target application uses uppercase path names.
- You want to test uppercase route variations.
- You are working with a wordlist that needs consistent capitalization.

---

## 5. Capitalization Transformation

The capitalization option is:

```bash
-C
```

Long form:

```bash
--capital
```

It capitalizes the first letter of each wordlist entry.

### Example

Original wordlist:

```text
admin
login
dashboard
api
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  -C
```

Transformed entries:

```text
Admin
Login
Dashboard
Api
```

### Important Detail

Capitalization is not the same as uppercase.

Compare:

| Original | Uppercase (`-U`) | Capitalization (`-C`) |
|---|---|---|
| `admin` | `ADMIN` | `Admin` |
| `login` | `LOGIN` | `Login` |
| `dashboard` | `DASHBOARD` | `Dashboard` |
| `api` | `API` | `Api` |

---

## 6. Comparing the Three Transformations

Consider this original wordlist:

```text
admin
user
api
```

### Lowercase

```bash
-L
```

Result:

```text
admin
user
api
```

### Uppercase

```bash
-U
```

Result:

```text
ADMIN
USER
API
```

### Capitalization

```bash
-C
```

Result:

```text
Admin
User
Api
```

The transformations change the letter case of the entries rather than adding new prefixes or suffixes.

This is different from the wordlist expansion techniques covered in Lesson 19.

---

## 7. Using Case Transformations with Custom Wordlists

You can combine a custom wordlist with a case transformation.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --lowercase
```

You can also use the short option:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  -L
```

Both commands select lowercase transformation.

The same principle applies to uppercase and capitalization.

### Example with Uppercase

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --uppercase
```

### Example with Capitalization

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  --capital
```

---

## 8. Case Transformations and Wordlist Size

Case transformations modify entries; they should not be confused with independently generating every possible capitalization combination.

For example, given:

```text
admin
```

The lowercase transformation produces:

```text
admin
```

The uppercase transformation produces:

```text
ADMIN
```

The capitalization transformation produces:

```text
Admin
```

These are separate transformation modes.

Do not assume that selecting one option automatically generates all three variants.

### Practical Consideration

If you need to test multiple capitalization styles, plan separate runs or prepare a custom wordlist containing the variants you want to test.

This makes the intended candidate set easier to understand and review.

---

## 9. Previewing Wordlist Processing

Dirsearch provides:

```bash
--wordlist-status
```

This option displays resolved wordlist files and the generated entry count, then exits.

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w custom.txt \
  -L \
  --wordlist-status
```

You can use the same preview approach with:

```bash
-U
```

or:

```bash
-C
```

This helps verify the wordlist configuration before starting a scan.

For a more detailed inspection of the actual transformed entries, inspect the source implementation or create a small controlled test wordlist and compare the resulting behavior.

---

## 10. Case Transformations in a Practical Workflow

Use this workflow in a local lab or an explicitly authorized assessment.

### Step 1 — Create a Test Wordlist

Create:

`case-test.txt`

Contents:

```text
admin
Login
DASHBOARD
api
```

### Step 2 — Test Lowercase

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w case-test.txt \
  -L \
  --wordlist-status
```

### Step 3 — Test Uppercase

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w case-test.txt \
  -U \
  --wordlist-status
```

### Step 4 — Test Capitalization

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w case-test.txt \
  -C \
  --wordlist-status
```

### Step 5 — Compare the Results

Record the behavior of each transformation.

Consider:

- Which entries changed?
- Which entries already had the requested capitalization?
- Why might the target distinguish between different cases?

---

## 11. Common Mistakes

### Mistake 1 — Confusing Uppercase with Capitalization

These options are different:

```bash
-U
```

```bash
-C
```

For example:

```text
ADMIN
Admin
```

They do not produce the same result.

### Mistake 2 — Assuming Case Does Not Matter in URLs

Some servers and applications distinguish between uppercase and lowercase paths.

Do not assume that `/Admin` and `/admin` are equivalent.

### Mistake 3 — Expecting All Variants from One Option

The options select specific transformations.

They do not automatically generate every possible capitalization combination.

### Mistake 4 — Using the Wrong Option

Remember:

- `-L` means lowercase.
- `-U` means uppercase.
- `-C` means capitalization.

### Mistake 5 — Ignoring Wordlist Quality

Case transformation does not make an irrelevant wordlist useful.

Select candidates that make sense for the target application.

---

## 12. Practical Exercises

Use a local lab or an explicitly authorized target.

### Exercise 1 — Create a Wordlist

Create:

`case-exercise.txt`

Contents:

```text
admin
LOGIN
Dashboard
API
```

Identify which entries are already lowercase, uppercase, or capitalized.

### Exercise 2 — Lowercase

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w case-exercise.txt \
  -L \
  --wordlist-status
```

Explain the purpose of `-L`.

### Exercise 3 — Uppercase

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w case-exercise.txt \
  -U \
  --wordlist-status
```

Explain the difference between the original and transformed entries.

### Exercise 4 — Capitalization

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8080 \
  -w case-exercise.txt \
  -C \
  --wordlist-status
```

Compare the expected output with the uppercase transformation.

### Exercise 5 — Design a Case Testing Strategy

Imagine an application where the following paths are known to be case-sensitive:

```text
/admin
/Admin
/ADMIN
```

Explain how you would prepare a wordlist to test all three paths.

Which Dirsearch options would you use, and when would a custom wordlist be more appropriate?

---

## 13. Knowledge Check

**Question 1**

Which option converts wordlist entries to lowercase?

**Question 2**

Which option converts entries to uppercase?

**Question 3**

Which option capitalizes the first letter of each entry?

**Question 4**

What is the difference between `-U` and `-C`?

**Question 5**

Does `-L` automatically generate uppercase and capitalized variants?

**Question 6**

Why can case transformations matter during web path discovery?

**Question 7**

Which option can preview the generated wordlist entry count?

**Question 8**

If you need to test lowercase, uppercase, and capitalized variants, should you assume one transformation option generates all three?

### Answer Key

1. `-L` or `--lowercase`.
2. `-U` or `--uppercase`.
3. `-C` or `--capital`.
4. `-U` converts the entire entry to uppercase; `-C` capitalizes its first letter.
5. No.
6. Because some web servers and applications treat paths with different capitalization as different resources.
7. `--wordlist-status`.
8. No. Plan separate transformations or prepare a custom wordlist containing the required variants.

---

## 14. Key Takeaways

- Dirsearch supports three wordlist case transformations.
- `-L` converts entries to lowercase.
- `-U` converts entries to uppercase.
- `-C` capitalizes entries.
- Uppercase and capitalization are different operations.
- Case sensitivity depends on the target server and application.
- A single transformation should not be assumed to generate every capitalization variant.
- Use `--wordlist-status` to preview wordlist processing.
- Select case variations based on the application's behavior and assessment scope.

---

## 15. References

- [Dirsearch — Official Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>