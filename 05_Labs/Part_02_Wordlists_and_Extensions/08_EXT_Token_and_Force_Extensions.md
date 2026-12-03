# Lab 08 — EXT Token and Force Extensions

## 1. Lab Overview

In this lab, you will explore two important Dirsearch wordlist features:

- `%EXT%` — A placeholder that is replaced with extensions selected using `-e`.
- `-f` / `--force-extensions` — Adds extension and directory variations to wordlist entries that do not contain `%EXT%`.

These features help you understand how Dirsearch generates candidate paths from wordlists.

You will practice:

- Creating wordlists with `%EXT%`.
- Understanding extension substitution.
- Using `-f` with ordinary wordlists.
- Comparing normal extension handling and forced extensions.
- Using `%NOFORCE%` to exclude individual entries from forced extension handling.
- Previewing generated wordlists.

**Difficulty:** Intermediate

**Estimated Time:** 30–40 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 05 — Basic Wordlist Usage
- Lab 06 — Custom Wordlists
- Lab 07 — Extension Discovery

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain the purpose of `%EXT%`.
2. Understand how `-e` interacts with `%EXT%`.
3. Use `-f` to force extension variations.
4. Explain the difference between `%EXT%` and `-f`.
5. Use `%NOFORCE%` to exclude selected entries from forced extension handling.
6. Preview generated wordlist entries.
7. Choose the appropriate extension strategy for a wordlist.

---

## 3. Understand the `%EXT%` Token

The `%EXT%` token is a special placeholder used inside wordlist entries.

Dirsearch replaces this placeholder with the extensions supplied through `-e`.

Consider this wordlist:

```text
index.%EXT%
about.%EXT%
config.%EXT%
```

Now execute:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/ext-token.txt \
  -e php,html,json
```

The placeholder is expanded using the selected extensions.

Conceptually, the generated candidates include:

```text
index
index.php
index.html
index.json

about
about.php
about.html
about.json

config
config.php
config.html
config.json
```

The original candidate without an extension is also retained.

### Important

Dirsearch does not automatically append every selected extension to every ordinary wordlist entry.

In normal extension handling, `%EXT%` is the placeholder that tells Dirsearch where extension substitution should happen.

This is an important difference from tools that automatically append extensions to all candidates.

---

## 4. Create a Wordlist with `%EXT%`

Create a dedicated file:

```bash
cat > ~/dirsearch-labs/wordlists/ext-token.txt <<'EOF'
index.%EXT%
about.%EXT%
status.%EXT%
config.%EXT%
EOF
```

Inspect the file:

```bash
cat ~/dirsearch-labs/wordlists/ext-token.txt
```

You should see four entries containing `%EXT%`.

### 4.1 Preview the Generated Wordlist

Run:

```bash
cd ~/dirsearch
```

Then:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/ext-token.txt \
  -e php,html,json \
  --wordlist-status
```

Dirsearch displays the resolved wordlist information and generated entry count without performing the scan.

Use this feature to understand how the placeholder affects wordlist generation.

### 4.2 Run the Actual Scan

Now remove `--wordlist-status`:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/ext-token.txt \
  -e php,html,json
```

Review the results.

---

## 5. Understand Force Extensions (`-f`)

Some wordlists do not contain `%EXT%`.

For example, many general-purpose dictionaries contain entries such as:

```text
admin
login
dashboard
config
backup
```

If you specify extensions using only `-e`, Dirsearch does not automatically append those extensions to every ordinary entry.

The `-f` option changes this behavior.

It tells Dirsearch to generate extension variations for wordlist entries.

### 5.1 Basic Syntax

```bash
python3 dirsearch.py \
  -u TARGET \
  -w WORDLIST \
  -e EXTENSIONS \
  -f
```

The long form is:

```bash
--force-extensions
```

### 5.2 Example

Consider this wordlist:

```text
admin
api
config
```

Run:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/force-test.txt \
  -e php,html \
  -f \
  --wordlist-status
```

Conceptually, the generated candidates include:

```text
admin
admin.php
admin.html
admin/

api
api.php
api.html
api/

config
config.php
config.html
config/
```

Notice that `-f` generates more than just extension variations.

It also generates a directory-style candidate ending in `/`.

---

## 6. Create a Force Extensions Wordlist

Create the following file:

```bash
cat > ~/dirsearch-labs/wordlists/force-test.txt <<'EOF'
admin
api
config
backup
dashboard
EOF
```

Inspect it:

```bash
cat ~/dirsearch-labs/wordlists/force-test.txt
```

Preview the generated entries:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/force-test.txt \
  -e php,html \
  -f \
  --wordlist-status
```

Now run the scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/force-test.txt \
  -e php,html \
  -f
```

Review the output.

Compare it with the scan you performed using `%EXT%`.

---

## 7. Understand `%NOFORCE%`

Sometimes you want to force extensions for most wordlist entries but exclude a specific entry.

Dirsearch supports the `%NOFORCE%` marker for this purpose.

Consider:

```text
admin
api%NOFORCE%
config
```

Run with:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/no-force-test.txt \
  -e php,html \
  -f \
  --wordlist-status
```

The conceptual behavior is:

- `admin` receives extension and directory variations.
- `api%NOFORCE%` is kept as an unforced entry.
- `config` receives extension and directory variations.

The `%NOFORCE%` marker is a wordlist instruction, not part of the intended URL path.

### 7.1 Create the Example

```bash
cat > ~/dirsearch-labs/wordlists/no-force-test.txt <<'EOF'
admin
api%NOFORCE%
config
EOF
```

Preview the generated entries:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/no-force-test.txt \
  -e php,html \
  -f \
  --wordlist-status
```

Inspect the generated wordlist information and compare the treatment of the three entries.

---

## 8. Compare `%EXT%` and `-f`

These features solve different wordlist problems.

| Feature | `%EXT%` | `-f` |
|---|---|---|
| Purpose | Replaces an extension placeholder | Forces extension variations |
| Wordlist requirement | Contains `%EXT%` | Does not require `%EXT%` |
| Applies to | Entries using the placeholder | Ordinary wordlist entries |
| Directory variation | Not the primary purpose | Generates `/` variations |
| Typical use | Template-style wordlists | General dictionaries |

### Example A — `%EXT%`

Wordlist:

```text
index.%EXT%
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w example.txt \
  -e php,html
```

Conceptual candidates:

```text
index
index.php
index.html
```

### Example B — Force Extensions

Wordlist:

```text
index
```

Command:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w example.txt \
  -e php,html \
  -f
```

Conceptual candidates:

```text
index
index.php
index.html
index/
```

The choice depends on how the wordlist is structured and what candidate variations you want.

---

## 9. Understand the Relationship with `--overwrite-extensions`

Dirsearch also provides:

```bash
--overwrite-extensions
```

This option addresses a different situation.

Consider a wordlist containing:

```text
login.html
dashboard.html
config.html
```

You want to test additional extensions such as `php` and `jsp`.

Use:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/overwrite-test.txt \
  -e php,jsp \
  --overwrite-extensions \
  --wordlist-status
```

This allows selected extensions to be applied to entries that already have extensions.

Some extensions are excluded from overwrite behavior, including examples such as `.log`, `.json`, `.xml`, and media extensions.

Do not confuse this with `%EXT%` or `-f`.

| Option | Main Purpose |
|---|---|
| `%EXT%` | Placeholder substitution |
| `-f` | Force extension and directory variations |
| `--overwrite-extensions` | Apply selected extensions to eligible entries that already have extensions |

---

## 10. Practical Tasks

### Task 1 — Create a Placeholder Wordlist

- [ ] Create `ext-token.txt`.
- [ ] Add at least four entries using `%EXT%`.
- [ ] Preview the generated wordlist.
- [ ] Run a scan using `php,html,json`.

### Task 2 — Use Force Extensions

- [ ] Create `force-test.txt`.
- [ ] Add at least five ordinary entries.
- [ ] Run a preview using `-f`.
- [ ] Identify extension variations.
- [ ] Identify directory-style variations.

### Task 3 — Test `%NOFORCE%`

- [ ] Create `no-force-test.txt`.
- [ ] Add two ordinary entries.
- [ ] Add one entry containing `%NOFORCE%`.
- [ ] Preview the generated wordlist.
- [ ] Compare the generated candidates.

### Task 4 — Compare the Three Extension Features

Create a short comparison using:

- `%EXT%`
- `-f`
- `--overwrite-extensions`

Explain which wordlist structure is appropriate for each feature.

### Task 5 — Analyze Request Expansion

Use this example:

Wordlist:

```text
admin
api
config
```

Extensions:

```text
php,html
```

Force extensions:

```text
-f
```

Write down the conceptual candidate variations for all three entries.

Explain why forced extension handling can increase the number of HTTP requests.

---

## 11. Common Mistakes

| Mistake | Explanation |
|---|---|
| Expecting `-e` to append extensions to every word | Normal extension handling uses `%EXT%` for substitution |
| Using `-f` without understanding its effect | It also generates directory-style variations |
| Including `%NOFORCE%` without `-f` | It is intended to control force-extension behavior |
| Confusing `-f` with `--overwrite-extensions` | They serve different purposes |
| Ignoring wordlist previews | You may not realize how many candidates are generated |
| Selecting too many extensions | Can unnecessarily increase request volume |
| Assuming every generated candidate exists | Candidate generation does not confirm discovery |

---

## 12. Knowledge Check

1. What does `%EXT%` represent?
2. Which option supplies extensions for `%EXT%`?
3. Does Dirsearch automatically append extensions to every ordinary wordlist entry?
4. What does `-f` do?
5. What additional candidate variation does `-f` generate?
6. What is the purpose of `%NOFORCE%`?
7. What is the difference between `-f` and `--overwrite-extensions`?
8. Why should you preview generated wordlists?
9. How can extension expansion increase request volume?
10. When would you prefer `%EXT%` over `-f`?

---

## 13. Lab Completion Criteria

This lab is complete when:

- You understand `%EXT%` substitution.
- You have created and used a placeholder wordlist.
- You have used `-f` with an ordinary wordlist.
- You have tested `%NOFORCE%`.
- You understand the purpose of `--overwrite-extensions`.
- You have previewed generated wordlist entries.
- You can explain the differences between the three approaches.

**Expected Result:** You can control how Dirsearch generates extension-based candidates from different wordlist formats.

---

## 14. Next Lab

**Lab 09 — Prefixes, Suffixes and Case**

In the next lab, you will learn how to generate additional candidate variations using:

- Custom prefixes.
- Custom suffixes.
- Lowercase transformations.
- Uppercase transformations.
- Capitalized variations.

You will use these techniques to expand candidate coverage without manually writing every variation.

---

## 15. Official References

- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>