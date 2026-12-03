

# Web Architecture Basics

## 1. Introduction

Before learning how to use Dirsearch effectively, it is important to understand how web applications are structured and how they serve resources to users.

Dirsearch is a web content discovery tool. It sends HTTP requests to a web server and analyzes the responses to identify accessible resources such as directories, files, and endpoints.

Understanding basic web architecture helps you interpret these results correctly.

In this lesson, we will explore:

- The client-server architecture.
- How web requests and responses work.
- The role of web servers and application servers.
- Static and dynamic resources.
- How databases fit into web applications.
- Common web application components.
- Where Dirsearch operates within this architecture.

## 2. What Is Web Architecture?

Web architecture describes how the components of a web application communicate and work together.

A typical web application consists of several components:

1. **Client:** The application that sends requests, usually a web browser.
2. **Web Server:** Receives HTTP requests and serves web resources.
3. **Application Layer:** Processes application logic and generates dynamic responses.
4. **Database:** Stores and retrieves application data.
5. **Network:** Connects the different components.

These components work together to deliver web content.

### Basic Architecture

```text
+----------------------+
|        Client        |
|   Browser / Tool     |
+----------+-----------+
           |
           | HTTP / HTTPS
           |
+----------v-----------+
|      Web Server      |
|  Nginx / Apache      |
+----------+-----------+
           |
           |
+----------v-----------+
|   Application Layer  |
|  PHP / ASP.NET /     |
|  Python / Node.js    |
+----------+-----------+
           |
           |
+----------v-----------+
|       Database       |
|  MySQL / MSSQL       |
+----------------------+
```

This is a simplified architecture. Real-world applications may use reverse proxies, load balancers, caches, content delivery networks, microservices, and other components.

## 3. Client-Server Architecture

The client-server model is one of the fundamental concepts of web communication.

### 3.1 Client

A client is a program or device that requests resources from a server.

Common examples include:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Mobile applications
- Command-line HTTP clients
- Security testing tools

When you enter a URL into your browser, the browser acts as the client.

Dirsearch also acts as an HTTP client. Instead of requesting a page for normal browsing, it sends requests to discover web resources.

### 3.2 Server

A server receives requests from clients and returns responses.

A web server may:

- Serve HTML documents.
- Deliver CSS and JavaScript files.
- Return images and other static resources.
- Forward requests to application code.
- Return HTTP error responses.
- Apply access restrictions.

Common web server software includes:

| Web Server | Description |
|---|---|
| Nginx | Web server and reverse proxy |
| Apache HTTP Server | Widely used open-source web server |
| Microsoft IIS | Web server commonly used in Windows environments |
| Caddy | Web server with automatic HTTPS support |

### 3.3 Client-Server Communication

A simplified communication process looks like this:

1. The client requests a resource.
2. The server receives the request.
3. The server processes the request.
4. The server generates or retrieves the requested resource.
5. The server sends an HTTP response.
6. The client interprets the response.

For example:

```http
GET /index.html HTTP/1.1
Host: example.com
```

The server may respond:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
```

The status code and response headers provide information about the server's handling of the request.

You will study HTTP requests and responses in more detail in later lessons.

## 4. The Main Components of a Web Application

### 4.1 Web Server

The web server is responsible for receiving incoming HTTP requests and delivering appropriate responses.

Depending on its configuration, it may:

- Return files directly from the filesystem.
- Forward requests to an application server.
- Redirect requests.
- Reject unauthorized requests.
- Return error pages.

Example:

A request for:

```text
https://example.com/images/logo.png
```

may be handled directly by the web server if the image is stored as a static resource.

### 4.2 Application Layer

The application layer contains the logic that makes a web application functional.

It may handle:

- User authentication.
- Session management.
- Form submissions.
- Business rules.
- API requests.
- Data validation.
- Database operations.

Common application technologies include:

| Technology | Common Use |
|---|---|
| ASP.NET Core | Web applications and APIs |
| PHP | Server-side web development |
| Django | Python web applications |
| Flask | Lightweight Python applications |
| Express.js | Node.js web applications |
| Spring Boot | Java-based applications |

For example, when a user signs in, the application layer may validate credentials and create an authenticated session.

### 4.3 Database

A database stores information used by the application.

Examples include:

- User accounts.
- Product records.
- Orders.
- Blog posts.
- Application settings.
- Transaction records.

Common database systems include:

| Database | Type |
|---|---|
| Microsoft SQL Server | Relational database |
| MySQL | Relational database |
| PostgreSQL | Relational database |
| SQLite | Embedded relational database |
| MongoDB | Document-oriented database |

A database is usually not directly accessible through ordinary public web paths. The application layer commonly communicates with it.

### 4.4 Reverse Proxy

A reverse proxy receives client requests and forwards them to one or more backend servers.

It may provide:

- Request routing.
- Load balancing.
- TLS termination.
- Caching.
- Access control.
- Centralized logging.

Examples include Nginx, HAProxy, and Traefik.

A simplified architecture:

```text
Client
  |
  v
Reverse Proxy
  |
  +------> Application Server 1
  |
  +------> Application Server 2
  |
  +------> Application Server 3
```

The client may communicate only with the reverse proxy without knowing which backend server processes the request.

## 5. Static and Dynamic Resources

One of the most important distinctions in web content discovery is the difference between static and dynamic resources.

### 5.1 Static Resources

Static resources are files that are generally served without being dynamically generated for each request.

Examples:

```text
index.html
style.css
script.js
logo.png
favicon.ico
robots.txt
```

A web server may deliver these files directly.

Example URL:

```text
https://example.com/assets/style.css
```

### 5.2 Dynamic Resources

Dynamic resources are generated or processed by application logic.

Examples:

```text
/login
/dashboard
/products
/api/users
/search?q=books
```

A dynamic endpoint may:

- Retrieve information from a database.
- Check authentication.
- Process query parameters.
- Generate HTML.
- Return JSON.
- Execute application logic.

For example:

```text
https://example.com/products?id=25
```

The application may retrieve product information from a database and generate a response.

### 5.3 Static vs. Dynamic Resources

| Feature | Static Resource | Dynamic Resource |
|---|---|---|
| Content | Usually predefined | Generated or processed |
| Processing | Often handled directly by web server | Usually involves application logic |
| Examples | CSS, images, HTML files | Login, search, API endpoints |
| Database interaction | Usually unnecessary | May be required |
| Response | Often predictable | May depend on user input or state |

**Important:** A URL's appearance does not always reveal whether the resource is static or dynamic. For example, a route without a file extension may still return a static file, and a URL ending in `.php` may execute application logic.

## 6. Directories, Files, and Endpoints

Web applications expose resources through URLs.

Understanding the differences between these resources is important when interpreting Dirsearch results.

### 6.1 Directories

A directory is a location in a web server's resource structure.

Examples:

```text
/admin/
/assets/
/images/
/uploads/
/backup/
```

A directory may contain additional files and subdirectories.

For example:

```text
/admin/
    dashboard.php
    users.php
    settings.php
```

Discovering a directory does not automatically mean that every resource inside it is accessible.

### 6.2 Files

Files are individual resources that can be requested from a web server.

Examples:

```text
robots.txt
sitemap.xml
config.php
backup.zip
index.html
```

Some files are intended to be public, while others may expose sensitive information if incorrectly configured.

### 6.3 Endpoints

An endpoint is a URL through which an application provides a resource or functionality.

Examples:

```text
/api/users
/api/products
/login
/logout
/search
```

Endpoints are not necessarily physical files or directories.

For example, an ASP.NET Core application may map `/api/users` to a controller action without having a physical `users` directory.

This distinction is important: web content discovery identifies accessible URL paths, not necessarily physical files on a server.

## 7. How Dirsearch Fits Into Web Architecture

Dirsearch operates from the client side.

It sends HTTP requests to a target web application and analyzes the returned responses.

A simplified discovery process:

```text
+----------------------+
|       Dirsearch      |
|     HTTP Client      |
+----------+-----------+
           |
           | GET /admin/
           |
+----------v-----------+
|      Web Server      |
+----------+-----------+
           |
           | HTTP Response
           |
+----------v-----------+
|   Response Analysis  |
|                      |
| Status Code          |
| Content Length       |
| Redirects            |
| Response Content     |
+----------+-----------+
           |
           v
+----------------------+
|   Discovery Results  |
+----------------------+
```

Dirsearch uses candidate paths from a wordlist to construct requests.

For example, suppose a wordlist contains:

```text
admin
login
uploads
backup
```

Dirsearch may request:

```text
https://example.com/admin
https://example.com/login
https://example.com/uploads
https://example.com/backup
```

The server responds to each request.

Dirsearch then analyzes the responses to determine which results should be reported.

### Important Concept

Dirsearch does not directly inspect the server's filesystem or database.

It interacts with the web application through HTTP requests and observes the responses available to it.

This means:

- A discovered path does not prove that a physical directory exists.
- A `403 Forbidden` response may indicate that a resource is restricted.
- A `404 Not Found` response does not always mean that the application has no matching route.
- A successful response does not automatically mean that the resource contains sensitive information.

Response analysis is therefore an essential part of web content discovery.

## 8. Example: Understanding a Simple Web Application

Consider a fictional online store:

```text
https://shop.example.com/
```

Its public resources might include:

```text
/
 /products
 /products/25
 /login
 /register
 /cart
 /api/products
 /assets/style.css
 /images/logo.png
```

These paths may serve different purposes:

| Path | Possible Purpose |
|---|---|
| `/` | Homepage |
| `/products` | Product listing |
| `/products/25` | Product details |
| `/login` | Authentication page |
| `/register` | Account registration |
| `/cart` | Shopping cart |
| `/api/products` | Product API |
| `/assets/style.css` | CSS resource |
| `/images/logo.png` | Image resource |

Some paths may require authentication. Others may be publicly accessible.

Dirsearch can help discover candidate paths, but understanding what each path does requires additional investigation.

## 9. Common Architecture Patterns

Web applications can be built using different architectural patterns.

### 9.1 Monolithic Architecture

In a monolithic application, multiple application features are implemented and deployed as one application.

```text
+--------------------------+
|      Web Application     |
|                          |
| Authentication           |
| Product Management       |
| Orders                   |
| Payments                 |
| Reporting                |
+--------------------------+
```

A single application may handle many different routes and features.

### 9.2 Microservices Architecture

In a microservices architecture, an application is divided into smaller services that communicate with each other.

```text
             Client
               |
               v
          API Gateway
               |
       +-------+-------+
       |       |       |
       v       v       v
     Auth   Product   Order
    Service Service  Service
```

Each service may have its own responsibilities and internal endpoints.

A public web application may expose only a subset of these services through an API gateway.

### 9.3 Why Architecture Matters

Different architectures can affect:

- Which paths are publicly accessible.
- How requests are routed.
- Where authentication is enforced.
- How errors are generated.
- Whether multiple services share a domain.
- How application responses behave.

Dirsearch can discover exposed paths, but it does not automatically identify the complete internal architecture.

## 10. Practical Exercise

### Exercise 1 — Identify Web Application Components

Consider the following simplified architecture:

```text
Browser
   |
   v
Nginx
   |
   v
ASP.NET Core Application
   |
   v
Microsoft SQL Server
```

Answer these questions:

1. Which component acts as the client?
2. Which component receives incoming HTTP requests first?
3. Which component processes application logic?
4. Which component stores application data?
5. Where does Dirsearch operate in this architecture?

### Exercise 2 — Classify Web Resources

Classify each resource as a likely static resource, dynamic resource, directory, or API endpoint.

| Resource | Your Classification |
|---|---|
| `/assets/logo.png` | ? |
| `/login` | ? |
| `/uploads/` | ? |
| `/api/users` | ? |
| `/robots.txt` | ? |
| `/products?id=10` | ? |

Some resources may fit more than one conceptual category. Focus on their likely role.

### Exercise 3 — Understand the Discovery Process

Assume you are testing a local web application that you own.

Your wordlist contains:

```text
admin
images
login
backup
```

Write down the four candidate URLs that Dirsearch would attempt to request when the target is:

```text
http://127.0.0.1:8000/
```

Then explain why a discovered URL does not necessarily represent a physical directory on the server.

## 11. Knowledge Check

**1. What is the primary role of a web server?**

A. Store all application data permanently.

B. Receive HTTP requests and deliver or route responses.

C. Replace the client's web browser.

D. Execute database queries directly in every application.

**2. Which of the following is typically a static resource?**

A. `/login`

B. `/api/users`

C. `/assets/style.css`

D. `/products?id=10`

**3. What is an API endpoint?**

A. A physical network cable.

B. A URL through which an application exposes functionality or data.

C. A database backup file.

D. A browser extension.

**4. Where does Dirsearch operate?**

A. Directly inside the target database.

B. Inside the target server's filesystem.

C. As a client sending HTTP requests to the target.

D. As a replacement for the web server.

**5. Does discovering a URL prove that a physical directory exists on the server?**

A. Yes, always.

B. No, because application routes can exist without corresponding physical directories.

C. Yes, but only when the response is HTTP 200.

D. No, because HTTP does not support URLs.

## 12. Key Takeaways

- Web applications use client-server communication.
- A typical application may contain a web server, application layer, and database.
- Static resources are generally served as predefined files.
- Dynamic resources are processed or generated by application logic.
- Directories, files, and endpoints are different concepts.
- A URL does not necessarily correspond to a physical file or directory.
- Dirsearch operates as an HTTP client.
- Dirsearch discovers paths through requests and response analysis.
- Understanding web architecture makes discovery results easier to interpret.

## 13. References

- [MDN Web Docs — How the Web Works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/How_the_web_works)
- [MDN Web Docs — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN Web Docs — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Microsoft Learn — ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/)

## 14. Next Lesson

Continue to:

[03 — HTTP and HTTPS](03_HTTP_and_HTTPS.md)

In the next lesson, you will learn how HTTP and HTTPS work, how requests and responses are structured, and why these protocols are fundamental to Dirsearch.

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>