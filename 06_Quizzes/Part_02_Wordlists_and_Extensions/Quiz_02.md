

# Quiz 02 — Wordlists and Extensions
## Part 02: Wordlist Management and Extension Discovery

**Academy:** Dirsearch Master Academy  
**Part:** 02 — Wordlists and Extensions  
**Total Questions:** 20  
**Maximum Score:** 100 Points  
**Passing Score:** 70 Points  
**Time Limit:** 30 Minutes  
**Question Type:** Multiple Choice

---

## 1. Quiz Overview

This quiz evaluates your understanding of wordlist management, extension discovery, filename variations, and advanced wordlist configuration in Dirsearch.

The questions focus on practical command usage and the ability to select appropriate discovery strategies.

## 2. Learning Objectives

After completing this quiz, you should be able to:

- Explain how wordlists influence content discovery.
- Select and configure custom wordlists.
- Understand extension-based discovery.
- Explain the purpose of the `%EXT%` token.
- Configure forced extensions.
- Understand prefixes, suffixes, and case variations.
- Work with multiple wordlists.
- Recognize how wordlist configuration affects scan coverage.

## 3. Instructions

1. Read every question carefully.
2. Select only one answer for each question.
3. Each question is worth 5 points.
4. Do not use external documentation while completing the quiz.
5. Record your answers using the answer format below.
6. Review the answer key after completing the quiz.

**Important:** This quiz is designed to evaluate your understanding, not your ability to memorize commands.

---

## 4. Questions

### Section A — Wordlist Fundamentals

**Question 01**

What is the primary purpose of a wordlist in Dirsearch?

A) To store HTTP response headers  
B) To provide candidate paths for discovery  
C) To configure the target server  
D) To save scan results automatically  

**Question 02**

Which argument specifies a custom wordlist?

A) `-u`  
B) `-e`  
C) `-w`  
D) `-t`  

**Question 03**

Why might a security tester use a custom wordlist instead of a general-purpose wordlist?

A) To disable HTTP requests  
B) To target paths relevant to a specific application  
C) To bypass all authentication mechanisms  
D) To prevent the server from returning errors  

**Question 04**

Which of the following is a valid example of using a custom wordlist?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt
```

B)
```bash
python3 dirsearch.py -w http://127.0.0.1:8000/ -u custom.txt
```

C)
```bash
python3 dirsearch.py -e custom.txt -u wordlist.txt
```

D)
```bash
python3 dirsearch.py --wordlist http://127.0.0.1:8000/
```

**Question 05**

What is an important consideration when selecting a wordlist?

A) Its filename must always be `common.txt`  
B) Its entries should be relevant to the target application  
C) It must contain only numeric values  
D) It must include complete URLs instead of paths  

---

### Section B — Extension Discovery

**Question 06**

What is the purpose of the `-e` argument?

A) To select HTTP methods  
B) To specify file extensions for discovery  
C) To enable recursive scanning  
D) To configure proxy authentication  

**Question 07**

Which command correctly specifies multiple extensions?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -e php,html,txt
```

B)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w php,html,txt
```

C)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -t php,html,txt
```

D)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -H php,html,txt
```

**Question 08**

Why is extension discovery useful?

A) It identifies possible files with specific extensions  
B) It automatically exploits discovered files  
C) It changes the server's file permissions  
D) It disables the need for a wordlist  

**Question 09**

What is the purpose of the `%EXT%` token in a wordlist?

A) It represents the target hostname  
B) It represents an extension placeholder that Dirsearch can expand  
C) It stores the HTTP response code  
D) It represents the scan thread count  

**Question 10**

Consider the following wordlist entry:

```text
index.%EXT%
```

If the configured extensions are `php,html`, which candidates can be generated?

A) `index.php` and `index.html`  
B) `php.index` and `html.index`  
C) `index.%php%` and `index.%html%`  
D) Only `index.%EXT%`  

---

### Section C — Forced Extensions and Filename Variations

**Question 11**

What does the `-f` option control?

A) Whether extensions are forced onto discovered paths  
B) Whether HTTP requests use POST  
C) Whether scan results are saved as JSON  
D) Whether recursive scanning is enabled  

**Question 12**

What is the purpose of `--overwrite-extensions`?

A) To remove all extensions from the wordlist  
B) To overwrite existing extensions with the configured extensions  
C) To disable extension discovery  
D) To rename the target directory  

**Question 13**

Which argument is used to exclude specific extensions?

A) `--exclude-text`  
B) `--exclude-status`  
C) `-X`  
D) `-w`  

**Question 14**

What is the purpose of the `--prefixes` option?

A) To add specified prefixes to candidate paths  
B) To remove the target URL prefix  
C) To change the HTTP protocol  
D) To filter responses by status code  

**Question 15**

What is the purpose of the `--suffixes` option?

A) To configure the output filename  
B) To add specified suffixes to candidate paths  
C) To remove file extensions  
D) To configure request timeouts  

---

### Section D — Wordlist Variations and Multiple Wordlists

**Question 16**

Which option enables lowercase variations of candidate paths?

A) `-L`  
B) `-U`  
C) `-C`  
D) `-X`  

**Question 17**

Which option enables uppercase variations of candidate paths?

A) `-L`  
B) `-U`  
C) `-C`  
D) `-f`  

**Question 18**

What is the purpose of the `-C` option?

A) To enable case-insensitive response filtering  
B) To generate capitalized variations of candidate paths  
C) To configure cookies  
D) To exclude HTTP status codes  

**Question 19**

Why might a tester use multiple wordlists during an assessment?

A) To combine different candidate path collections and improve discovery coverage  
B) To guarantee that every endpoint will be found  
C) To eliminate all false positives  
D) To prevent the target from receiving HTTP requests  

**Question 20**

You are assessing an authorized local PHP application. You have a custom wordlist containing entries such as:

```text
admin
login
backup
config
```

You also want to discover PHP and HTML files. Which command is the most appropriate?

A)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ -w custom.txt -e php,html
```

B)
```bash
python3 dirsearch.py -u custom.txt -e http://127.0.0.1:8000/
```

C)
```bash
python3 dirsearch.py -w custom.txt -t php,html
```

D)
```bash
python3 dirsearch.py -u http://127.0.0.1:8000/ --exclude-text php,html
```

---

## 5. Answer Submission Format

Record your answers in the following format:

```text
01-__
02-__
03-__
04-__
05-__
06-__
07-__
08-__
09-__
10-__
11-__
12-__
13-__
14-__
15-__
16-__
17-__
18-__
19-__
20-__
```

## 6. Scoring System

Each correct answer is worth 5 points.

| Score | Result |
|---|---|
| 90–100 | Excellent |
| 80–85 | Good |
| 70–75 | Pass |
| 50–65 | Needs Improvement |
| 0–45 | Insufficient |

**Passing Score:** 70/100

## 7. Completion Checklist

- [ ] I understand how wordlists work.
- [ ] I can configure custom wordlists.
- [ ] I understand extension discovery.
- [ ] I understand the `%EXT%` token.
- [ ] I can explain forced extensions.
- [ ] I understand prefixes and suffixes.
- [ ] I understand case variations.
- [ ] I can select appropriate wordlist configurations.
- [ ] I have completed all 20 questions.

---

## 8. Answer Key

After completing the quiz, review:

`06_Quizzes/Part_02_Wordlists_and_Extensions/Answer_Key.md`

**Do not review the answer key before completing the quiz.**

