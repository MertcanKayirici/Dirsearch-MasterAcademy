# Lab 07 — Extension Discovery

## 1. Lab Overview

In this lab, you will learn how to use file extensions during content discovery with Dirsearch.

Web applications may expose files with different extensions. A candidate such as `config` could correspond to `config.php`, `config.json`, or another file type.

Dirsearch allows you to specify extensions so that candidate names can be tested with those extensions.

You will practice:

- Understanding extension-based discovery.
- Using the `-e` option.
- Testing multiple extensions.
- Building extension-focused wordlists.
- Comparing scan results.
- Understanding extension selection limitations.

**Difficulty:** Beginner to Intermediate

**Estimated Time:** 25–35 minutes

**Target:** Local training application

**Prerequisites:**
- Lab 01 — Lab Environment
- Lab 03 — First Dirsearch Scan
- Lab 05 — Basic Wordlist Usage
- Lab 06 — Custom Wordlists

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why file extensions matter during content discovery.
2. Use `-e` to specify extensions.
3. Test multiple extensions in one scan.
4. Create wordlists suitable for extension discovery.
5. Compare results from different extension selections.
6. Recognize common extension discovery mistakes.

---

## 3. What Is Extension Discovery?

A file extension is the suffix that commonly identifies a file's format or type.

Examples:

| Extension | Common Usage |
|---|---|
| `.php` | PHP scripts |
| `.html` | HTML documents |
| `.js` | JavaScript files |
| `.css` | Stylesheets |
| `.json` | JSON data |
| `.xml` | XML documents |
| `.txt` | Plain-text files |
| `.bak` | Backup files |

During content discovery, knowing which extensions to test can improve the relevance of your candidate paths.

Consider the candidate:

```text
config
```

Depending on the application, possible paths might include:

```text
config.php
config.json
config.xml
config.txt
```

Without extension testing, a wordlist containing only `config` may not test these specific filenames.

### Important Concept

An extension is a candidate-generation input. It does not prove that a file exists or that the target uses a particular technology.

---

## 4. Understand the `-e` Option

Dirsearch uses `-e` or `--extensions` to specify extensions.

Basic syntax:

```bash
python3 dirsearch.py -u TARGET -e EXTENSIONS
```

Example:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -e html,txt,json
```

This tells Dirsearch to use the specified extensions during discovery.

You can use the long option as well:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  --extensions html,txt,json
```

The extension values are comma-separated.

### 4.1 What Does Dirsearch Test?

Suppose your wordlist contains:

```text
about
status
notes
```

And your extension selection is:

```text
html,json,txt
```

The resulting candidate filenames can include:

```text
about.html
about.json
about.txt

status.html
status.json
status.txt

notes.html
notes.json
notes.txt
```

The exact requests depend on the wordlist, target URL, and other options.

---

## 5. Prepare an Extension Wordlist

For this exercise, create a wordlist containing names without extensions.

Navigate to your lab directory:

```bash
mkdir -p ~/dirsearch-labs/wordlists
```

Create the file:

```bash
cat > ~/dirsearch-labs/wordlists/extension-test.txt <<'EOF'
index
about
status
style
notes
EOF
```

Inspect the file:

```bash
cat ~/dirsearch-labs/wordlists/extension-test.txt
```

Count its entries:

```bash
wc -l ~/dirsearch-labs/wordlists/extension-test.txt
```

The list contains five candidate names.

We will test these names with different extensions.

---

## 6. Run Your First Extension Scan

Start the local HTTP server if it is not already running.

For the training webroot:

```bash
cd ~/dirsearch-labs/lab-webroot
python3 -m http.server 8000 --bind 127.0.0.1
```

Open another terminal and navigate to your Dirsearch repository:

```bash
cd ~/dirsearch
```

Run the scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/extension-test.txt \
  -e html,json,css,txt
```

Dirsearch will test the candidate names with the selected extensions.

### 6.1 Expected Candidate Paths

The combinations include paths such as:

```text
/index.html
/index.json
/index.css
/index.txt

/about.html
/about.json
/about.css
/about.txt

/status.html
/status.json
/status.css
/status.txt
```

Some paths may not exist.

For example, the local training application includes:

```text
index.html
about.html
api/status.json
assets/style.css
backup/notes.txt
```

Notice that some files are located inside subdirectories.

A root-level candidate such as `status.json` is not equivalent to:

```text
api/status.json
```

The target URL and wordlist must account for the correct path structure.

---

## 7. Test Different Extension Combinations

Different applications may use different file types.

Let's compare three extension selections.

### 7.1 HTML and Text Files

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/extension-test.txt \
  -e html,txt
```

### 7.2 JSON and XML Files

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/extension-test.txt \
  -e json,xml
```

### 7.3 Static Resource Extensions

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/extension-test.txt \
  -e css,js
```

Compare the results.

| Extension Selection | Typical Candidate Types |
|---|---|
| `html,txt` | Web pages and text files |
| `json,xml` | Structured data files |
| `css,js` | Static frontend resources |

These are example groupings, not rules about which extensions every application must use.

---

## 8. Build an Extension-Focused Wordlist

A useful wordlist should contain names that make sense for the target application.

For example, consider a fictional API application.

Potential candidate names:

```text
status
health
config
users
settings
version
```

Create a dedicated wordlist:

```bash
cat > ~/dirsearch-labs/wordlists/api-files.txt <<'EOF'
status
health
config
users
settings
version
EOF
```

Run an extension-focused scan:

```bash
python3 dirsearch.py \
  -u http://127.0.0.1:8000/ \
  -w ~/dirsearch-labs/wordlists/api-files.txt \
  -e json,xml,txt
```

The generated candidates may include:

```text
status.json
status.xml
status.txt

health.json
health.xml
health.txt

config.json
config.xml
config.txt
```

This technique is useful when you have a reason to test specific file types.

---

## 9. Understand Extension Selection Strategy

Selecting extensions should be based on available information.

Consider these examples:

| Application Context | Possible Extensions |
|---|---|
| Static website | `html`, `css`, `js` |
| PHP application | `php`, `html`, `txt` |
| API application | `json`, `xml` |
| Configuration discovery | `json`, `xml`, `ini`, `conf` |
| Backup discovery | `bak`, `old`, `zip`, `tar` |

These are candidate-selection examples, not guarantees about application implementation.

### Practical Recommendation

Start with a small set of relevant extensions.

Expand the selection when you have evidence that additional file types may be useful.

Testing every possible extension can increase the number of requests without necessarily improving discovery quality.

---

## 10. Understand the Relationship Between Wordlists and Extensions

Wordlists and extensions work together.

Consider:

**Wordlist:**

```text
admin
config
status
```

**Extensions:**

```text
php,json,html
```

The combination expands the candidate set.

<text weight="semibold">Conceptual example:</text>

```text
Wordlist Entries
       |
       v
    admin
    config
    status
       |
       v
 Extension Selection
   php, json, html
       |
       v
 Generated Candidates
       |
       v
 HTTP Requests
       |
       v
 Response Analysis
```

The wordlist supplies candidate names.

The extension selection supplies additional filename variations.

Together, they determine which candidate paths Dirsearch tests.

---

## 11. Common Mistakes

| Mistake | Explanation |
|---|---|
| Selecting unrelated extensions | Increases unnecessary requests |
| Forgetting commas | Multiple extensions must be comma-separated |
| Assuming an extension proves technology | File extensions alone are not reliable technology identification |
| Using only extensionless candidates without extension testing | Some files may be missed |
| Ignoring directory structure | A file may exist below a subdirectory rather than at the root |
| Using an excessively broad extension list | Can increase scan size without useful coverage |
| Assuming every candidate exists | Wordlists contain possibilities, not confirmed paths |

---

## 12. Practical Tasks

### Task 1 — Create an Extension Wordlist

- [ ] Create `extension-test.txt`.
- [ ] Add at least five extensionless candidate names.
- [ ] Inspect the file.
- [ ] Count its entries.

### Task 2 — Test Multiple Extensions

- [ ] Run a scan using `-e html,txt,json`.
- [ ] Record the results.
- [ ] Run another scan using `-e css,js`.
- [ ] Compare the results.

### Task 3 — Build an API Dictionary

- [ ] Create `api-files.txt`.
- [ ] Add at least six API-related candidate names.
- [ ] Test the list with `json,xml,txt`.
- [ ] Record which candidates appear relevant.

### Task 4 — Analyze Candidate Generation

Using this wordlist:

```text
login
config
status
```

And these extensions:

```text
php,json,html
```

Write down all expected filename combinations.

How many combinations are generated from three candidate names and three extensions?

### Task 5 — Review Your Strategy

Answer the following:

- Which extensions were useful for the local training application?
- Which extensions produced irrelevant candidates?
- Why should extension selection depend on application context?
- How does an extension selection affect the number of candidate requests?

---

## 13. Knowledge Check

1. What does the `-e` option do?
2. What is the long form of `-e`?
3. How do you specify multiple extensions?
4. What happens when you combine a wordlist with multiple extensions?
5. Why might an API application use JSON files?
6. Does selecting the `php` extension prove that the target uses PHP?
7. Why should you avoid selecting every possible extension?
8. Why does the target's directory structure matter?
9. What is the difference between a candidate filename and a confirmed discovery?
10. How would you choose extensions for a static website?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You understand extension-based discovery.
- You have used `-e` successfully.
- You have tested multiple extension combinations.
- You have created an extension-focused wordlist.
- You understand how wordlists and extensions work together.
- You can select extensions based on application context.

**Expected Result:** You can use Dirsearch extension selection to expand candidate filenames and perform more targeted file discovery.

---

## 15. Next Lab

**Lab 08 — EXT Token and Force Extensions**

In the next lab, you will explore two additional extension-related capabilities.

You will learn:

- How the `%EXT%` token works.
- How extension placeholders are used in wordlists.
- What `-f` does.
- How forced extension handling differs from normal extension selection.
- When these features are useful.

---

## 16. Official References

- [Dirsearch — Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Dirsearch — CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Dirsearch — Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch — Official Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>