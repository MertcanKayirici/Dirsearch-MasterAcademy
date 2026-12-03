

# URLs, Paths, and Resources

## 1. Introduction

URLs are fundamental to how resources are identified and accessed on the web.

Every time a browser visits a website, opens an image, or requests an API endpoint, it uses a URL to identify the resource.

Dirsearch uses URLs to construct HTTP requests and discover accessible web resources.

Understanding URLs is important because:

- URLs identify the target resources.
- Paths specify which resources are being requested.
- Query parameters can influence application behavior.
- File extensions may provide clues about resource types.
- URL encoding allows special characters to be represented safely.
- Different URL structures can lead to different application responses.

In this lesson, you will learn:

- What URLs and URIs are.
- The anatomy of a URL.
- The difference between domains, hosts, and ports.
- How URL paths are structured.
- How query parameters work.
- The difference between absolute and relative URLs.
- What URL encoding means.
- How file extensions relate to web resources.
- How URL structures affect Dirsearch discovery.

## 2. What Is a URL?

URL stands for **Uniform Resource Locator**.

A URL is an address used to locate a resource on the internet or within another network.

Examples:

```text
https://example.com/
https://example.com/about
https://example.com/images/logo.png
https://example.com/api/users
```

Each URL identifies a resource or destination that a client can attempt to access.

Resources may include:

- Web pages.
- Images.
- Documents.
- Scripts.
- API endpoints.
- Downloadable files.

### 2.1 URL vs. URI

URI stands for **Uniform Resource Identifier**.

A URI is a general identifier for a resource. A URL is a type of URI that identifies a resource through its location.

For this academy, the term URL will be used when discussing web addresses and HTTP targets.

## 3. Anatomy of a URL

Consider the following URL:

```text
https://www.example.com:8443/products/details?id=25&category=books#reviews
```

A URL can contain several components.

```text
https://www.example.com:8443/products/details?id=25&category=books#reviews
|----|   |---------------| |--| |-----------------------| |------|
Scheme       Host         Port          Query            Fragment
                             
                       /products/details
                              |
                             Path
```

The main components are:

| Component | Example | Description |
|---|---|---|
| Scheme | `https` | Defines the URL scheme |
| Host | `www.example.com` | Identifies the destination host |
| Port | `8443` | Identifies the network port |
| Path | `/products/details` | Identifies a resource within the host |
| Query | `id=25&category=books` | Provides additional parameters |
| Fragment | `reviews` | Identifies a location within the resource |

Not every URL contains every optional component.

## 4. URL Scheme

The scheme indicates how the resource should be accessed.

Common schemes include:

| Scheme | Purpose |
|---|---|
| `http` | HTTP communication |
| `https` | HTTP communication protected by TLS |
| `ftp` | File Transfer Protocol |
| `mailto` | Opens an email-related action |

For web content discovery, HTTP and HTTPS are the primary schemes.

Examples:

```text
http://example.com/
https://example.com/
```

These URLs use different schemes and may produce different server behavior.

## 5. Domain, Host, and Port

### 5.1 Domain Name

A domain name is a human-readable name associated with an internet resource.

Examples:

```text
example.com
google.com
developer.mozilla.org
```

Domain names are resolved through DNS to obtain the network addresses needed for communication.

### 5.2 Host

The host identifies the destination within the URL authority.

Examples:

```text
example.com
www.example.com
api.example.com
```

Different hostnames may serve different applications or services.

For example:

```text
https://example.com/
https://admin.example.com/
https://api.example.com/
```

These URLs may lead to different applications even though they share the same parent domain.

### 5.3 Port

A port identifies the network service endpoint used for communication.

Common web ports include:

| Port | Common Usage |
|---|---|
| `80` | HTTP |
| `443` | HTTPS |
| `8080` | Alternative HTTP service |
| `8443` | Alternative HTTPS service |

Examples:

```text
http://example.com:8080/
https://example.com:8443/
```

If the default port is used, it is commonly omitted from the URL.

For example:

```text
http://example.com/
```

normally uses port `80`.

```text
https://example.com/
```

normally uses port `443`.

A service running on a non-default port must be addressed using the appropriate port.

### 5.4 Why Ports Matter for Dirsearch

A web server may expose different applications on different ports.

For example:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8080/
http://127.0.0.1:5000/
```

These may represent three separate development services.

Dirsearch must target the correct scheme, host, and port.

A scan against the wrong port may fail or discover an entirely different application.

## 6. URL Paths

The path identifies a resource within the URL's scheme and authority.

Consider:

```text
https://example.com/admin/users
```

The path is:

```text
/admin/users
```

Paths are commonly organized into segments separated by forward slashes (`/`).

### 6.1 Path Segments

Consider:

```text
/products/electronics/phones
```

The path contains three segments:

```text
products
electronics
phones
```

A simplified hierarchical representation:

```text
/
└── products/
    └── electronics/
        └── phones/
```

This visual structure is useful for understanding URLs, but it does not prove that the server contains matching physical directories.

Modern web applications frequently use application routing to handle paths.

### 6.2 Root Path

The root path represents the top-level path of a host.

Example:

```text
https://example.com/
```

The root path is:

```text
/
```

It is commonly associated with the application's homepage.

### 6.3 Nested Paths

Nested paths contain multiple path segments.

Examples:

```text
/admin/
/admin/users/
/admin/settings/
/api/v1/users/
```

These paths may represent:

- Application sections.
- Administrative interfaces.
- API versions.
- Nested resources.
- Static file locations.

### 6.4 Trailing Slash

A trailing slash is the slash at the end of a path.

Compare:

```text
https://example.com/admin
https://example.com/admin/
```

These URLs are not guaranteed to behave identically.

Depending on server and application configuration, they may:

- Return the same resource.
- Redirect to one another.
- Be treated as different routes.
- Produce different responses.

When analyzing discovery results, do not assume that adding or removing a trailing slash has no effect.

## 7. Query Parameters

Query parameters provide additional information to a resource.

They begin with a question mark (`?`) and commonly use key-value pairs.

Example:

```text
https://example.com/products?id=25&category=books
```

The query component is:

```text
?id=25&category=books
```

It contains two parameters:

| Parameter | Value |
|---|---|
| `id` | `25` |
| `category` | `books` |

### 7.1 Query Parameter Structure

A common query parameter format is:

```text
?key1=value1&key2=value2
```

The symbols have the following meanings:

| Symbol | Purpose |
|---|---|
| `?` | Starts the query component |
| `=` | Separates a parameter name from its value |
| `&` | Separates query parameters |

### 7.2 Common Query Parameter Examples

Search:

```text
/search?q=dirsearch
```

Pagination:

```text
/articles?page=2
```

Filtering:

```text
/products?category=electronics
```

Sorting:

```text
/products?sort=price&order=ascending
```

Resource identification:

```text
/users?id=15
```

### 7.3 Query Parameters and Application Behavior

Query parameters may influence how an application processes a request.

For example:

```text
/products?id=10
/products?id=20
/products?id=30
```

All three URLs use the same path, but the application may return different product records.

The exact meaning of each parameter is determined by the application.

A query parameter does not automatically represent a separate directory or file.

### 7.4 Query Parameters and Dirsearch

Dirsearch primarily performs path-based content discovery.

It generates candidate paths from a wordlist and sends requests to the target.

For example, a wordlist may contain:

```text
admin
login
products
api
```

The resulting candidate paths may look like:

```text
/admin
/login
/products
/api
```

This is different from systematically testing application query parameters such as:

```text
/products?id=1
/products?id=2
/products?id=3
```

Dirsearch should not be confused with a dedicated parameter discovery or parameter fuzzing tool.

## 8. URL Fragments

A fragment identifies a specific location within a resource.

It begins with the number sign (`#`).

Example:

```text
https://example.com/document#chapter-3
```

The fragment is:

```text
#chapter-3
```

Fragments are commonly used for:

- HTML section navigation.
- Page anchors.
- Specific locations in documents.
- Media playback positions.

### Important: Fragments Are Not Sent in HTTP Requests

The fragment is processed by the client, such as a browser.

It is not included in the HTTP request sent to the server.

For example:

```text
https://example.com/document#chapter-3
```

The browser requests the resource identified by:

```text
/document
```

The fragment is handled after the resource is retrieved.

This distinction is important when analyzing URLs and HTTP traffic.

## 9. Absolute and Relative URLs

URLs can be written as absolute or relative references.

### 9.1 Absolute URL

An absolute URL provides the complete address of a resource.

Example:

```text
https://example.com/images/logo.png
```

It contains the scheme, host, and resource path.

### 9.2 Relative URL

A relative URL depends on a base URL to determine the final destination.

Suppose the current page is:

```text
https://example.com/products/
```

A relative reference:

```text
images/product.png
```

resolves to:

```text
https://example.com/products/images/product.png
```

### 9.3 Root-Relative URL

A root-relative URL starts with `/`.

Example:

```text
/images/logo.png
```

When resolved against:

```text
https://example.com/products/details
```

it points to:

```text
https://example.com/images/logo.png
```

It starts from the root of the host rather than the current directory.

### 9.4 Parent-Relative URL

The `..` segment refers to the parent path level during relative URL resolution.

Example:

```text
../images/logo.png
```

Suppose the base URL is:

```text
https://example.com/products/details/
```

The relative reference resolves to:

```text
https://example.com/products/details/images/logo.png
```

For comparison, if the base URL is:

```text
https://example.com/products/details
```

the last segment is treated as the final resource name, so the relative reference resolves differently:

```text
https://example.com/products/images/logo.png
```

The base URL matters when resolving relative references.

## 10. URL Encoding

URLs cannot represent every character in its raw form.

Percent-encoding represents certain characters using a percent sign (`%`) followed by two hexadecimal digits.

Examples:

| Character | Encoded Representation |
|---|---|
| Space | `%20` |
| `#` | `%23` |
| `?` | `%3F` |
| `/` | `%2F` |
| `&` | `%26` |
| `=` | `%3D` |
| `%` | `%25` |

Example:

Original value:

```text
hello world
```

Encoded representation:

```text
hello%20world
```

A URL may contain:

```text
https://example.com/search?q=hello%20world
```

The application may decode the parameter value before processing it.

### 10.1 Why URL Encoding Matters

Encoding can affect how a server interprets a request.

For example:

```text
/files/my document.pdf
```

may be represented as:

```text
/files/my%20document.pdf
```

Incorrect encoding or decoding assumptions can lead to:

- Unexpected server responses.
- Different route matching behavior.
- Incorrect parameter interpretation.
- Confusing results during testing.

### 10.2 Encoded and Decoded Values

Consider:

```text
/admin%2Fusers
```

The encoded sequence `%2F` represents a slash character.

However, different servers, proxies, and application frameworks may process encoded path characters differently.

Do not assume that every component decodes a URL in exactly the same way.

## 11. File Extensions and Web Resources

A file extension is the suffix of a filename, commonly used to indicate its format or type.

Examples:

```text
index.html
style.css
script.js
logo.png
config.php
report.pdf
```

Common web-related extensions include:

| Extension | Common Resource Type |
|---|---|
| `.html` | HTML document |
| `.htm` | HTML document |
| `.css` | Stylesheet |
| `.js` | JavaScript file |
| `.json` | JSON data |
| `.xml` | XML document |
| `.php` | Commonly associated with PHP applications |
| `.asp` | Classic ASP resource |
| `.aspx` | ASP.NET Web Forms resource |
| `.txt` | Plain text |
| `.pdf` | PDF document |
| `.zip` | Compressed archive |
| `.jpg` | Image |
| `.png` | Image |

### 11.1 Extensions Are Not Proof of Technology

A file extension can provide a clue, but it does not prove how a server is implemented.

For example:

```text
https://example.com/login.php
```

may suggest a PHP-related resource.

However:

- The server may rewrite the URL.
- The extension may be part of a route rather than a physical filename.
- A proxy may forward the request to another application.
- The server may return a resource with a different content type.

Similarly, an extensionless route may be handled by PHP, ASP.NET Core, Python, or another application framework.

### 11.2 Why Extensions Matter in Dirsearch

Dirsearch can use extensions to generate additional candidate filenames.

Suppose a wordlist contains:

```text
admin
config
backup
```

With the extensions:

```text
php,html,txt
```

the candidate filenames may include:

```text
admin.php
admin.html
admin.txt

config.php
config.html
config.txt

backup.php
backup.html
backup.txt
```

This increases the number of candidate requests.

Extension selection will be covered in detail in a later lesson.

## 12. URL Structure and Web Content Discovery

Understanding URL structure helps explain how Dirsearch generates requests.

Consider this target:

```text
http://127.0.0.1:8000/
```

The components are:

| Component | Value |
|---|---|
| Scheme | `http` |
| Host | `127.0.0.1` |
| Port | `8000` |
| Base path | `/` |

Suppose the wordlist contains:

```text
admin
assets
images
robots.txt
```

Dirsearch may construct candidate URLs such as:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/assets
http://127.0.0.1:8000/images
http://127.0.0.1:8000/robots.txt
```

The target's base URL and the candidate wordlist entries are combined to create requests.

### 12.1 Targeting a Specific Base Path

A target may include a path rather than only a domain.

Example:

```text
https://example.com/application/
```

This means discovery is being performed under the specified application path.

Candidate entries may result in URLs such as:

```text
https://example.com/application/admin
https://example.com/application/login
https://example.com/application/assets
```

The exact request construction depends on the tool's URL handling and configuration.

### 12.2 Different Hosts, Different Resources

Consider:

```text
https://example.com/
https://admin.example.com/
https://api.example.com/
```

These hosts may expose different resources.

A discovery result from one host should not automatically be assumed to exist on another.

## 13. Practical Exercise

All exercises should use a local application or a system you are explicitly authorized to test.

### Exercise 1 — Identify URL Components

Analyze the following URL:

```text
https://shop.example.com:8443/products/details?id=25&category=books#reviews
```

Identify:

1. Scheme.
2. Host.
3. Port.
4. Path.
5. Query string.
6. First query parameter.
7. Second query parameter.
8. Fragment.

### Exercise 2 — Analyze Different Paths

Consider these URLs:

```text
https://example.com/
https://example.com/admin
https://example.com/admin/
https://example.com/api/v1/users
https://example.com/assets/logo.png
```

Answer:

1. Which URL uses the root path?
2. Which URL appears to represent a nested API route?
3. Which URL appears to reference an image?
4. Which two URLs differ only by a trailing slash?
5. Can you conclude that `/admin` and `/admin/` always represent the same resource?

### Exercise 3 — Decode URL Values

Decode the following percent-encoded values:

```text
hello%20world
admin%2Fusers
search%3Fquery%3Dbooks
```

Identify the original characters represented by each encoded sequence.

### Exercise 4 — Understand Relative URLs

Assume the current page is:

```text
https://example.com/products/details/
```

Resolve these relative references:

```text
images/logo.png
../images/logo.png
/assets/style.css
```

Write the resulting absolute URLs.

### Exercise 5 — Build Candidate URLs

Target:

```text
http://127.0.0.1:8000/
```

Wordlist:

```text
admin
login
uploads
robots.txt
```

Write the four candidate URLs that would be generated by combining the target with the wordlist entries.

## 14. Knowledge Check

**1. What does a URL identify?**

A. Only a physical file on a server.

B. A resource or destination through its address.

C. Only a database record.

D. Only an IP address.

**2. Which component identifies the communication scheme?**

A. Path

B. Query

C. Scheme

D. Fragment

**3. What does the `?` character indicate in a typical HTTP URL?**

A. The beginning of the query component.

B. The end of the hostname.

C. The beginning of the fragment.

D. The network port.

**4. Which URL component is not sent to the server as part of the HTTP request?**

A. Host

B. Path

C. Query

D. Fragment

**5. What does `%20` commonly represent?**

A. Slash

B. Space

C. Question mark

D. Equal sign

**6. What does a trailing slash indicate?**

A. The URL must point to a physical directory.

B. The server must return HTTP 200.

C. The path ends with a slash character.

D. The request uses HTTPS.

**7. Does a `.php` extension guarantee that the server uses PHP?**

A. Yes, always.

B. No, an extension alone does not prove the server implementation.

C. Yes, but only for HTTPS.

D. No, because PHP cannot serve web resources.

**8. What is a relative URL?**

A. A URL that always contains a domain name.

B. A URL reference resolved using a base URL.

C. A URL that cannot contain a path.

D. A URL that only works with HTTPS.

## 15. Key Takeaways

- A URL identifies a resource or destination.
- A URL may contain a scheme, host, port, path, query, and fragment.
- The host identifies the destination server.
- The port identifies the network service endpoint.
- Paths identify resources within the URL authority.
- Query parameters provide additional information to an application.
- URL fragments are processed by the client and are not sent in HTTP requests.
- Relative URLs depend on a base URL.
- Percent-encoding represents characters using hexadecimal sequences.
- File extensions provide clues but do not prove the server's implementation.
- Dirsearch combines target information with candidate paths to generate HTTP requests.
- Understanding URL structure makes discovery results easier to interpret.

## 16. References

- [MDN Web Docs — What Is a URL?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)
- [MDN Web Docs — URIs](https://developer.mozilla.org/en-US/docs/Web/URI)
- [MDN Web Docs — URI Reference](https://developer.mozilla.org/en-US/docs/Web/URI/Reference)
- [MDN Web Docs — URI Path](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Path)
- [MDN Web Docs — URI Query](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Query)
- [MDN Web Docs — URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL)
- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)

## 17. Next Lesson

Continue to:

[05 — Dirsearch Installation](05_Dirsearch_Installation.md)

In the next lesson, you will learn how to install Dirsearch, understand its requirements, and prepare a working environment for practical exercises.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>