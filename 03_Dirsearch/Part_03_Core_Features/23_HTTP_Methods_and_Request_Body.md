

# 23. HTTP Methods and Request Body

## Overview

HTTP methods define the type of operation a client requests from a web server.

Dirsearch normally uses the `GET` method when discovering web paths. However, some applications expose different behavior depending on the HTTP method or require a request body.

Dirsearch provides three important options for controlling these requests:

- `-m` / `--http-method`
- `-d` / `--data`
- `--data-file`

This lesson covers:

- Common HTTP methods.
- Selecting an HTTP method in Dirsearch.
- Sending request data directly.
- Loading request bodies from files.
- Understanding how methods and request bodies affect discovery.

> **Lab safety:** Perform the exercises only against local applications or systems for which you have explicit authorization.

## 1. Understanding HTTP Methods

An HTTP method describes the intended operation of an HTTP request.

The most common methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data to a resource |
| HEAD | Retrieve response headers without the response body |
| PUT | Create or replace a resource |
| PATCH | Apply a partial modification |
| DELETE | Request deletion of a resource |
| OPTIONS | Discover communication options supported by a resource |

### GET

`GET` is commonly used to retrieve pages and resources.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
```

Dirsearch uses GET by default.

### POST

`POST` is commonly used to submit data to an application.

Example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded

username=admin&password=test
```

A POST request can include a request body.

### HEAD

`HEAD` is similar to GET, but the server normally returns response headers without the response body.

It can be useful when you want to reduce the amount of response data transferred.

The official Dirsearch usage guide specifically mentions HEAD as an option when large server responses slow down scanning.

## 2. Selecting an HTTP Method

Dirsearch provides `-m` and `--http-method` to select the HTTP method.

**Syntax:**

```bash
-m METHOD
```

or:

```bash
--http-method METHOD
```

### Example: GET

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -m GET
```

### Example: POST

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -m POST
```

### Example: HEAD

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -m HEAD
```

If you do not specify a method, Dirsearch uses GET by default.

### When should you change the method?

Changing the method can be useful when:

- An application responds differently to GET and POST.
- You are testing a documented endpoint that expects another method.
- You want to compare the behavior of GET and HEAD.
- An authorized assessment requires testing method-dependent resources.

A different HTTP method does not automatically reveal additional paths. The server's routing and application logic determine how each method is handled.

## 3. Sending Request Data with `-d`

Some endpoints expect data in the request body.

Dirsearch provides:

```bash
-d DATA
```

or:

```bash
--data DATA
```

This option sends request data directly from the command line.

### Example: Form Data

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  -d "username=admin&active=true"
```

The request body contains:

```text
username=admin&active=true
```

This format is commonly used for form submissions with the media type:

```http
Content-Type: application/x-www-form-urlencoded
```

When the application requires a particular content type, specify it explicitly with `-H`.

Example:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  -d "username=admin&active=true" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

### Important distinction

`-d` supplies request data. It does not automatically mean that the data is valid for the target application.

The server may require:

- Specific parameter names.
- A particular content type.
- Authentication.
- CSRF tokens.
- A valid application-specific request structure.

## 4. Sending JSON Request Bodies

Some APIs expect JSON rather than form-encoded data.

Example JSON body:

```json
{
  "username": "admin",
  "active": true
}
```

You can send this directly:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  -d '{"username":"admin","active":true}' \
  -H "Content-Type: application/json"
```

The `Content-Type` header tells the application how to interpret the request body.

Without the appropriate content type, the application may reject the request or interpret the data differently.

## 5. Loading Request Bodies from a File

Long or multiline request bodies are inconvenient to write directly in a terminal command.

Dirsearch provides:

```bash
--data-file PATH
```

This option reads the request body from a file.

### Example

Create a file named `body.txt`:

```text
username=admin
active=true
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  --data-file body.txt
```

Dirsearch sends the file contents as the request body.

### JSON file example

Create `body.json`:

```json
{
  "username": "admin",
  "active": true
}
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  --data-file body.json \
  -H "Content-Type: application/json"
```

### File encoding and line endings

The official usage guide states that `--data-file` sends the file as saved.

It supports files containing:

- ASCII.
- UTF-8.
- Windows-encoded content.
- CRLF line endings.
- LF line endings.
- Mixed line endings.
- A final newline.

If the server requires a particular character set, declare it in the content type.

Example:

```bash
-H "Content-Type: application/x-www-form-urlencoded; charset=windows-1252"
```

## 6. `-d` vs. `--data-file` vs. `--raw`

These options have different purposes.

| Option | Purpose |
|---|---|
| `-d` / `--data` | Supplies request body data directly |
| `--data-file` | Reads request body data from a file |
| `--raw` | Imports a complete raw HTTP request |

### Request body example

A file used with `--data-file` contains only the body:

```text
username=admin&active=true
```

### Complete raw request example

A file used with `--raw` can contain the request line, headers, and body:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded

username=admin&active=true
```

Do not confuse a request-body file with a complete raw HTTP request.

Use `--data-file` when you need to supply only the body.

Use `--raw` when you need to import the complete request.

## 7. Practical Lab

### Lab environment

Target:

```text
http://127.0.0.1:8080
```

Use a local web application that supports the methods and endpoints you want to test.

### Exercise 1 — Default method

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080
```

Tasks:

1. Identify the default HTTP method.
2. Explain why GET is commonly used for path discovery.
3. Describe one situation in which another method may be necessary.

### Exercise 2 — Change the HTTP method

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -m HEAD
```

Then compare it with:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 -m GET
```

Tasks:

1. Compare the response information.
2. Explain the difference between GET and HEAD.
3. Consider why HEAD may be useful when response bodies are large.

### Exercise 3 — Send form data

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  -d "username=admin&active=true" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

Tasks:

1. Identify the HTTP method.
2. Identify the request body.
3. Explain the purpose of the Content-Type header.

### Exercise 4 — Send a body from a file

Create `body.json`:

```json
{
  "username": "admin",
  "active": true
}
```

Run:

```bash
python3 dirsearch.py -u http://127.0.0.1:8080 \
  -m POST \
  --data-file body.json \
  -H "Content-Type: application/json"
```

Tasks:

1. Explain what `--data-file` reads.
2. Explain why the Content-Type header matters.
3. Describe the difference between `--data-file` and `--raw`.

## 8. Knowledge Check

**Question 1**

Which HTTP method is used by Dirsearch by default?

A. POST

B. HEAD

C. GET

D. PUT

**Question 2**

Which option changes the HTTP method?

A. `-d`

B. `-m`

C. `-w`

D. `-e`

**Question 3**

What does `-d` do?

A. Sets the target URL.

B. Supplies HTTP request body data.

C. Changes the response status code.

D. Selects a wordlist.

**Question 4**

When should you use `--data-file`?

A. When loading a request body from a file.

B. When importing a complete HTTP request.

C. When changing the HTTP method.

D. When selecting file extensions.

**Question 5**

What is the difference between `--data-file` and `--raw`?

A. They perform exactly the same operation.

B. `--data-file` reads only the request body, while `--raw` imports a complete HTTP request.

C. `--raw` only reads JSON.

D. `--data-file` only works with GET.

**Question 6**

Which HTTP method normally retrieves response headers without the response body?

A. POST

B. DELETE

C. HEAD

D. PATCH

## 9. Answer Key

1. **C** — GET is the default method.
2. **B** — `-m` / `--http-method` selects the HTTP method.
3. **B** — `-d` supplies request body data.
4. **A** — `--data-file` loads a request body from a file.
5. **B** — `--data-file` reads a body; `--raw` imports a complete request.
6. **C** — HEAD normally returns response headers without the response body.

## 10. Key Takeaways

- Dirsearch uses GET by default.
- `-m` / `--http-method` changes the HTTP method.
- `-d` / `--data` supplies request body data directly.
- `--data-file` loads a request body from a file.
- JSON requests generally require an appropriate Content-Type header.
- `--data-file` and `--raw` are not interchangeable.
- HEAD can reduce response-body transfer when the target supports it.
- The correct method and body depend on the application's expected request structure.

## 11. References

- [Official Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [Official Dirsearch CLI Options](https://github.com/maurosoria/dirsearch/blob/master/docs/options.md)
- [Official Dirsearch Repository](https://github.com/maurosoria/dirsearch)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>

